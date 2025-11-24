# Laravel 12 + Breeze(API) + breeze-next 構成手順書（example.com）

## 全体像

* **バックエンド**：Laravel 12 + Breeze(API版)

  * 認証付き API を提供
* **フロントエンド**：breeze-next（Next.js + React）

  * 上記 API を叩く SPA

### ローカル構成

* API: `http://localhost:8000`
* フロント: `http://localhost:3000`

### 本番構成

* フロント: `https://example.com`（Next）
* API: `https://api.example.com`（Laravel）
* Apache が `example.com` を Next にリバプロ、`api.example.com` で Laravel を直接配信

---

## 0. 前提

* PHP 8.2+ / Composer / Node.js(or Bun)
* Laravel Installer

```bash
composer global require laravel/installer
```

* DB（SQLite / MySQL / PostgreSQL など）
* サーバは Apache（mod_proxy など使用）

---

## 1. ローカル開発環境（Laravel + breeze-next）

### 1-1. Laravel 12 バックエンド（Breeze API）のセットアップ

```bash
# プロジェクトルート
mkdir project-root
cd project-root

# Laravel プロジェクト作成
laravel new next-backend
cd next-backend
```

インストール時の対話:

* Starter kit → **None** を選択（React/Vue/Livewire は選ばない）

#### Breeze(API) インストール

```bash
composer require laravel/breeze --dev
php artisan breeze:install api
```

途中で以下のように聞かれたら、そのまま **Enter（yes）** でOK：

> One new database migration has been published. Would you like to run all pending database migrations?

まだなら `.env` で DB 設定を済ませてから:

```bash
php artisan migrate
```

#### ローカル用 .env（URL）

```env
APP_URL=http://localhost:8000
FRONTEND_URL=http://localhost:3000
```

#### バックエンド起動

```bash
php artisan serve
# http://localhost:8000
```

---

### 1-2. Next.js フロントエンド（breeze-next）のセットアップ

別ターミナルで:

```bash
cd project-root

git clone https://github.com/laravel/breeze-next.git frontend
cd frontend
npm install          # or pnpm / yarn
```

#### `.env.local` 作成

```bash
cp .env.example .env.local
```

中身を編集：

```env
NEXT_PUBLIC_BACKEND_URL=http://localhost:8000
```

#### Next 起動

```bash
npm run dev
# http://localhost:3000
```

---

### 1-3. ローカル動作確認

1. ブラウザで `http://localhost:3000` を開く
2. Register からユーザー登録
3. 開発者ツールの Network タブで
   `http://localhost:8000/register` / `login` などにリクエストが飛んでいればOK

---

### 1-4. ローカルでハマりがちなポイント

* **必ず `localhost` を使う**

  * `127.0.0.1` に混ざると CORS / Cookie 周りでおかしくなることがある
* **`.env` の `APP_URL` / `FRONTEND_URL` を揃える**

  * Sanctum など CSRF 周りでかなり重要

---

## 2. 本番環境構成（example.com / api.example.com）

ローカルで動くようになったら、本番で以下の構成にする。

* フロント：`https://example.com`（Next）
* API：`https://api.example.com`（Laravel）

### 2-1. サーバ内の配置例

* Laravel：`/var/www/example.com/app`
* Next：`/home/ubuntu/proj/frontend`

---

## 3. 本番 Apache 設定（example.com / api.example.com）

### 3-1. SSL 証明書

Certbot で 3つのドメインを含む証明書を取得しておく（済みならスキップ）：

```bash
sudo certbot --apache \
  -d example.com -d www.example.com -d api.example.com
```

証明書パス（以後これを前提に使用）：

* `/etc/letsencrypt/live/example.com/fullchain.pem`
* `/etc/letsencrypt/live/example.com/privkey.pem`

---

### 3-2. example.com（Next フロント）用 VirtualHost

#### `/etc/apache2/sites-available/example.com.conf`（:80 → :443）

```apacheconf
<VirtualHost *:80>
    ServerName example.com
    ServerAlias www.example.com
    ServerAdmin webmaster@example.com

    # HTTP → HTTPS
    RewriteEngine On
    RewriteCond %{HTTPS} off
    RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [L,R=301]

    ErrorLog ${APACHE_LOG_DIR}/example.com.error.log
    CustomLog ${APACHE_LOG_DIR}/example.com.access.log combined
</VirtualHost>
```

#### `/etc/apache2/sites-available/example.com-le-ssl.conf`（:443 → Next にリバプロ）

