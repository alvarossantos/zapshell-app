# Relatório de build e validação — zapshell 0.1.0-1

Data: 2026-12-03. Commit candidato: `924da58b6fabadea5051b1ef6d4619fd7fbfda30`
(main do `alvarossantos/zapshell-app` — merge do PR #2 "project1.1 audit
followup": testes determinísticos, docs; **sem** alterações experimentais do
Projeto 2; binário ref-002 **não** utilizado).

## Proveniência

- Fonte: tarball oficial do GitHub para o commit
  `https://github.com/alvarossantos/zapshell-app/archive/924da58b6fabadea5051b1ef6d4619fd7fbfda30.tar.gz`
- SHA256 da fonte: `41ae323a22e97476ad6f1292b4d59028a6373e40d6ea4646a3bcf33a1a47ca4c`
  (validado pelo makepkg: "Passou").
- Imutável: commit endereçado por SHA no git; qualquer pessoa reconstrói o
  mesmo código.

## Ambiente e comandos

- makepkg 7.1.0 + fakeroot 1.37.2, como usuário `alvaro` (sem sudo).
- `makepkg --config makepkg-dist.conf --force` — conf genérica
  `CFLAGS="-march=x86-64 -mtune=generic -O2 -pipe -fno-plt -fexceptions"`,
  `CXXFLAGS + -Wp,-D_GLIBCXX_ASSERTIONS`, `LDFLAGS="-Wl,-O1,--sort-common,--as-needed,-z,relro,-z,now"`,
  `STRIP_SHARED/STATIC="--strip-unneeded"`, `PKGEXT=".pkg.tar.zst"`.
  **Sem `-march=native`** (o makepkg.conf do CachyOS usa `-march=native -O3`;
  o conf custom substitui integralmente).
- Flags efetivas confirmadas no `CMakeCache.txt`:
  `CMAKE_CXX_FLAGS = -march=x86-64 -mtune=generic -O2 -pipe -fno-plt -fexceptions -Wp,-D_GLIBCXX_ASSERTIONS`
  + `CMAKE_CXX_FLAGS_RELEASE = -O3 -DNDEBUG`.
- Toolchain: gcc/c++ (binutils 2.47), CMake 4.5.1, Qt 6.12.1 (runtime
  QtWebEngine conforme `qt6-webengine>=6.10`).
- RC: build 0; `check()` executado (ctest); empacotamento 0.

## Validações

- `namcap PKGBUILD`: limpo (tag `# Maintainer:` corrigida).
- `namcap <pacote>`: 4 warnings justificados abaixo.
- Conteúdo: `usr/bin/zapshell`, desktop, 2 ícones hicolor, 3 units
  `systemd/user`, README, LICENSE. Permissões `644/755 root:root`.
- `.PKGINFO`/`.BUILDINFO`/`.MTREE` inspecionados; `.SRCINFO` gerado.
- Segurança: 0 arquivos pessoais/credenciais/caches/perfis WhatsApp; nada do
  laboratório zapshell-lab; sem `home/` no pacote.
- Binário final **stripped** (corrige o 1º build; causa: `STRIP_SHARED` sem
  definição no conf custom — default do tidy é `-S`, que mantém `.symtab`).

## Justificativas dos warnings do namcap

1. `glibc/libgcc/libstdc++ implicitly satisfied` — padrão Arch: dependências
   de runtime de todo o sistema não se listam.
2. `qt6-webchannel may not be needed` — mantida **intencionalmente**: o
   binário não a linka diretamente (chega via QtWebEngine), mas é componente
   de runtime do canal C++↔JS; declará-la protege contra mudanças transitivas
   do QtWebEngine.

## Artefatos

| Arquivo | SHA256 |
|---|---|
| `zapshell-0.1.0-1-x86_64.pkg.tar.zst` | `3b9eb680832360bba1b8406b871d371b6e652fd52632f1d7fc84c9c07c815418` |
| `PKGBUILD` | `c7875370131c12352c2bcefc72f3e1ac74cbb260a41691f63f2d14e400926c55` |
| `.SRCINFO` | `f971c7028bcc933a4b9079a855284f41ad98fe3242852ea2b15272669aff5850` |

Pacote: 97 KiB. **Não instalado** na máquina principal. **Não publicado** —
aguardando aprovação do commit/tag/release (e push da main, se o candidato
avançar além da remota atual).

## Limitações

- Compatibilidade: **compilação + CTest** validadas; execução real com perfil
  não testada nesta rodada (não alegar compatibilidade de execução).
- SHA256 garante integridade, **não** autenticidade (sem infra de assinatura —
  nada inventado).
- Assinatura digital: futuramente.
