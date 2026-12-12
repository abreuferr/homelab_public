# FreshRSS

`freshrss.particula.local` (203.0.113.18), Debian, Apache2 + PHP, instalação em `/opt/freshrss` (DocumentRoot `/opt/freshrss/p`). Autenticação `form`.

## API (apps móveis, ex.: Capy Reader)

- `api_enabled => true` em `/opt/freshrss/data/config.php` (habilitado em 2026-11-22).
- Senha de API por usuário, separada da senha de login. **Definir pela UI** (Configurações → Perfil → Senha da API). A CLI `cli/update-user.php --api-password '<senha>'` expõe a senha em `ps` e no histórico do shell; evitar. O valor não fica neste repositório.
- Endpoint Google Reader: `https://freshrss.particula.local/api/greader.php` (responde `OK` quando ativo).
- No app: servidor `https://freshrss.particula.local`, usuário e senha de API.

## HTTPS

- Vhost `*:443` em `/etc/apache2/sites-available/freshrss-ssl.conf` (`a2enmod ssl`, `a2ensite freshrss-ssl`). TLS 1.2 e 1.3. O vhost `*:80` faz `Redirect permanent /` para `https://freshrss.particula.local/` (2026-11-22), para que login e senha de API nunca trafeguem em HTTP.
- Certificado emitido pela CA interna (`pki_int`, role `particula-local`, `CN=freshrss.particula.local`, IP SAN 203.0.113.18, TTL 8760h, vence em 2027-11-22). Ver [../seguranca/pki-ca-openbao.md](../seguranca/pki-ca-openbao.md).
- Arquivos em `/etc/ssl/freshrss/`: `server.crt` e `ca-chain.pem` (644), `server.key` (600 root:root). `ca-chain.pem` inclui a raiz, buscada à parte em `/v1/pki_root/ca/pem` (gotcha de `ca_chain` incompleta já documentado em [mariadb-galera.md](mariadb-galera.md)).
- Emissão feita com token escopado (policy `pki-issue-https`, apagada em 2026-12-12; TTL 15 min, `use-limit=2`). O token de login foi revogado com `revoke-self`, o que revoga também o filho. **Na renovação (até 2027-11-22):** desde 2026-12-12 o login `userpass` só tem `pki-operator` e não cria token com outra policy. Emitir direto com o token do login (`pki_int/issue/particula-server`, só-web) e revogá-lo no fim.
- Cofre selado na emissão: foi preciso desselar (2 de 3 unseal keys, custódia em [../seguranca/pki-ca-openbao.md](../seguranca/pki-ca-openbao.md)) antes do login. **Selar de novo após emitir** (`sudo systemctl restart openbao`; o `bao operator seal` exige token admin). Login via `BAO_ADDR=https://203.0.113.15:8200`, pois `127.0.0.1` não consta no SAN.
- **Renovar antes de 2027-11-22.**
- **Certificado duplo RSA + ML-DSA desde 2026-12-12** (Fase 4 do [plano PQC](../planejamento/pqc-ca.md)). O vhost tem dois pares: `server-fullchain.pem` (leaf RSA + `ca-chain.pem`) com `server.key`, e `server-mldsa-fullchain.pem` (leaf + `Particula PQC Intermediate CA`) com `server-mldsa.key` (600 root:root). O `SSLCertificateChainFile` saiu: com dois certificados, cada arquivo leva a própria cadeia. Leaf ML-DSA-65 de `pki_pqc_int`, role `particula-server`, mesmos SANs, vence em **2027-12-12**. Cliente com ML-DSA (Chrome 159, OpenSSL 3.5, Go 1.27+) recebe o ML-DSA e precisa da raiz `Particula PQC Root CA`; os outros recebem o RSA. Rollback: apagar as duas linhas do par ML-DSA e, se quiser, voltar ao `SSLCertificateChainFile`; `systemctl reload apache2`.

## Cliente Android

Testado com o certificado duplo em 2026-12-12: funciona. O celular precisa confiar na raiz `Particula CA` (Configurações → Segurança → Instalar certificado → Certificado de CA). Sem isso o Capy Reader recusa o certificado. O acesso externo exige a VPN ativa.
