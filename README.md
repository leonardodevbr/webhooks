# Webhook Monitor

> **Projeto arquivado e sem manutenção.** O código fica disponível como referência. Não há suporte, correções de segurança nem instância pública em funcionamento. Se for usar, revise as dependências antes.

## O que é

Aplicação Laravel para capturar, inspecionar e retransmitir webhooks:

- **Captura**: gera uma URL única (`/{hash}` ou `/{slug}/{hash}`) que aceita qualquer método HTTP e grava cabeçalhos, query string e corpo de cada requisição.
- **Visualização**: lista as requisições recebidas em tempo real, com detalhes, marcação de lida e exclusão.
- **Retransmissão**: cadastra URLs de destino e reenvia cada webhook recebido, automaticamente ou manualmente.
- **Notificação**: avisa o navegador a cada requisição nova via **Pusher** (WebSocket) e **Web Push** (VAPID), inclusive com a aba fechada.
- **Contas e planos**: cadastro e login de usuários, URLs com slug próprio, planos de assinatura (cobrança via EfiPay) e painel administrativo de planos.

## Requisitos

- PHP 8.2 ou superior, com as extensões padrão do Laravel (`mbstring`, `openssl`, `pdo`, `curl`, `gmp` recomendada para Web Push)
- Composer 2
- Laravel 11 (instalado pelo Composer)
- Banco: MySQL 8 ou SQLite
- Node.js 18+ e npm (build do front com Vite e Tailwind)
- Conta no [Pusher Channels](https://pusher.com/channels) para as notificações em tempo real (opcional)
- Conta na [EfiPay](https://sejaefi.com.br) só se for usar os planos pagos (opcional)

## Instalação

```bash
git clone https://github.com/leonardodevbr/webhooks.git
cd webhooks

composer install
npm install

cp .env.example .env
php artisan key:generate
```

Configure o banco no `.env` (veja a seção de variáveis) e rode:

```bash
php artisan migrate
php artisan db:seed          # cria os planos e o usuário administrador
npm run build                # ou "npm run dev" durante o desenvolvimento
php artisan serve
```

A aplicação fica em `http://localhost:8000`. Para receber webhooks de serviços externos em ambiente local, exponha a porta com um túnel (Cloudflare Tunnel, ngrok etc.) e ajuste `APP_URL`.

## Variáveis do `.env`

### Aplicação e banco

| Variável | Para que serve |
|---|---|
| `APP_NAME`, `APP_URL` | Nome exibido e URL pública. As URLs de webhook geradas usam `APP_URL`. |
| `APP_KEY` | Gerada por `php artisan key:generate`. Nunca versione. |
| `DB_CONNECTION` | `sqlite` (padrão) ou `mysql`. |
| `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` | Usadas com `mysql`. Com `sqlite`, o banco fica em `database/database.sqlite`. |
| `QUEUE_CONNECTION` | `database` por padrão. A fila processa retransmissões e notificações. |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Usuário administrador criado pelo `AdminUserSeeder`. |

### Pusher (notificação em tempo real)

Crie um app em Pusher Channels e copie as credenciais da aba *App Keys*:

| Variável | Para que serve |
|---|---|
| `BROADCAST_CONNECTION` | `pusher` para ativar; `log` para desligar. |
| `PUSHER_APP_ID`, `PUSHER_KEY`, `PUSHER_SECRET` | Credenciais do app. O `PUSHER_SECRET` é sigiloso. |
| `PUSHER_CLUSTER` | Cluster do app (ex.: `sa1`, `us2`). |
| `PUSHER_CHANNEL` | Nome do canal em que o front escuta os eventos. Qualquer string. |

Se o Pusher estiver indisponível ou mal configurado, o webhook continua sendo gravado; só a notificação falha.

### Web Push (VAPID)

O Web Push usa um par de chaves VAPID. Gere com a própria biblioteca do projeto:

```bash
php -r 'require "vendor/autoload.php"; print_r(Minishlink\WebPush\VAPID::createVapidKeys());'
```

ou, se preferir Node:

```bash
npx web-push generate-vapid-keys
```

| Variável | Para que serve |
|---|---|
| `VAPID_PUBLIC_KEY` | Chave pública, enviada ao navegador na inscrição. |
| `VAPID_PRIVATE_KEY` | Chave privada, usada para assinar as notificações. Sigilosa. |

As inscrições dos navegadores ficam em `storage/push-subscriptions.json`, que é gerado em tempo de execução e está no `.gitignore`. Web Push exige HTTPS (ou `localhost`).

### Pagamentos (opcional)

| Variável | Para que serve |
|---|---|
| `PAYMENT_PROVIDER` | Provedor de cobrança dos planos. Hoje só `efipay`. |
| `EFI_PAY_KEY`, `EFI_PAY_SECRET` | Client ID e Client Secret da aplicação na EfiPay. |
| `EFI_PAY_BASE_URL` | URL da API (homologação ou produção). |
| `EFI_PAY_NOTIFICATION_URL` | URL pública que recebe os avisos da EfiPay (`/notifications/efipay/_listener`). |

### E-mail (opcional)

`MAIL_*` segue o padrão do Laravel. `RESEND_KEY` é usada se `MAIL_MAILER=resend`.

## Fila

Retransmissões e notificações rodam na fila. Em desenvolvimento:

```bash
php artisan queue:work
```

Em produção, mantenha o worker vivo com systemd, Supervisor ou um container dedicado, por exemplo:

```bash
php artisan queue:work --queue=default --sleep=3 --tries=3 --timeout=50 --max-time=3600
```

## Testes

Os testes usam `.env.testing` (SQLite em memória, Pusher e Web Push com valores falsos):

```bash
php artisan test
# ou
vendor/bin/phpunit
```

O workflow `.github/workflows/tests.yml` roda a suíte no GitHub Actions.

## Licença

MIT.
