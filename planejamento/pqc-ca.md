# Plano: CA pós-quântica (PQC) para `particula.local`

Estado: **Fases 0 e 1 feitas; Fase 2 quase toda feita (faltam clientes com a raiz PQC; laboratório 906 destruído em 2026-12-12); Fase 3 feita na produção (2.7.3, hierarquia `pki_pqc_root`/`pki_pqc_int` criada); Fase 4 feita: onda 1 (FreshRSS e phpIPAM) com certificado duplo, ondas 2 a 5 (AdGuard, Technitium, Proxmox, Vaultwarden, OpenBao) ficam com RSA; Fase 5 feita: clássica sem data de desativação, revisão em 2027-02** (2026-12-12). Laboratório: LXC 906 `pqc-lab` (destruído). Release notes do OpenBao 2.7 conferidas em 2026-12-12.

## Por quê

- Confidencialidade: ameaça "coletar agora, decifrar depois". Vale desde já. Esforço baixo: TLS 1.3 com troca de chaves híbrida (ML-KEM).
- Autenticação: ameaça é falsificação por computador quântico real. Urgência média, mas a raiz vale até 2036. O NIST planeja retirar os algoritmos vulneráveis dos padrões até 2035.
- O unseal não muda: Shamir 2 de 3 e o cofre simétrico não dependem de chave pública.

## Fatos (2026-12-12)

Do homelab (ver [../seguranca/pki-ca-openbao.md](../seguranca/pki-ca-openbao.md)):
- OpenBao 2.7.3 desde 2026-12-12 (repositório apt `pkgs.openbao.org`, em `apt-mark hold`; antes 2.6.2 via `.deb` oficial), LXC 105, Debian 13. Config em `/etc/openbao/openbao.hcl`.
- Storage `raft` desde 2026-12-12. A remoção do storage `file` na 2.7 já não afeta.
- Cadeia: `Particula CA` (`pki_root`, 2026–2036) → `Particula Intermediate CA` (`pki_int`, 2026–2031).
- Roles `particula-local` e `particula-server`: RSA 2048, `max_ttl=8760h`.
- Listener: `tls_min_version = "tls12"`.
- CRL com `auto_rebuild=true`. OCSP não é usado.
- O leaf antigo `bitwarden` assinado direto pela raiz era da VM 113, já apagada. O Vaultwarden atual usa leaf da intermediária (conferido na Fase 0).

**OpenBao 2.7**, conferido em 2026-12-12 no `CHANGELOG.md` e nas docs da tag `v2.7.3` (versão estável mais nova, 2026-11-19; 2.7.0 saiu em 2026-09-23):
- PKI: ML-DSA (FIPS 204) em todas as ações de CA, CSR e leaf. `key_type=mldsa`, `key_bits` = 44 (padrão), 65 ou 87.
- `signature_bits` é ignorado em emissor ML-DSA.
- OCSP: o Go não assina resposta OCSP com ML-DSA. O responder dá erro interno com emissor ML-DSA. Sem impacto aqui (só CRL), mas os clientes têm de validar uma CRL assinada com ML-DSA.
- Transit: chaves `mldsa-44`, `mldsa-65`, `mldsa-87` (gerar, importar, exportar; assinatura ML-DSA pura).
- Listener: `tls_key_exchange_preferences` com `SecP256r1MLKEM768`, `SecP384r1MLKEM1024`, `X25519MLKEM768`, `MLKEM1024`. O listener aceita certificado ML-DSA. Conexões de saída também aceitam ML-KEM e certificado ML-DSA.
- Sem menção a SLH-DSA nem a certificado híbrido/composto. Caminho: ML-DSA puro, hierarquia separada.
- Também novo: `tls_auto_reload` no listener (recarrega certificado sem SIGHUP).

**Breaking changes 2.6 → 2.7 e efeito aqui:**
- Storage `file` removido. Já resolvido (raft).
- Seals de auto-unseal e HSM viram plugin. Sem efeito (Shamir manual).
- Kerberos, LDAP, RADIUS e LDAP secrets saem do binário. Sem efeito (só `userpass` e `token`).
- `plugin_auto_register` passa a `true` por padrão. Sem efeito: o `openbao.hcl` não tem bloco `plugin` nem `plugin_directory` (conferido em 2026-12-12).
- PKI recusa FQDN com ponto final. Sem efeito: no repositório, nome com ponto final só aparece em arquivo de zona DNS, nunca em emissão (conferido em 2026-12-12).
- 2.7.1: o config padrão do pacote Linux passa a usar `pebbledb`. `/etc/openbao/openbao.hcl` é conffile do pacote e foi alterado localmente, então o dpkg vai perguntar no upgrade. **Manter a versão local**. Upgrade pelo repositório apt do OpenBao (pacote em `hold`): `apt-mark unhold openbao`, `apt-get install -o Dpkg::Options::=--force-confold openbao`, `apt-mark hold openbao`. Senão o OpenBao sobe num storage vazio.
- 2.7.3: alias de entity/group passa a ser case-sensitive por padrão, só em mounts de auth **novos**. Sem efeito nos atuais.
- `file` em `bao operator migrate` será removido na 2.8.