```apacheconf
<IfModule mod_ssl.c>
<VirtualHost *:443>
    ServerName example.com
    ServerAlias www.example.com
    ServerAdmin webmaster@example.com

    # Next.js (127.0.0.1:3000) にプロキシ
    ProxyPreserveHost On
    ProxyPass        / http://127.0.0.1:3000/
    ProxyPassReverse / http://127.0.0.1:3000/

    ErrorLog ${APACHE_LOG_DIR}/example.com.error.log
    CustomLog ${APACHE_LOG_DIR}/example.com.access.log combined

    Include /etc/letsencrypt/options-ssl-apache.conf
    SSLCertificateFile /etc/letsencrypt/live/example.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/example.com/privkey.pem
</VirtualHost>
</IfModule>
```

---

### 3-3. api.example.com（Laravel API）用 VirtualHost

#### `/etc/apache2/sites-available/api.example.com.conf`（:80 → :443）

```apacheconf
<VirtualHost *:80>
    ServerName api.example.com
    ServerAdmin webmaster@example.com

    RewriteEngine On
    RewriteCond %{HTTPS} off
    RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [L,R=301]

    ErrorLog ${APACHE_LOG_DIR}/api.example.com.error.log
    CustomLog ${APACHE_LOG_DIR}/api.example.com.access.log combined
</VirtualHost>
```

#### `/etc/apache2/sites-available/api.example.com-le-ssl.conf`（:443, Laravel public）

```apacheconf
<IfModule mod_ssl.c>
<VirtualHost *:443>
    ServerName api.example.com
    ServerAdmin webmaster@example.com

    DocumentRoot /var/www/example.com/app/public

    ErrorLog ${APACHE_LOG_DIR}/api.example.com.error.log
    CustomLog ${APACHE_LOG_DIR}/api.example.com.access.log combined

    <Directory /var/www/example.com/app/public>
        Options +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    Include /etc/letsencrypt/options-ssl-apache.conf
    SSLCertificateFile /etc/letsencrypt/live/example.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/example.com/privkey.pem
</VirtualHost>
</IfModule>
```

---

### 3-4. Apache モジュール & サイト有効化

```bash
sudo a2enmod proxy proxy_http rewrite ssl headers

sudo a2ensite example.com.conf
sudo a2ensite example.com-le-ssl.conf
sudo a2ensite api.example.com.conf
sudo a2ensite api.example.com-le-ssl.conf

# デフォルトサイト不要なら無効化
# sudo a2dissite 000-default.conf

sudo apache2ctl configtest   # Syntax OK を確認
sudo systemctl reload apache2
```

---

## 4. Laravel（API 本番）設定

### 4-1. 配置 & インストール

```bash
cd /var/www/example.com/app

composer install --no-dev
php artisan key:generate
php artisan migrate --force
```

### 4-2. パーミッション

Apache ユーザーが `www-data` の場合：

```bash
sudo chown -R www-data:www-data storage bootstrap/cache
sudo chmod -R 775 storage bootstrap/cache
```

### 4-3. `.env`（本番）

```env
APP_ENV=production
APP_DEBUG=false
APP_URL=https://api.example.com

# フロントエンド
FRONTEND_URL=https://example.com

# セッション / Sanctum
SESSION_DOMAIN=.example.com
SANCTUM_STATEFUL_DOMAINS=example.com

# DB / メールなど
DB_CONNECTION=mysql
DB_HOST=...
DB_DATABASE=...
DB_USERNAME=...
DB_PASSWORD=...
```

---

## 5. Next（breeze-next 本番）設定

### 5-1. 本番ビルド

```bash
cd /home/ubuntu/proj/frontend

npm install        # まだなら
npm run build
```

### 5-2. Next 本番用 env

`.env.production` などに：

```env
NEXT_PUBLIC_BACKEND_URL=https://api.example.com
```

（ホスティング環境によっては ENV 画面でキー・バリューを登録）

### 5-3. Next 起動（ポート 3000）

```bash
npm run start -- -p 3000
```

pm2 で常駐させる例：

```bash
npm install -g pm2
pm2 start npm --name example-frontend -- start -- -p 3000
pm2 save
pm2 startup systemd   # 指示どおりにコマンド実行
```

---

## 6. 最終動作確認

1. `https://api.example.com`

   * Laravel が動いているか（`{"Laravel": "12.x.x"}` 的なレスポンスならOK）

2. `https://example.com`

   * Next のアプリ画面が表示される
   * ブラウザの Network タブで
     `https://api.example.com/login` / `register` などにリクエストが飛んでいるか確認

これで「①：ローカル開発」と「②：example.com 本番構成」が一つの流れとしてつながった手順になる。
