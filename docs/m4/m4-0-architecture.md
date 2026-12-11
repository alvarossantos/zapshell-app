# M4.0.6 — Arquitetura revisada e evidências

**Status:** M4.0.4, M4.0.5 e M4.0.6 concluídos para validação. M4.1 **não** está aprovado; o critério de relay entre mundos continua pendente de teste end-to-end.

**Data:** 2026-12-11  
**Branch:** `feat/m4-call-state` em `79be093`  
**Escopo:** decisão arquitetural, probes de isolamento/comunicação/frames, fixture de detecção e validação C++/QDBus do logind.  
**Não inclui:** código de produção de detecção, inibição automática, tray ou integração com o WhatsApp real. Probes ficam em `scratch`, fora do repositório.

## 1. Decisão arquitetural

A arquitetura revisada é aprovada conceitualmente:

| Componente | Responsabilidade |
|---|---|
| MainWorld | QWebChannel e instrumentação WebRTC |
| ApplicationWorld | Observação isolada do DOM/UI |
| Relay | Encaminhamento de eventos entre os mundos |
| C++ Bridge | Validação, correlação e máquina de estados |
| CallTracker | Determinação do estado efetivo da chamada |
| Tray | Indicador visual |
| logind | Inibição de suspensão |

**Restrição central:** o relay não é confiável. A transmissão deve usar JSON serializado em eventos DOM, validação rigorosa no MainWorld e correlação no C++. Um evento isolado nunca é prova de chamada; a inibição só pode ocorrer com estado efetivo comprovado e evidências combinadas.

## 2. Evidências dos probes

Ambiente: Qt 6.12.1, `offscreen`, probes em `/home/alvaro/.hermes/cache/scratch/m4-probe*`. Os probes simulam uma página com `RTCPeerConnection` e UI de chamadas; não são o WhatsApp real.

### M4.0.1 — isolamento MainWorld/ApplicationWorld

Prova:

- MainWorld: `mainCalls=1` após a página criar o peer.
- ApplicationWorld: `appCalls=0`, `typeof window.__probe === "undefined"`, `dom=true`, `frameDom=true`.
- A aplicação isolada enxerga o DOM, mas não globais/page functions do MainWorld.
- Patch de `RTCPeerConnection` em ApplicationWorld não intercepta a chamada feita no MainWorld.

Conclusão: o `ApplicationWorld` é isolado para JavaScript da página; injeção/patch nesse mundo não substitui a observação no MainWorld.

### M4.0.2 — QWebChannel

Prova:

- MainWorld: `pong-main`.
- ApplicationWorld: `ERR:ReferenceError: qt is not defined`.

Conclusão: o transporte `qt.webChannelTransport` não está disponível em ApplicationWorld. O QWebChannel deve ficar no MainWorld. A ideia de “comunicação isolada via QWebChannel em ApplicationWorld” está invalidada; o relay deve ser DOM/CustomEvent para MainWorld, com QWebChannel apenas no MainWorld.

### M4.0.3 — frames/subframes

Prova:

- Iframe MainWorld: `frameMainCalls=1`.
- Iframe ApplicationWorld: `probeType undefined`, `frameAppCalls=0`.
- `QWebEngineScript::setRunsOnSubFrames(true)` injetou nos dois mundos.

Conclusão: injeção em subframes funciona; o isolamento também se mantém dentro do iframe. A arquitetura pode usar frames, mas a observação WebRTC precisa continuar no MainWorld/frame correto.

### M4.0.4 — fixture mínimo de detecção

O harness `m4verify` combina `CallTracker` com `LogindInhibitor` real via D-Bus e testa as situações exigidas, mais encerramento, perda de conexão e duplicados.

| Cenário | Estado observado | Inibidor |
|---|---|---|
| Mic ativo, sem WebRTC/UI | `Idle` | nenhum |
| WebRTC ativo, sem UI | `Insufficient` | nenhum |
| WebRTC + UI | `Active` | adquirido |
| Duplicata de `active` | continua `Active` | um único inibidor |
| Encerramento da chamada | `Idle` | liberado |
| Duplicata de `end` | continua `Idle` | nenhum |
| Perda de conexão | `Unknown` | liberado |
| WebRTC sem UI após ativa | `Insufficient` | liberado |
| Timeout de inatividade | `Unknown` | liberado |
| Processo `SIGKILL` com inibidor | — | logind libera |

Resultado: 24 verificações do detector + 3 do teste de término abrupto; 3 execuções consecutivas com `PASS (0 failures)`. O fixture comprova a lógica de decisão e a integração com o logind, **não** a detecção real no WhatsApp.

### M4.0.5 — fechamento do logind em C++/QDBus

A assinatura real do logind é:

```
Inhibit(what, who, why, mode) -> unix fd
```