**A conferir** (vindo de pesquisa externa, não verificado):
- OpenSSL 3.5 com X.509 ML-DSA (RFC 9881). A troca híbrida ML-KEM já foi confirmada na Fase 0.
- Suporte a certificado ML-DSA ainda desconhecido em: `pveproxy`, Vaultwarden (rustls), AdGuard (Go), Technitium (.NET), Apache, nginx, navegadores, Macs.

## Fases

**Fase 0: inventário e baseline** — feita em 2026-12-12

Método: `openssl s_client` (OpenSSL 3.5.3, cliente padrão oferece `X25519MLKEM768` primeiro) a partir do `neutrino`, em todos os hosts do `quark` e no gateway. Versões coletadas por SSH (Vaultwarden por `pct exec`). Cadeias validadas com `-CAfile` da raiz.

| Serviço | Endpoint | Software / TLS | Grupo negociado | Certificado | Vence |
|---|---|---|---|---|---|
| OpenBao | `openbao:8200` | OpenBao 2.6.2 (Go) | X25519MLKEM768 | CA interna, RSA 2048 | 2027-10-15 |
| Proxmox | `quark:8006` | PVE 9.3.1, OpenSSL 3.5.10 | X25519MLKEM768 | CA interna, RSA 2048 | 2027-03-13 |
| FreshRSS | `freshrss:443` | Apache 2.4.71, OpenSSL 3.5.10 | X25519MLKEM768 | CA interna, RSA 2048 | 2027-11-22 |
| phpIPAM | `phpipam:443` | nginx 1.26.3, OpenSSL 3.5.10 | X25519MLKEM768 | CA interna, RSA 2048 | 2027-08-25 |
| AdGuard | `adguard:443` | AdGuard Home v1.0.2 (Go) | X25519MLKEM768 | CA interna, RSA 2048 | 2027-08-31 |
| Technitium | `proton:53443`, `neutron:53443` | .NET 10.0.16, OpenSSL 3.5.10 | X25519MLKEM768 | CA interna, RSA 2048 | 2027-08-04 |
| Vaultwarden | `vaultwarden:8000` | Vaultwarden 1.37.5 (Rocket/rustls), Alpine 3.24 | **X25519 (sem ML-KEM)** | CA interna, RSA 2048 | 2027-08-23 |
| Pi-hole | `pihole:443` | FTL v6.9 | **X25519 (sem ML-KEM)** | **autoassinado `pi.hole`**, EC P-384 | 2027-01-17 |
| pfSense | gateway `:443` | pfSense | X25519MLKEM768 | **autoassinado**, RSA 2048 | 2027-05-21 |
| Immich | `immich:2283` | — | **sem TLS** (HTTP) | — | — |
| qBittorrent | `qbittorrent:8090` | — | **sem TLS** (HTTP) | — | — |

CA: `Particula CA` (RSA 4096, sha256WithRSA, vence 2036-02-22) → `Particula Intermediate CA` (RSA 4096, vence 2031-03-11). Todo leaf da CA usa sha256WithRSA. As 8 cadeias da CA interna validam (`Verify return code: 0`). Todos aceitam TLS 1.2 e 1.3.

Achados:
- Confidencialidade: 8 de 10 endpoints TLS já negociam ML-KEM híbrido **sem nenhuma mudança**. O OpenBao 2.6.2 também (Go já prefere X25519MLKEM768); o `tls_key_exchange_preferences` da 2.7 só serve para restringir.
- Lacunas de ML-KEM: Vaultwarden (rustls sem ML-KEM nessa build) e Pi-hole (FTL). Forçando só `X25519MLKEM768`, os dois recusam o handshake.
- O Galera citado no plano original **não existe mais** (CTs 120–122 removidos). Não há mTLS no homelab hoje.
- Ninguém consulta CRL de forma automática: os clientes são navegadores e CLIs. O OCSP não é usado.
- Immich e qBittorrent servem só HTTP. O Pi-hole e o pfSense servem certificado autoassinado. Isso está fora da CA e é anterior ao PQC.

