# ZapShell v0.1.0 — notas da Release (rascunho para aprovação)

- **Versão**: 0.1.0-1 (x86_64, Arch Linux / CachyOS)
- **Commit**: `924da58b6fabadea5051b1ef6d4619fd7fbfda30` (main)
- **Licença**: MIT

## Alterações relevantes (Projeto 1 — confiabilidade)

- Serialização da manutenção do perfil com lock exclusivo.
- Preservação do relaunch quando a manutenção falha sem instância ativa.
- Arquivos temporários exclusivos para backups e limpeza do legado.
- Follow-up de auditoria: testes ZS-10/ZS-14 determinísticos.

## Requisitos

- `qt6-base`, `qt6-webengine>=6.10`, `qt6-webchannel`, `hicolor-icon-theme`.
- Arquitetura x86_64.

## Instalação

```bash
sha256sum -c SHA256SUMS
sudo pacman -U ./zapshell-0.1.0-1-x86_64.pkg.tar.zst
```

Autostart opcional: `systemctl --user enable --now zapshell.service`.

## Atualização

```bash
sha256sum -c SHA256SUMS
sudo pacman -U ./zapshell-<nova>-<pkgrel>-x86_64.pkg.tar.zst
```

## Remoção

```bash
sudo pacman -Rns zapshell
```

## Verificação

O `SHA256SUMS` confirma **integridade**; não substitui assinatura criptográfica
de autenticidade (infraestrutura de assinatura ainda não existe — nada foi
inventado).

## Compatibilidade validada

- Compilação e CTest: Arch Linux/CachyOS atual (Qt 6.12.1, CMake 4.5.1),
  flags genéricas `x86-64` (sem `-march=native`).
- **Execução real com perfil não validada nesta release** (limitação
  declarada; não alegamos compatibilidade de execução).

## Limitações conhecidas

- Projeto 2 (observabilidade, PSS, CLI/JSON, Doctor) em desenvolvimento —
  não incluído nesta versão.
- Sem assinatura digital.
