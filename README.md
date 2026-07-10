# zsh + oh-my-zsh setup (WSL / Arch Linux)

Minha configuracao de zsh para desenvolvimento em WSL2 (Arch Linux), com foco em
interop Windows <-> Linux e atalhos de Docker.

## Instalacao

### 1. zsh + Oh My Zsh

```bash
pacman -S zsh git curl
export RUNZSH=no CHSH=no KEEP_ZSHRC=no
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended
```

### 2. Plugins (autosuggestions + syntax highlighting)

```bash
ZSH_CUSTOM=${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}
git clone --depth=1 https://github.com/zsh-users/zsh-autosuggestions "$ZSH_CUSTOM/plugins/zsh-autosuggestions"
git clone --depth=1 https://github.com/zsh-users/zsh-syntax-highlighting "$ZSH_CUSTOM/plugins/zsh-syntax-highlighting"
```

### 3. Este `.zshrc`

```bash
cp .zshrc ~/.zshrc
source ~/.zshrc
```

### 4. Definir zsh como shell padrao

```bash
grep -q "$(command -v zsh)" /etc/shells || echo "$(command -v zsh)" >> /etc/shells
chsh -s "$(command -v zsh)"
```

No WSL, depois disso rode `wsl --shutdown` no PowerShell/CMD do Windows e abra o terminal
de novo pra pegar o shell novo.

---

## O que tem nos aliases

### WSL <-> Windows

Precisa do interop do WSL habilitado (padrao) pra `explorer.exe`, `clip.exe` e `cmd.exe`
estarem no PATH.

| Alias/funcao | O que faz |
|---|---|
| `explorer` | Abre o diretorio atual no Explorer do Windows |
| `open <url\|arquivo>` | Abre no app padrao do Windows, ex: `open http://localhost:3000` |
| `clip` | Copia stdin pro clipboard do Windows, ex: `cat arquivo \| clip` |
| `winhome` | `cd` pra pasta do usuario Windows (`/mnt/c/Users/<voce>`) |

### Docker

| Alias/funcao | O que faz |
|---|---|
| `dps` | `docker ps` formatado (nome / status / portas) |
| `dlogs <nome-parcial>` | Segue os logs de um container pelo nome parcial |
| `dsh <nome-parcial>` | Entra num container pelo nome parcial (bash, cai pra sh se nao tiver) |
| `dprune` | Remove containers parados, imagens/redes dangling e cache de build (nao mexe em volumes) |

### Sistema (Arch)

| Alias/funcao | O que faz |
|---|---|
| `update` | `pacman -Syu` |
| `cleanup` | Remove pacotes orfaos (`pacman -Qtdq`) com aviso se nao tiver nada |

### Navegacao entre projetos

O `.zshrc` deixa comentado um padrao simples pra pular direto pros projetos que voce usa
com frequencia:

```bash
alias proj1='cd ~/projects/meu-projeto-1'
alias proj2='cd ~/projects/meu-projeto-2'
```

Descomente/ajuste pros seus.

---

## Padrao: script central de dev (`dev.sh`)

Pra ambientes com varios projetos Docker (cada um com seu `docker-compose.yml`), uso um
script `dev.sh` por projeto com uma interface comum:

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")"

PROJECT="meu-projeto"
COMPOSE=(docker compose -p "$PROJECT")

case "${1:-}" in
    up)      "${COMPOSE[@]}" up -d ;;
    down)    "${COMPOSE[@]}" down ;;
    restart) "${COMPOSE[@]}" restart ;;
    build)   "${COMPOSE[@]}" up -d --build ;;
    logs)    "${COMPOSE[@]}" logs -f ;;
    shell)   "${COMPOSE[@]}" exec app bash ;;
    ps)      "${COMPOSE[@]}" ps ;;
    *) echo "Uso: $0 {up|down|restart|build|logs|shell|ps}"; exit 1 ;;
esac
```

E um `dev.sh` central numa pasta pai que chama o `dev.sh` de cada subprojeto, pra controlar
tudo de uma vez (`up`/`down`/`status` em todos). Com um alias:

```bash
alias dev='~/projects/dev.sh'
```

`dev up`, `dev status`, `dev down` funcionam de qualquer lugar do terminal.