Pendências da Fase 0:
- Lista de certificados emitidos em `pki_int` (precisa unseal; o cofre estava selado).
- Clientes: navegadores, apps Bitwarden (celular e desktop), Macs, CLI `bao`. Versões e suporte a ML-DSA.
- NetBird e syslog: não expõem TLS nas portas testadas. O rsyslog do OpenBao envia por TCP sem TLS.

**Fase 1: confidencialidade (sem CA nova)** — feita em 2026-12-12, sem mudança nos hosts

- Serviços Debian 13, Proxmox, AdGuard, OpenBao e pfSense: TLS 1.3 com `X25519MLKEM768` já é o padrão (Fase 0). Nada a fazer.
- OpenBao: `tls_key_exchange_preferences` (2.7) não é necessário para ter ML-KEM. Só usar se for para restringir; nesse caso, manter um grupo clássico na lista.
- **Lacuna aceita — Vaultwarden:** o pacote do Alpine (`vaultwarden-1.37.5-r0`) usa rustls 0.23.46 com o provedor `ring`, que não tem ML-KEM. Não há opção de configuração. Proxy reverso (nginx) foi descartado pelo usuário: mais um serviço no caminho da recuperação de desastre. O cliente Bitwarden já cifra o cofre antes de enviar; o que fica exposto a "coletar agora, decifrar depois" é o tráfego de login (hash da senha mestra) e metadados. **Reavaliar** a cada upgrade do pacote: `openssl s_client -connect vaultwarden.particula.local:8000 -groups X25519MLKEM768` tem de completar o handshake.
- **Lacuna aceita — Pi-hole:** o FTL v6.9 traz Mbed TLS 4.0.0 embutido, sem ML-KEM. Painel só de admin na LAN, tráfego de pouco valor. **Reavaliar** a cada upgrade do FTL com o mesmo teste na porta 443. O certificado autoassinado `pi.hole` é item separado, fora do PQC.

**Fase 2: laboratório** — em andamento desde 2026-12-12

Decisões do usuário (2026-12-12):
- Laboratório em **LXC novo e vazio**, não clone do 105: nenhuma chave da produção sai do 105 e não precisa das chaves Shamir. O ensaio do upgrade com dados reais fica para um clone, logo antes do upgrade de produção.
- Níveis: **raiz ML-DSA-87, intermediária ML-DSA-65, leaf ML-DSA-65**.

Laboratório: LXC 906 `pqc-lab`, Debian 13, sem privilégio, `onboot 0`, IP fixo na faixa de servidores (sem registro DNS; testes com `--resolve`/`-servername`). SSH `cferreira` com as mesmas chaves dos outros hosts e o hardening padrão. OpenBao 2.7.3 do repositório apt, storage raft, cofre de **laboratório** com Shamir 1/1 e root token em `/root/lab-init.json` (600) dentro do 906 — aceitável só porque não guarda nada de produção. **Destruído em 2026-12-12** (`pct destroy 906 --purge`, volume LVM removido). Os testes de cliente que faltam usam a raiz PQC de produção.

Montado no 906:
- `pki-pqc-root` (raiz ML-DSA-87, 10 anos) → `pki-pqc-int` (intermediária ML-DSA-65, 5 anos). Roles `particula-local` e `particula-server` iguais às de produção, com `key_type=mldsa`, `key_bits=65`.
- `pki-rsa-lab`: CA RSA só para controle e teste de certificado duplo.
- Listener TLS do OpenBao na LAN com leaf ML-DSA-65; nginx 1.26.3 (443 só ML-DSA, 8443 RSA+ML-DSA); Apache 2.4.72 (9443 só ML-DSA, 9444 RSA+ML-DSA).

Resultados:

| Teste | Resultado |
|---|---|
| Emissão ML-DSA (raiz 87, intermediária 65, leaf 65) | OK. `openssl verify` OK. Leaf com 5,7 KB DER (RSA 2048 ≈ 1 KB); raiz 7,5 KB; intermediária 6,9 KB |
| CRL assinada com ML-DSA | OK. `pki-pqc-int` 3,5 KB (ML-DSA-65), `pki-pqc-root` 4,8 KB (ML-DSA-87). `openssl crl -CAfile` valida; `openssl verify -crl_check_all` recusa o revogado (`error 23 certificate revoked`) e aceita o válido |
| Servidor só ML-DSA (OpenBao, nginx, Apache) + OpenSSL 3.5 | OK. TLS 1.3, `X25519MLKEM768` + assinatura `mldsa65`. Handshake ~17 KB lidos (contra ~3,3 KB com RSA) |
| Servidor só ML-DSA + cliente TLS 1.2 ou sem `mldsa` nos sigalgs | Falha (handshake failure). ML-DSA só existe no TLS 1.3 |
| **Certificado duplo RSA+ML-DSA** (nginx e Apache: dois pares `ssl_certificate`/`SSLCertificateFile`) | OK. Cliente com `mldsa65` recebe ML-DSA; cliente clássico e TLS 1.2 recebem RSA. **Caminho para a migração sem quebrar cliente antigo** |
| curl 8.23 (OpenSSL 3.5.3) | OK nos dois modos |
| CLI `bao` 2.7.3 (Go 1.27.4) → listener ML-DSA | OK |
| **CLI `bao` 2.6.2 (Go 1.26.6) → listener ML-DSA** | **Falha** (`tls: handshake failure`). Go < 1.27 não aceita certificado ML-DSA |
| Chrome 159 (neutrino) | Oferece `mldsa44/65/87` e `X25519MLKEM768`, recebe o leaf ML-DSA-65 e recusa com `certificate unknown` porque a raiz do laboratório não está na trust store. Validação completa não testada |
| OCSP | Não testado (limitação conhecida do OpenBao com ML-DSA; o homelab não usa OCSP) |
| **AdGuard Home v1.0.2** (binário oficial, sha256 idêntico ao da produção) | **Não suporta.** A API `/control/tls/validate` recusa a chave: `tls: found unknown private key type *mldsa.PrivateKey in PKCS#8 wrapping`. O `configure` aceita com aviso, mas a porta HTTPS não sobe. Com RSA (controle) sobe. Aceita um certificado só |
| **Technitium 15.6.2 / .NET 10.0.16** (script oficial, mesmas versões da produção) | **OK.** Painel em 53443 serve o leaf ML-DSA-65 a partir de PFX (`openssl pkcs12 -export`, padrão do OpenSSL 3.5). TLS 1.3, `X25519MLKEM768`, `mldsa65`. Cliente sem ML-DSA falha. Aceita um certificado só |
| **pveproxy** (emulação: Perl 5.40 + Net::SSLeay 1.94 + AnyEvent 7.170, as mesmas chamadas de `PVE::Certificate` e `PVE::APIServer::AnyEvent` do PVE 9.3.1) | **OK no TLS.** `check_private_key` passa e o servidor `AnyEvent::TLS` serve ML-DSA-65 (TLS 1.3, `X25519MLKEM768`). Porém `get_certificate_info` dá `public-key-type` vazio (`EVP_PKEY_id = -1`: ML-DSA só existe no provider do OpenSSL 3.5, sem NID legado). A tela de certificados do Proxmox deve mostrar o tipo em branco. Aceita um certificado só (`pveproxy-ssl.pem`) |
| **pveproxy real** (quark, PVE 9.3.1, 2026-12-12, poucos minutos) | **OK.** `pvenode cert set` (mesmo caminho da tela) aceita o leaf ML-DSA-65 da CA de laboratório. Servido com TLS 1.3, `X25519MLKEM768`, `mldsa65`; handshake ~17 KB; painel 200, API sem auth 401. Cliente clássico e TLS 1.2 falham. `pvenode cert info` mostra `public-key-type` vazio, bits 15616. Rollback com `pvenode cert set` do backup: arquivos idênticos (sha256), serial `0764…FAC8` de volta, `Verify return code: 0`. O `--restart` recarrega os workers sem trocar o PID principal: o certificado novo só aparece alguns segundos depois |
| **Vaultwarden 1.37.5** (binário da produção, sha256 `b96f…c146`, copiado do LXC 110 com as bibliotecas musl e rodado no 906 com pasta de dados vazia) | **Não suporta.** Com o leaf ML-DSA-65 em `ROCKET_TLS`, o Rocket não sobe: `bad TLS private key: key parsed but is unusable` (o provedor `ring` não assina com ML-DSA). Com RSA (controle) sobe e serve, só com X25519, sem ML-KEM, igual à produção. Aceita um certificado só |

