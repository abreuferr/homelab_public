# Plano: migrar o storage do OpenBao de `file` para `raft`

Estado: **executado em 2026-12-12**, passos 1 a 12 (o 11, snapshot, na mesma data, com policy `raft-snapshot` sem `sudo` e o script `openbao-fim-sessao`). Passo 13 (limpeza) pendente. Resultado em [../seguranca/pki-ca-openbao.md](../seguranca/pki-ca-openbao.md), item 8.

Desvios do plano na execução:
- Passo 1: o backup avulso foi para `/mnt/backup/manual-openbao-raft-2026-12-12/`. Uma pasta `proxmox-*` contaria na retenção de 2 dias do `proxmox-backup.sh` e tiraria um backup diário da fila.
- Passo 2: contagem tirada do inventário do mesmo dia (25 em `pki_int`), para não fazer um unseal extra.
- Passo 10: `raft list-peers` e `pki_root/certs` dão 403 com a `pki-operator`. O nó foi conferido pelo journal e a raiz pelo endpoint público `pki_root/ca/pem`.

## Por quê

- O storage `file` está obsoleto. O journal do OpenBao avisa: será **removido no 2.7.0**. Atualizar o pacote sem migrar antes deixa o OpenBao sem subir com os dados atuais.
- O `openbao` está fora do `unattended-upgrades`. Não há risco imediato; a migração só precisa acontecer antes da próxima atualização manual.
- Ganho extra: o `raft` tem `bao operator raft snapshot save`, um backup consistente com o serviço no ar. Hoje o backup é só o vzdump (consistente como "desligamento brusco").
- Na mesma janela: incluir `api_addr` no `openbao.hcl` (outro aviso do journal).

## Fatos (2026-12-12)

- OpenBao 2.6.2, LXC 105 (`openbao.particula.local`, 203.0.113.15), sem privilégio, Debian 13.
- Storage `file` em `/opt/openbao/data` (`openbao:openbao`, 700): 556 KiB, 95 arquivos. Disco: 2,6 GiB livres.
- Unit systemd: `User=openbao`, `ProtectSystem=full` (`/opt` gravável), `ExecReload` = SIGHUP.
- Listener TLS em `0.0.0.0:8200`. nftables no LXC restringe **só a 8200** à LAN; o resto passa (`policy accept`).
- Shamir 3 chaves, quórum 2. Unseal manual. Login `userpass` com `pki-operator` + `generate-root`.
- Nada no homelab depende do OpenBao ligado, exceto emissão e revogação de certificado.

## Decisões

| Item | Escolha | Motivo |
|---|---|---|
| Caminho do raft | `/opt/openbao/raft` (`openbao:openbao`, 700) | Mesmo pai do `file`; `ProtectSystem=full` permite escrita |
| `node_id` | `openbao` | Nó único |
| Porta de cluster | `127.0.0.1:8201` | Nó único não precisa de acesso externo; evita abrir a 8201 na LAN (o nftables não a cobre) |
| `cluster_addr` | `https://127.0.0.1:8201` | Obrigatório no raft |
| `api_addr` | `https://openbao.particula.local:8200` | Nome que está no SAN do certificado |
| `performance_multiplier` | padrão (não definir) | Nó único, carga mínima |
| Dados `file` antigos | manter até a validação, depois apagar | O `migrate` não altera a origem; é o caminho de volta |

## Pré-requisitos

- Janela de ~30 min sem precisar emitir certificado.
- 2 chaves Shamir à mão (Vaultwarden). Unseal pelo menos 1 vez; +1 `generate-root` se for criar a policy de snapshot.
- Backup recente do CT 105: rodar um vzdump avulso **antes** (passo 1), além do diário das 02:00 em `/mnt/backup`.
- Protection do CT 105 está ligado (`protection: 1`); não atrapalha `vzdump`, só `destroy`/`restore` sobre o ID.

## Passos

Comandos no LXC 105, salvo indicação. `BAO_ADDR=https://203.0.113.15:8200`.

