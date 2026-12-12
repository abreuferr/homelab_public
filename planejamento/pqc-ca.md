# Plano: CA pós-quântica (PQC) para `particula.local`

Estado: **proposta, nada executado** (2026-12-12). Fase 0 parcialmente coberta pelo que já está documentado. Release notes do OpenBao 2.7 conferidas em 2026-12-12.

## Por quê

- Confidencialidade: ameaça "coletar agora, decifrar depois". Vale desde já. Esforço baixo: TLS 1.3 com troca de chaves híbrida (ML-KEM).
- Autenticação: ameaça é falsificação por computador quântico real. Urgência média, mas a raiz vale até 2036. O NIST planeja retirar os algoritmos vulneráveis dos padrões até 2035.
- O unseal não muda: Shamir 2 de 3 e o cofre simétrico não dependem de chave pública.

## Fatos (2026-12-12)

Do homelab (ver [../seguranca/pki-ca-openbao.md](../seguranca/pki-ca-openbao.md)):
- OpenBao 2.6.2 (`.deb` oficial; repositório apt `pkgs.openbao.org` adicionado em 2026-12-12, candidato 2.7.3), LXC 105, Debian 13. Config em `/etc/openbao/openbao.hcl`.
- Storage `raft` desde 2026-12-12. A remoção do storage `file` na 2.7 já não afeta.
- Cadeia: `Particula CA` (`pki_root`, 2026–2036) → `Particula Intermediate CA` (`pki_int`, 2026–2031).
- Roles `particula-local` e `particula-server`: RSA 2048, `max_ttl=8760h`.
- Listener: `tls_min_version = "tls12"`.
- CRL com `auto_rebuild=true`. OCSP não é usado.
- Pelo menos um leaf antigo (bitwarden) foi assinado direto pela raiz.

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
- Debian 13: OpenSSL 3.5 (ML-KEM híbrido preferido no TLS 1.3; X.509 com ML-DSA, RFC 9881), MariaDB 11.8, nginx 1.26.
- Suporte a certificado ML-DSA ainda desconhecido em: MariaDB Galera, `pveproxy`, Vaultwarden, phpIPAM, FreshRSS, Macs.

## Fases

**Fase 0: inventário e baseline**
- Por serviço: versão de OpenSSL/Go, tipo de chave, validade, quem valida o quê (CRL, cadeia, mTLS).
- Medir quais conexões já negociam ML-KEM híbrido.

**Fase 1: confidencialidade (sem CA nova)**
- TLS 1.3 e troca híbrida nos serviços Debian 13.
- Após o upgrade para 2.7: `tls_key_exchange_preferences` no listener do OpenBao.

**Fase 2: laboratório**
- Clonar o LXC 105 para ambiente isolado (mesmo cuidado do teste de restore: remover `net0` antes de iniciar) e subir a 2.7.
- Mount `pki-pqc` separado: raiz ML-DSA-87, intermediária ML-DSA-65. O nível é decisão pendente (padrão do OpenBao é 44).
- Roles equivalentes a `particula-local` e `particula-server`.
- Testar cada consumidor, em especial o mTLS do Galera e a validação de CRL ML-DSA.

**Fase 3: produção em paralelo**
- Criar `pki-pqc` no OpenBao de produção sem tocar em `pki_root`/`pki_int`.
- Distribuir a raiz nova nas trust stores, junto da antiga.
- Publicar CRL e cadeia em URLs novas (pelo nome, não IP).

**Fase 4: migração por ondas**
1. FreshRSS e phpIPAM (baixo risco).
2. Painel do Proxmox.
3. Galera, rolling nos 3 nós.
4. Vaultwarden: volta antes do OpenBao na recuperação de desastre. Manter certificado clássico de fallback até validar. O leaf antigo assinado pela raiz sai da intermediária.
5. O próprio OpenBao por último.

**Fase 5: consolidação e rollback**
- Hierarquia clássica ativa até todos os clientes (incluindo Macs) validarem a cadeia PQC.
- Definir data para desativar a clássica.
- Onde o servidor suportar, servir certificado clássico e PQC ao mesmo tempo. Verificar por serviço.

## Riscos

- Clientes sem ML-DSA (Go antigo, navegadores, agentes). A Fase 2 mapeia.
- Certificados e CRLs maiores. Medir no Galera.
- Upgrade 2.6.2 → 2.7.3: breaking changes conferidas acima. Snapshot raft + vzdump antes do upgrade.
- `tls_key_exchange_preferences` com só valores PQC recusa clientes sem ML-KEM. Incluir um grupo clássico na lista ou testar todos os clientes antes.