Achados para as Fases 3 e 4:
- Configurar `config/urls` **antes** de gerar raiz e intermediária. No laboratório foi depois, e os certificados de CA saíram sem AIA.
- O listener do OpenBao aceita só um certificado (`tls_cert_file`), sem modo duplo. Trocar o certificado do OpenBao para ML-DSA quebra todo cliente Go < 1.27, incluindo o `bao` 2.6.2. Atualizar todos os clientes `bao` antes.
- AdGuard Home v1.0.2 é compilado com Go 1.27.4 (o Go lê a chave ML-DSA), mas o código do próprio AdGuard só aceita RSA, ECDSA e Ed25519. Fica com RSA até uma versão nova.
- Technitium: o script de instalação atual roda o serviço como `dns-server`; o PFX precisa ser legível por esse usuário (o erro é um genérico "Error occurred during a cryptographic operation"). Na produção (proton e neutron) o serviço roda como **root**, por ser instalação antiga.
- Só nginx e Apache servem dois certificados (RSA+ML-DSA). OpenBao, Technitium, pveproxy, AdGuard e Vaultwarden aceitam um só: trocar para ML-DSA neles quebra todo cliente sem ML-DSA.

Pendências da Fase 2:
- ~~Pendências~~ Fechadas em 2026-12-12. Clientes com a raiz PQC na trust store: ~~Chrome~~ (neutrino, 2026-12-12: valida a cadeia ML-DSA completa), ~~apps Bitwarden~~ (parcial, ver abaixo), (O app Bitwarden desktop, Macs e iPhones não são usados: fora do escopo.) Trust store do sistema do neutrino: feito em 2026-12-12 (as duas raízes em `/etc/pki/trust/anchors/`; `curl` valida sem `--cacert`).

Teste dos apps Bitwarden (2026-12-12): proxy **temporário** nginx em `phpipam:8443`, servindo **só** o leaf ML-DSA-65 do phpIPAM (TLS 1.3), com `proxy_pass` para `vaultwarden:8000` (verificação do upstream ligada). Log sem URL, porque o hub de notificações leva `access_token` na query. Proxy e logs removidos no mesmo dia (logs com `shred -u`); 8443 fechada.

| Cliente | Resultado |
|---|---|
| Extensão Bitwarden no Chrome 159 (neutrino) | **OK.** Login, sincronização e notificações (101) só com ML-DSA; `X25519MLKEM768` |
| App Bitwarden no Android 17 (moto g86), raiz PQC instalada como CA de usuário | **Não suporta.** Nginx: `SSL_do_handshake() failed (no suitable signature algorithm)`: a pilha TLS do app não anuncia ML-DSA. A raiz PQC instala normalmente; o problema é só o handshake |
| App Bitwarden desktop Linux | Fora do escopo: não é usado |

Consequência: o Android só funciona com ML-DSA em serviço com certificado duplo (recebe o RSA; caso do Capy Reader no FreshRSS). Reforça RSA em todo serviço que aceita um certificado só (ondas 2 a 5). A raiz PQC continua instalada no celular.

**Fase 3: produção em paralelo** — começada em 2026-12-12

Ensaio do upgrade 2.6.2 → 2.7.3 (2026-12-12), feito:
- vzdump novo do 105 com o cofre selado: `/mnt/backup/manual-openbao-pqc-2026-12-12/vzdump-lxc-105-2026_12_12-16_24_15.tar.zst` (+ `.sha256`). Era o ponto de rollback do upgrade; **apagado em 2026-12-12** na Fase 5, depois de criada a hierarquia PQC.
- Restaurado como CT 905 **sem rede** (`--delete net0` antes de iniciar), `.deb` 2.7.3 (sha256 `0800…b935`, igual ao índice assinado do repositório) instalado com `--force-confold`. Unseal e login `userpass` pelo usuário. Validado: 2.7.3 (Go 1.27.4), raft, HA ativo; 26 certificados em `pki_int`; role RSA intacta; emitir, revogar e `crl/rotate` OK, serial de teste na CRL; `raft snapshot save` OK; `generate-root` responde. Único aviso: eleição de líder do raft ao subir (normal com um nó). CT 905 destruído em seguida.
- Lições:
  - O pacote **não reinicia** o serviço. Depois do upgrade, `systemctl restart openbao` (sela o cofre).
  - O config novo do pacote fica em `/etc/openbao/openbao.hcl.dpkg-dist` (storage `pebbledb`). Apagar para não ser usado por engano.
  - `.deb` local no `apt-get install` tem de estar fora de `/root` (o apt lê como `_apt`).
  - No `pct enter` de um restore do 105, o `/etc/profile.d/bao-addr.sh` aponta `BAO_ADDR` para o IP da produção. Num clone sem rede, exportar `BAO_ADDR=https://127.0.0.1:8200` e `BAO_TLS_SERVER_NAME=openbao.particula.local`.
  - O restore do 105 herda `protection: 1`. Para destruir o clone: `pct set 905 --protection 0` antes do `pct destroy`.