1. **Backup avulso (no `quark`):** `vzdump 105 --mode snapshot --compress zstd --dumpdir /mnt/backup/<pasta do dia>`. Conferir `sha256sum` e `zstd -t`.
2. **Estado antes:** `bao status` (Storage Type `file`). Anotar contagem de certificados: com login `pki-operator`, `bao list pki_int/certs | wc -l`.
3. **Parar:** `sudo systemctl stop openbao`. Conferir `systemctl is-active openbao` = `inactive`.
4. **Criar destino:** `sudo install -d -o openbao -g openbao -m 700 /opt/openbao/raft`.
5. **Config de migração** em `/etc/openbao/migrate.hcl` (`openbao:openbao`, 640):
   ```hcl
   storage_source "file" {
     path = "/opt/openbao/data"
   }
   storage_destination "raft" {
     path    = "/opt/openbao/raft"
     node_id = "openbao"
   }
   cluster_addr = "https://127.0.0.1:8201"
   ```
6. **Migrar** como o usuário do serviço: `sudo -u openbao bao operator migrate -config=/etc/openbao/migrate.hcl`. Esperar `Success! All of the keys have been migrated.`
7. **Trocar o `openbao.hcl`:**
   - `storage "file" { ... }` → `storage "raft" { path = "/opt/openbao/raft"  node_id = "openbao" }`
   - No bloco `listener "tcp"`: `cluster_address = "127.0.0.1:8201"`
   - No topo: `api_addr = "https://openbao.particula.local:8200"` e `cluster_addr = "https://127.0.0.1:8201"`
   - Manter `audit`, `ui`, TLS e `tls_min_version` como estão. Permissão 640 `openbao:openbao`.
8. **Subir:** `sudo systemctl start openbao`. No journal: sem erro; sem os avisos de `file` obsoleto e de `api_addr`. `ss -lntp`: 8200 em `0.0.0.0`, 8201 só em `127.0.0.1`.
9. **Unseal** com 2 chaves. `bao status`: `Storage Type raft`, `HA Enabled true`, `Sealed false`. As chaves devem ser as mesmas (a cópia é cifrada); se forem recusadas, ir para "Volta atrás".
10. **Validar** com login `userpass`:
    - `bao list pki_int/certs | wc -l` = valor do passo 2.
    - `bao operator raft list-peers`: 1 nó, `openbao`, líder.
    - Emitir um certificado de teste em `particula-server` (`teste-raft.particula.local`, TTL 1h), revogar, `crl/rotate`, conferir o serial na CRL.
    - `generate-root -status` responde (sem 403).
    - Serviços em uso seguem com o mesmo serial (ex.: `openssl s_client` no phpIPAM e no próprio OpenBao).
11. **Snapshot (opcional, precisa de root sob demanda):** criar a policy `raft-snapshot` com `path "sys/storage/raft/snapshot" { capabilities = ["read"] }` e testar `bao operator raft snapshot save /tmp/teste.snap` com um token só dela. Se der 403, acrescentar `sudo` e testar de novo. A doc do OpenBao não deixa claro se precisa de `sudo`. Anexar ao `userpass` só se der certo. Apagar o `.snap` de teste com `shred -u`.
12. **Encerrar:** `bao token revoke -self`, `sudo systemctl restart openbao` (sela).
13. **Limpeza (depois de alguns dias sem problema):** apagar `/etc/openbao/migrate.hcl` e `/opt/openbao/data`. Os vzdump com o `file` saem na rotação de 2 dias. **Feito em 2026-12-12** (Fase 5 do [plano PQC](pqc-ca.md)); o backup avulso `manual-openbao-raft-2026-12-12` (369 MB) também foi apagado no mesmo dia.

## Volta atrás

Vale até o passo 13. O `migrate` não muda `/opt/openbao/data`, exceto por uma trava.

1. `sudo systemctl stop openbao`.
2. Voltar o `storage "file"` no `openbao.hcl` e tirar `cluster_address`, `cluster_addr` e `api_addr`.
3. Tirar a trava: `sudo -u openbao bao operator migrate -config=/etc/openbao/migrate.hcl -reset`.
4. `sudo systemctl start openbao`, unseal, validar como no passo 10.
5. Se nem isso funcionar: `pct restore` do vzdump do passo 1 (desligar o Protection antes: `pct set 105 --protection 0`).

Certificados emitidos entre o passo 9 e a volta atrás ficam só no `raft`. Por isso, não emitir nada real até a validação terminar.

## Depois

- Atualizar `seguranca/pki-ca-openbao.md` (storage, backup, hcl) e `dr/RECUPERACAO-DESASTRE.md` (restore do raft).
- Decidir se o snapshot `raft` entra no backup diário. Isso exige um token guardado no `quark` ou um processo manual. É uma decisão separada.
- Só depois da migração validada: considerar atualizar o pacote `openbao`.
