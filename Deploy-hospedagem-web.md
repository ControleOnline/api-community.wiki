# Deploy de staging e dev para hospedagem web (FTP)

As APIs de **staging** (`s.controleonline.com`) e **dev** (`d.controleonline.com`) são servidas por hospedagens web compartilhadas que só oferecem FTP (o SSH dessas hospedagens é temporário e elas não têm cron). O servidor de aplicação continua com o **cron** (`app:cron:run`) e o **WebSocket**, publicado em `wss.s.controleonline.com` e `wss.d.controleonline.com`.

## Fluxo do deploy

1. O workflow `Deploy` atualiza o servidor de aplicação por SSH, como antes (código, `composer`, migrações).
2. O passo **Mirror to web host over FTP** (só staging e dev) roda no servidor de aplicação e usa `lftp mirror --reverse --only-newer --delete` para enviar **somente os arquivos alterados**:
   - `bin`, `config`, `migrations`, `src`, `templates`, `translations`, `vendor`;
   - `public` → `public_html`;
   - arquivos da raiz: `composer.json`, `composer.lock`, `.env`, `.env.local`.
   Os diretórios próprios da hospedagem (`logs/`, `tmp/`, `.ssh/`) não são tocados.
3. O cache do Symfony é invalidado renomeando `var/cache/prod` para `var/cache/prod.old-<sha>`. A próxima requisição recria o cache; não há aquecimento.

## Limpeza dos caches antigos

Todo dia às 02:00 (horário de Brasília) o servidor de aplicação executa `/usr/local/bin/web-host-cache-cleanup`, que apaga `var/cache/prod.old-*` nas hospedagens via FTP. O resultado vai para o syslog com a tag `web-host-cache-cleanup`. As credenciais ficam em `/etc/web-host-ftp/*.env` (somente root).

## Secrets do GitHub Actions

| Ambiente | Secrets |
|---|---|
| staging | `STAGING_FTP_HOST`, `STAGING_FTP_USER`, `STAGING_FTP_PASS` |
| dev | `DEV_FTP_HOST`, `DEV_FTP_USER`, `DEV_FTP_PASS` |

O host é sempre o nome do ambiente (`s.controleonline.com` / `d.controleonline.com`), nunca IP. As senhas ficam no cofre de credenciais da organização e chegam ao `lftp` por variável de ambiente (`--env-password`), nunca pela linha de comando. Sem esses secrets o passo é pulado.