- Cobre a lacuna antiga do teste de restore: unseal e emissão a partir de um backup do 105 funcionam.

Roteiro da sessão de produção (usuário no terminal para as chaves Shamir):
1. Upgrade com o cofre selado (pode ser feito antes da sessão): `apt-mark unhold openbao`; `apt-get update`; `apt-get install -o Dpkg::Options::=--force-confold openbao=2.7.3`; `apt-mark hold openbao`; conferir `openbao.hcl` igual; apagar `openbao.hcl.dpkg-dist`; `systemctl restart openbao`.
   **Feito em 2026-12-12 20:36**: 2.7.3, raft, selado, `openbao.hcl` com o mesmo sha256, `.dpkg-dist` (pebbledb) apagado, `openbao` de volta em hold. Rollback: vzdump de 16:24 citado acima (apagado depois, na Fase 5).
2. Unseal (2 chaves), login `userpass`. Conferir versão, contagem de certificados de `pki_int` e uma emissão de teste.
3. `generate-root` (2 chaves) para o token de admin.
4. Mounts, no padrão de nomes atual (`pki_root`/`pki_int`): `pki_pqc_root` (`max-lease-ttl=87600h`) e `pki_pqc_int` (`43800h`).
5. **Antes de gerar**, `config/urls` dos dois mounts com `https://openbao.particula.local:8200/v1/<mount>/ca` e `.../crl`, e `config/crl` igual ao clássico (`auto_rebuild=true`).
6. Raiz `Particula PQC Root CA` (ML-DSA-87, `ttl=87600h`); intermediária `Particula PQC Intermediate CA` (ML-DSA-65, CSR interno, assinada pela raiz, `ttl=43800h`, `set-signed`).
7. Roles `particula-local` e `particula-server` em `pki_pqc_int`, iguais às clássicas, com `key_type=mldsa`, `key_bits=65`.
8. Policy `pki-operator`: acrescentar os caminhos equivalentes de `pki_pqc_int` (issue nas duas roles, `certs`, `cert/*`, `revoke`, `crl/rotate` com `read`).
9. Revogar o token de admin. `openbao-fim-sessao` (snapshot + selar).
   **Passos 2–9 feitos em 2026-12-12 20:39–20:45**: unseal, conferência (2.7.3, 26 certificados, emissão RSA de teste revogada), `generate-root`, mounts, URLs, CRL (`ocsp_disable=true`), raiz ML-DSA-87 e intermediária ML-DSA-65, roles iguais às clássicas (só `key_type`, `key_bits` e `key_usage=[DigitalSignature]` diferem), `pki-operator` com os caminhos PQC, emissão ML-DSA de teste revogada e presente na CRL, snapshot `raft-20261212T204520Z.snap`, cofre selado. O token `userpass` da sessão apareceu no chat e foi revogado pelo accessor. Detalhes em [pki-ca-openbao.md](../seguranca/pki-ca-openbao.md).
10. Distribuir a raiz PQC (junto da clássica): trust store do 105 (`update-ca-certificates`, **feito**) e dos aparelhos do usuário (pendente). Testar a cadeia com `openssl verify` e nos clientes pendentes da Fase 2.

**Fase 4: migração por ondas** — começada em 2026-12-12

