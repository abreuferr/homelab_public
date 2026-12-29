# phpIPAM — phpipam.particula.local

LXC 119 em quark, IP 203.0.113.23. Criado em 2026-08-25 via **pacotes nativos** (nginx + php8.4-fpm + mariadb-server), não pelo script community-scripts usado por outros serviços (`pihole`/`adguard`) — decisão pontual dessa sessão, não regra permanente para futuros serviços.

## Instalação

Debian 13.1, unprivileged, 1024MB RAM, hardening SSH completo desde a criação. App via `git clone --recursive` do upstream oficial `phpipam/phpipam`, tag estável (`v1.8.2` no momento da instalação). Schema importado direto de `db/SCHEMA.sql` (sem passar pelo wizard web) — login inicial `admin`/`ipamadmin`, força troca de senha no primeiro acesso (já concluído).

Banco MariaDB local, credenciais geradas via `openssl rand`, salvas **só dentro do container** em `/root/.phpipam_dbpass` (600, root-only).

**Gotcha pós-instalação:** faltava o pacote `php-pear` — o check de requisitos do phpIPAM faz `include_once('PEAR.php')` (pacote de sistema, não os arquivos que já vêm no repo) e bloqueava a tela de login com "PHP extensions are missing" mesmo rodando nginx (mensagem sugeria Apache). Fix: `apt install php-pear` + restart do `php8.4-fpm`.

## HTTPS

Certificado leaf emitido pela CA interna via `openbao.particula.local` (mesmo padrão do resto do domínio, ver [../seguranca/pki-ca-openbao.md](../seguranca/pki-ca-openbao.md)). Nota técnica: conectar direto no IP do OpenBao falha (`VAULT_ADDR=https://127.0.0.1:8200` não funciona remotamente — o certificado não cobre esse nome); usar o hostname/IP real explícito e apontar `VAULT_CACERT` para a raiz baixada do endpoint público sem auth.

**Certificado duplo RSA + ML-DSA desde 2026-12-12** (Fase 4 do [plano PQC](../planejamento/pqc-ca.md)). Em `/etc/nginx/sites-available/phpipam.conf`, logo após o par RSA (`fullchain.crt`/`privkey.key`), um segundo par: `ssl_certificate /etc/nginx/ssl/phpipam/fullchain-mldsa.crt` (leaf + `Particula PQC Intermediate CA`) e `ssl_certificate_key /etc/nginx/ssl/phpipam/privkey-mldsa.key` (600 root:root). Leaf ML-DSA-65 de `pki_pqc_int`, role `particula-server`, mesmos SANs, vence em **2027-12-12**. Cliente com ML-DSA (Chrome 159, OpenSSL 3.5, Go 1.27+) recebe o ML-DSA e precisa da raiz `Particula PQC Root CA`; isso vale para chamadas à API com `curl` de hosts Debian 13. Rollback: apagar as duas linhas do par ML-DSA, `nginx -t`, `systemctl reload nginx`.

## Descoberta de rede (scan)

Funcional desde 2026-08-25. `www-data` (PHP-FPM) precisou da capability `cap_net_raw` no binário `ping` para abrir socket ICMP — mesmo com `exec()` liberado no `php.ini`, sem isso a descoberta falha silenciosamente. Fix: `apt install libcap2-bin` + `setcap cap_net_raw+ep /usr/bin/ping`. Subnet de exemplo `203.0.113.0/24` (já vinha no seed do schema) usada para o primeiro scan — 254 IPs escaneados, 12 hosts novos descobertos com hostname resolvido via PTR reverso (proton/neutron).

Registro DNS `phpipam.particula.local → 203.0.113.23` e PTR reverso criados via API do Technitium, ver [../rede/dns-particula-local.md](../rede/dns-particula-local.md).

## Atualização para 1.9.5 (2026-12-29)

De 1.8.2 para **1.9.5** (tag `v1.9.5`), schema de 46 para 48. A 1.9 mudou a estrutura do projeto:

- **nginx:** o `root` agora é `/var/www/phpipam/public`. `config.php`, `vendor/` e `functions/` ficam fora da área web.
- **Dependências:** Composer no lugar dos submódulos git. O `composer.phar` vem no repositório; rodar como `www-data`, não como root.

Próxima atualização: `git fetch --tags`, `git checkout v<versão>` e `php composer.phar install --no-dev --no-scripts`, tudo como `www-data`; depois migrar o banco. O git acusa centenas de arquivos modificados só por permissão: usar `-c core.fileMode=false`.

**Gotcha na migração do banco:** o `UPDATE.md` manda passar só a versão (ex. `1.8.2`) para `functions/upgrade_queries.php`. A comparação é de texto, então isso repete migrações já aplicadas. Passar `<versão>.<dbversion>` do banco, sem o último dígito da versão de correção (ex. `1.8.46`), e ler o SQL gerado antes de aplicar. A tela web de upgrade (login de admin) não tem esse problema.

Rollback: snapshot `pre_phpipam_195` do LXC 119, ou dump e configs em `/root/bkp-phpipam-1.8.2/` dentro do container (root-only).

## Alerta de instalador

O phpIPAM mostra um aviso na tela enquanto o instalador web não é desativado. Fix: em `/var/www/phpipam/config.php`, `$disable_installer = true;` (backup salvo como `config.php.bak-<data>` antes da mudança).
