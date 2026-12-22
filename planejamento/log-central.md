# Log central: todos os hosts no servidor de syslog

Objetivo (definido em 2026-12-22): um servidor guarda o log de todos os hosts e serviços da rede. Executado em 2026-12-22. Detalhes em [../servicos/syslog.md](../servicos/syslog.md).

## Pendente

- O AP de Wi-Fi: falta ver se ele envia syslog remoto.
- A estação de trabalho já enviava log; o conteúdo não foi revisado. Fica fora do monitor de silêncio, porque pode ficar desligada.
- Testar reboot dos hosts.

## Fora do escopo

- VMs locais da estação de trabalho: são criadas e apagadas com frequência. Não entram no log central nem no monitor.