Onda 1 (FreshRSS e phpIPAM), feita em 2026-12-12:
- Pré-requisito: raiz PQC no NSS do Chrome do neutrino (`certutil -A -t "C,,"`, ao lado da `Particula CA`).
- Leafs ML-DSA-65 emitidos em `pki_pqc_int/issue/particula-server` (só EKU de servidor), mesmos SANs dos RSA, TTL 8760h (vencem 2027-12-12). A chave passou só por pipe no neutrino (OpenBao → memória → `cat >` no destino, umask 077); nenhuma cópia em disco fora do destino. Sessão do OpenBao fechada com `openbao-fim-sessao`.
- Certificado duplo RSA + ML-DSA nos dois. O RSA continua igual e vence na data antiga. Detalhes nos docs de cada serviço.
- Teste com OpenSSL 3.5: cliente padrão recebe ML-DSA-65 (cadeia PQC); só RSA no TLS 1.3 e TLS 1.2 recebem RSA (cadeia clássica); todos com verificação OK. Chrome 159 no neutrino e Capy Reader (Android) funcionam.
- **Achado:** todo cliente que anuncia ML-DSA recebe o leaf ML-DSA e **não** volta para o RSA se não confiar na raiz PQC. Isso inclui Chrome 159, OpenSSL 3.5 (todos os hosts Debian 13: `curl`, `wget`, Python) e Go 1.27+. Teste: `curl --cacert <só a raiz clássica>` no phpIPAM falha com erro 60. Antes de cada onda, a raiz PQC precisa estar no trust store de todo cliente com esse perfil. **Feito nos 12 hosts Debian em 2026-12-12** (ver [pki-ca-openbao.md](../seguranca/pki-ca-openbao.md)); falta o sistema do neutrino. Nenhum cliente automático do FreshRSS ou do phpIPAM foi encontrado; o uso planejado da API do phpIPAM (migração do Technitium) vai precisar da raiz PQC.
- Rollback de cada serviço: tirar o par ML-DSA do vhost e fazer reload.

1. FreshRSS e phpIPAM (baixo risco). **Feita em 2026-12-12.**
2. AdGuard e Technitium (painéis). **Bloqueada (2026-12-12), os dois ficam com RSA.**
   - AdGuard: v1.0.2 é a estável mais nova (2026-12-07) e recusa chave ML-DSA (Fase 2). A beta v1.1.0-b.2 não cita ML-DSA nas notas. Reavaliar a cada versão nova: `/control/tls/validate` com um par ML-DSA de teste.
   - Technitium: o certificado só serve o painel/API em 53443 (DoT/DoH/DoQ desligados; transferência de zona na porta 53 com TSIG, sem TLS). Nenhum cliente automático da 53443. O Technitium aceita ML-DSA (Fase 2), mas só um certificado: com ML-DSA, todo navegador sem ML-DSA perde o painel. Decisão do usuário: manter RSA. A confidencialidade já é pós-quântica (ML-KEM); o ganho do ML-DSA é só na autenticação. O painel 53443 deixa de existir na [migração para BIND9](migracao-technitium-bind9.md).
3. Painel do Proxmox. **Decidida (2026-12-12): fica com RSA.** O `pveproxy` aceita ML-DSA (Fase 2), mas serve um certificado só; cliente sem ML-DSA não completa o handshake, nem com `curl -k`. A [recuperação de desastre](../dr/RECUPERACAO-DESASTRE.md) depende do painel 8006 num dispositivo qualquer, antes de DNS e DHCP voltarem. Clientes: navegador do usuário e API (token `root@pam!root`). A confidencialidade já é pós-quântica (ML-KEM). Reavaliar quando o `pveproxy` aceitar dois certificados ou quando os clientes em geral tiverem ML-DSA.
4. Vaultwarden: **fica com certificado clássico** até o pacote usar um provedor com ML-DSA (`aws-lc-rs`); o binário atual nem sobe com chave ML-DSA (Fase 2). Mesmo teste de reavaliação da lacuna de ML-KEM. Volta antes do OpenBao na recuperação de desastre.
5. O próprio OpenBao por último. **Decidida (2026-12-12): o listener fica com RSA.** Um certificado só por listener; as URLs de AIA e CRL de **todas** as CAs (clássica e PQC) apontam para `openbao.particula.local:8200`. Com ML-DSA, cliente sem ML-DSA perderia cadeias, CRLs, interface e API das duas CAs. Alternativa avaliada e não adotada: um segundo bloco `listener` com ML-DSA em outra porta (o OpenBao aceita vários listeners); ganho pequeno (só a interface no Chrome) contra uma porta nova na CA. O CLI `bao` (Go 1.27.4 no 105) já aceita ML-DSA. A renovação do leaf do listener (vence 2027-10-15) continua RSA.

**Fase 5: consolidação e rollback** — feita em 2026-12-12

Objetivo original: hierarquia clássica ativa até todos os clientes validarem a cadeia PQC; data para desativar a clássica; certificado duplo onde o servidor suportar.

Estado final por serviço:

