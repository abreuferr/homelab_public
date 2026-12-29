# Immich — immich.particula.local

LXC 114 no `quark`, Debian 13. Instalado pelo script do community-scripts, sem Docker. Web na porta 2283 (HTTP). Serviços: `immich-web`, `immich-ml`, `postgresql` (16) e `redis-server`. Fotos em `/opt/immich/upload`.

## Como atualizar

1. Conferir se há backup recente do CT 114 em `/mnt/backup` no `quark` (retenção de 2 dias).
2. Aumentar a RAM para a compilação, no `quark`: `sudo pct set 114 -memory 6144`. Vale na hora, sem reboot.
3. No CT, como root: `bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/immich.sh)"`
4. Voltar a RAM: `sudo pct set 114 -memory 2048`.

Se o script falhar no meio, o Immich fica fora do ar (`/opt/immich/app` vazio). Corrigir a causa e rodar de novo: `/root/.immich.pending` faz o script refazer a atualização.

## Falha na atualização 3.4.1 → 4.0.1 (2026-12-29)

- **Sintoma:** `Node.js version mismatch: expected 26, got 20` e `npm not found after Node.js installation`.
- **Causa:** `/etc/apt/apt.conf.d/99testing-as-trixie` define `APT::Default-Release "trixie"`. Isso dá prioridade 990 ao trixie, contra 500 do NodeSource. O apt instalou o Node 20 do Debian, que vem sem `npm`.
- **Correção:** `/etc/apt/preferences.d/nodejs-nodesource` fixa o pacote `nodejs` em `origin deb.nodesource.com`, prioridade 1001. Não renomear para `nodesource`: o script apaga esse nome.
- **Resultado:** Immich 4.0.1 com Node 26.15.1. Os 2.249 arquivos originais registrados no banco existem em disco.

## Pendente

- `IMMICH_MACHINE_LEARNING_URL` está obsoleta no Immich 4. Trocar por `IMMICH_CONFIG_MACHINE_LEARNING_URLS`.
- Repositórios `testing` duplicados em `/etc/apt/sources.list.d/`. Não remover o `testing` por completo: o script exige esse repositório e o adiciona de novo.
