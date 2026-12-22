# syslog central — syslog.particula.local

Host de syslog central do homelab. Migrado de VM (108, apagada de vez — `qm destroy --purge` mesmo dia, sem janela de retenção, a pedido explícito do usuário) para LXC (CT 118, 203.0.113.16) em 2026-08-25, mesmo padrão de migração VM→LXC usado no OpenBao (ver [../seguranca/pki-ca-openbao.md](../seguranca/pki-ca-openbao.md)).

**Importante:** histórico de log antigo **não foi migrado** (decisão do usuário) e não existe mais em lugar nenhum — sem rollback disponível a partir de agora; qualquer regressão exige rebuild do zero.

## Configuração

rsyslog 8.2504.0-1, recebe UDP+TCP :514 (ver [../rede/firewall-gateway.md](../rede/firewall-gateway.md)). Fontes: o gateway (`pfsense.particula.local`, UDP, desde 2026-12-12), o `openbao` (TCP) e, desde 2026-12-22, os dois servidores DNS (TCP). A pasta `OPNsense.particula.local` é do período em que o OPNsense era o gateway. O rsyslog grava em `/var/log/remote/<host>/messages.log`, retenção 30 dias desde 2026-12-22 (ver abaixo) via `/etc/logrotate.d/remote-syslog` (antes não rotacionava e acumulou 930MB). Permissão de `10-remote.conf` corrigida para `root:root 0644` (estava com dono/grupo incorretos).

Hardening SSH aplicado desde a criação — CT nasceu sem usuário administrativo/sem `sudo` (template mínimo), configurado do zero no mesmo padrão do resto do homelab.

**Gotcha de update:** `apt full-upgrade` num CT recém-criado pode dar erro transitório de D-Bus (`Failed to connect to system scope bus`) que impede o `deb-systemd-invoke` de reiniciar `ssh.service` sozinho — não assumir que os serviços afetados reiniciaram; checar/reiniciar manualmente ou dar `pct reboot`.

## Incidente 2026-09-05

Dois problemas encontrados numa checagem de rotina, ambos corrigidos no mesmo dia:

- **TCP:514 não bindava** desde o boot de 03/09 15:11 (`Cannot assign requested address` — rsyslog subiu antes da interface `eth0` ter IP pronto; só UDP:514 ficava ativo). Resolvido com `systemctl restart rsyslog` depois que a rede já estava estável — voltou a bindar TCP normalmente. Se voltar a acontecer logo após boot, investigar ordering do `rsyslog.service` vs `network-online.target`.
- **`logrotate.service` marcado `failed`** (04/09 e 05/09), mas a rotação em si funcionava. Causa: sobra de arquivo `/etc/logrotate.d/remote-syslog.bak-20260828175224` (backup de edição anterior deixado dentro do próprio diretório de config, que o logrotate varre inteiro) com entrada duplicada para `messages.log`. Movido para `/root/logrotate.d-backups/` (não apagado). **Lição:** arquivo de backup de config nunca deve ficar dentro de um diretório que o próprio serviço varre (`/etc/logrotate.d/`, `/etc/rsyslog.d/` etc.) — guardar backups fora da árvore de config ativa.

## Recorrência do TCP:514 e fonte do OpenBao (2026-10-15)

- **TCP:514 caiu de novo** no boot de 2026-10-07 (mesmo erro `Cannot assign requested address`) e ficou fechado 8 dias sem ninguém perceber. Correção durável: drop-in `/etc/systemd/system/rsyslog.service.d/10-network-online.conf` com `Wants=` e `After=network-online.target`; rsyslog reiniciado e TCP voltou a escutar. Não testado com reboot. Se repetir, o ordering não basta e o próximo passo é `bindaddress` em `0.0.0.0` ou `systemd.socket`.
- **Nova fonte:** `openbao` (LXC 105, 203.0.113.15) envia o audit log do OpenBao por TCP:514 (tag `openbao-audit:`, JSON, tokens com hash). Grava em `/var/log/remote/openbao/messages.log`. Antes, a doc dizia que só o OPNsense enviava.

## TCP:514 caiu pela 3ª vez e pfSense como fonte (2026-12-12)

- **TCP:514 caiu de novo** no boot de 2026-12-02 (mesmo `Cannot assign requested address`), mesmo com o drop-in `After=network-online.target`. O ordering não basta. O UDP sobrevive porque o `imudp` usa freebind (log: `bound address ... IP free`); o `imtcp` não tem essa opção.
- **Correção:** em `/etc/rsyslog.d/10-remote.conf`, o `imtcp` ficou sem `address` (`input(type="imtcp" port="514")`), escutando em `0.0.0.0` e `[::]`. Não depende mais do IP no boot. A exposição não muda: o CT só tem `eth0` e `lo`, e o IPv6 de `eth0` é só link-local. O drop-in foi mantido. Validado com `rsyslogd -N1`, restart e `ss -lntup`. Não testado com reboot.
- **Fila do OpenBao entregue:** o audit ficou preso na fila em disco do LXC 105 (`/var/spool/rsyslog/fwd_openbao_audit.*`) desde 2026-12-02. Depois do conserto, a fila esvaziou sozinha: o último evento local (`audit.log`) é igual ao último recebido. Nada se perdeu.
- **pfSense como fonte:** configurado pela GUI (Status → System Logs → Settings): formato **syslog (RFC 5424)** para o hostname vir certo, Remote Logging ligado, origem LAN, IPv4, servidor `203.0.113.16:514` (UDP; o pfSense não envia por TCP), conteúdo *Everything*. Grava em `/var/log/remote/pfsense.particula.local/messages.log`. Chegam `filterlog`, `nginx`, `syslogd` e `sshguard`.
- ~~Sem alerta de queda do TCP~~ **Resolvido em 2026-12-12:** `/usr/local/sbin/syslog-tcp-monitor.sh` no `quark` (root:root 750, cron do root a cada 5 min) abre uma conexão TCP com `203.0.113.16:514`. Depois de 2 falhas seguidas (10 min), manda alerta `high` pelo `ntfy-alert.sh`; quando a porta volta, manda "normalizado". Estado em `/var/local/syslog-tcp-monitor/` (`falhas` = contador, `alerta` = alerta ativo). Cobre também o CT 118 parado. Não cobre UDP 514 nem fonte que parou de enviar. Testado de ponta a ponta em 2026-12-12: alerta e "normalizado" chegaram no celular.
  - Teste manual sem afetar o estado real: `sudo env SYSLOG_PORT=5999 STATE_DIR=$(mktemp -d) /usr/local/sbin/syslog-tcp-monitor.sh` (rodar 2 vezes para alertar; depois sem `SYSLOG_PORT` e com o mesmo `STATE_DIR` para normalizar).

## Todos os hosts enviam log (2026-12-22)

- Disco do servidor de log aumentado. Rotação diária, 30 arquivos, comprimidos.
- Todos os containers e o hypervisor enviam por TCP, com fila em disco: log do sistema, arquivos de log das aplicações e um sinal de vida a cada 10 min (`immark`).
- Consultas DNS não são enviadas.
- No container Alpine, `rsyslog` substituiu o syslog do BusyBox.
- Um monitor no hypervisor alerta quando um host fica 30 min sem enviar log.

## AP de Wi-Fi como fonte (2026-12-22)

- Configurado na tela "Log Settings" do AP: Save Remotely, nível `Information`, servidor o IP do servidor de log, porta 514, facility `User`.
- Fica fora do monitor de silêncio: o AP não envia sinal de vida e pode passar muito tempo sem eventos.