| Serviço | Certificado | Condição para usar ML-DSA |
|---|---|---|
| FreshRSS, phpIPAM | RSA + ML-DSA (duplo) | Feito |
| AdGuard | RSA | Versão que aceite chave ML-DSA |
| Technitium | RSA | Um certificado só; painel some na migração para BIND9 |
| Proxmox | RSA | `pveproxy` com dois certificados, ou clientes com ML-DSA em geral (inclusive o dispositivo da recuperação de desastre) |
| Vaultwarden | RSA | Pacote com `aws-lc-rs` (ML-DSA e ML-KEM) |
| OpenBao | RSA | Um certificado por listener; AIA/CRL de todas as CAs dependem dele |
| Pi-hole, pfSense | autoassinados | Fora da CA interna |

**Hierarquia clássica: sem data de desativação.** Cinco dos sete serviços da CA interna só funcionam com ela. Critérios para desativar (todos): os serviços acima aceitarem ML-DSA ou dois certificados; listener do OpenBao em ML-DSA sem perder clientes; Macs, apps Bitwarden e Android validando a cadeia PQC. Datas de revisão:
- **2027-02**: antes da primeira renovação RSA (Proxmox, 2027-03-13). Reavaliar AdGuard, `pveproxy`, Vaultwarden e clientes.
- **2030-09**: limite para decidir se a intermediária clássica (vence 2031-03-11) é renovada. Se a revisão ainda achar serviço sem ML-DSA, renovar.

Calendário de renovação (cadeia → data):
- Pi-hole (autoassinado) 2027-01-17 · Proxmox RSA 2027-03-13 · pfSense (autoassinado) 2027-05-21
- Technitium RSA 2027-08-04 · Vaultwarden RSA 2027-08-23 · phpIPAM RSA 2027-08-25 · AdGuard RSA 2027-08-31
- OpenBao RSA 2027-10-15 · FreshRSS RSA 2027-11-22 · FreshRSS e phpIPAM ML-DSA 2027-12-12
- Intermediária clássica 2031-03-11 · intermediária PQC 2031-12-11 · raiz clássica 2036-02-22 · raiz PQC 2036-12-09
- Nos serviços com certificado duplo, renovar os dois pares na mesma sessão para alinhar as datas (próxima: phpIPAM em 2027-08).

Limpeza (2026-12-12, autorizada pelo usuário): `/etc/openbao/migrate.hcl`, `/opt/openbao/data` (storage `file` antigo), `~/.gnupg` do `cferreira` no 105 (keyring vazio) e `/mnt/backup/manual-openbao-pqc-2026-12-12/` (369 MB). OpenBao conferido depois: ativo, selado, 2.7.3, raft.

Rollback de cada mudança:
- **Certificado duplo** (FreshRSS, phpIPAM): apagar as duas linhas do par ML-DSA no vhost e fazer reload. Detalhes nos docs de cada serviço.
- **Raízes nos hosts Debian**: `rm /usr/local/share/ca-certificates/particula-{pqc-,}root-ca.crt` e `update-ca-certificates --fresh`. No Chrome do neutrino: `certutil -d sql:$HOME/.pki/nssdb -D -n "Particula PQC Root CA"`.
- **Hierarquia PQC**: só os dois leafs ML-DSA dependem dela. Rollback = tirar os pares ML-DSA e revogar os dois leafs (`4a:08:…:b0:a0` e `48:67:…:6f`). Desabilitar os mounts `pki_pqc_*` apaga as chaves das CAs (irreversível); não fazer sem decisão explícita.
- **OpenBao 2.7.3**: sem downgrade. O vzdump manual de 2026-12-12 16:24 (anterior à hierarquia PQC) foi apagado. Restaurar qualquer backup anterior às 20:44 perde os mounts PQC, a policy nova e as emissões e revogações feitas depois. Ponto de restauração atual: snapshot raft `raft-20261212T205236Z.snap` e o vzdump noturno de 2026-12-13 02:05 (primeiro com 2.7.3 e a hierarquia PQC).

## Riscos

- Clientes sem ML-DSA (Go antigo, navegadores, agentes). A Fase 2 mapeia.
- Certificados e CRLs maiores. Irrelevante na LAN (handshake ML-DSA ~17 KB contra ~3,3 KB; CRL da intermediária 3,5 KB). Vaultwarden fica com RSA, então não há o que medir.
- Upgrade 2.6.2 → 2.7.3: breaking changes conferidas acima. Snapshot raft + vzdump antes do upgrade.
- `tls_key_exchange_preferences` com só valores PQC recusa clientes sem ML-KEM. Incluir um grupo clássico na lista ou testar todos os clientes antes.