ou seja, quatro strings (`ssss`) e um fd Unix (`h`). O plano original com `Inhibit(..., "block", false)` está desatualizado. A implementação de teste usa:

- `what="sleep"`, `who="zapshell"`, modo `block`;
- mantém o `QDBusUnixFileDescriptor` vivo;
- libera fechando/taking o fd;
- verifica `systemd-inhibit --list` para confirmação externa.

Resultado:

- aquisição e liberação normal: PASS;
- liberação por timeout/inatividade do tracker: PASS;
- liberação em encerramento/abortamento (`SIGKILL` do filho C++): PASS;
- default off com estado desconhecido: PASS (mic-only, webrtc-only, perda de conexão, timeout).

O teste foi repetido 3 vezes com sucesso. A integração do inibidor no app real ainda é pendente; este é o teste C++/QDBus isolado.

### M4.0.6 — documento

Este documento. Os probes permanecem em scratch; não são commits da branch.

## 3. Contrato de eventos

Formato proposto para o relay DOM/CustomEvent:

```json
{
  "v": 1,
  "id": "01J...",
  "seq": 42,
  "kind": "call-evidence",
  "callId": "opcional",
  "ts": 1767225600000,
  "webrtc": true,
  "media": true,
  "ui": true,
  "connectionLost": false,
  "callEnded": false
}
```

Regras de validação no MainWorld:

- JSON object; `v === 1`; `id` string não vazia; `seq` inteiro > 0; `ts` inteiro; campos de evidência booleanos.
- Allowlist de campos; campos desconhecidos ou tipo errado são rejeitados.
- `id`/`seq` duplicados ou `seq` stale são ignorados (idempotência).
- Limite de taxa/burst; eventos suspeitos são descartados e podem degradar para `Unknown`.
- O MainWorld combina o evento relay com a instrumentação própria de WebRTC; o evento relay sozinho não define chamada.
- O C++ Bridge recebe apenas eventos validados; o `CallTracker` aplica as transições e a decisão de inibição.
- O ApplicationWorld não fala direto com o C++ via QWebChannel; ele apenas observa DOM/UI e emite o evento.

O relay end-to-end ainda não foi implementado/testeado; este contrato é para o próximo spike.

## 4. Máquina de estados e inibição

| Estado | Condição | Inibidor |
|---|---|---|
| `Unknown` | sem evidência, perda de conexão, timeout ou evento inválido | off/default |
| `Idle` | mic/media sem WebRTC/UI, ou sem sinal | off |
| `Insufficient` | WebRTC/media sem UI de chamada | off; libera se estava ativo |
| `Active` | WebRTC + UI corroborados (e correlação C++) | adquire `sleep`/`block` |

Transições:

- mic-only → `Idle`; sem inibidor.
- webrtc-only → `Insufficient`; sem inibidor.
- webrtc+ui → `Active`; adquire.
- `callEnded` → `Idle`; libera.
- `connectionLost` → `Unknown`; libera.
- perda de UI com WebRTC ativo → `Insufficient`; libera.
- inatividade > timeout → `Unknown`; libera.
- duplicata/stale → no-op; não adquire segundo inibidor.
- processo morre → o fd do logind fecha e o logind libera.

Parâmetros: `what="sleep"`, `who="zapshell"`, modo `block`; `why` estável e identificável. Não usar inibição automática antes da validação final da detecção. Default off quando o estado for desconhecido.

## 5. Limitações

- O fixture de detecção é sintético; não prova seletores/JS reais do WhatsApp nem áudio/vídeo.
- O relay end-to-end não foi testado; está como pendência explícita.
- O teste Qt é 6.12.1; repetir na versão alvo do app.
- O teste de logind é C++/QDBus isolado; a integração com o app e o tray é pendente.
- Não há implementação de produção, inibição automática ou alteração em `main`/`v0.1.0`.

## 6. Critérios para M4.1

| Critério | Situação | Evidência |
|---|---|---|
| Isolamento dos mundos | PASS | M4.0.1 |
| QWebChannel MainWorld | PASS | M4.0.2 |
| Injeção em subframes | PASS | M4.0.3 |
| Relay entre mundos | **PENDING** | contrato definido; spike end-to-end não feito |
| Detecção combinada WebRTC/UI | PASS (fixture sintético) | M4.0.4 |
| QDBus C++ | PASS | M4.0.5 |
| Arquitetura documentada | PASS | este documento |

**Recomendação:** não aprovar M4.1 ainda com `Relay entre mundos` pendente. Fazer um spike de relay (ApplicationWorld → evento DOM/JSON → validação MainWorld → QWebChannel → C++ → CallTracker/inibidor) e teste de eventos forjados/duplicados. Se a aprovação for condicional, tratar relay como bloqueio explícito para M4.1.
