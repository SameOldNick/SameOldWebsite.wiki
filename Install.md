This guide covers the setup of the SameOldWebsite web application, including server configuration and Laravel-specific configurations like Reverb (WebSocket Server). Follow these steps carefully and in order to ensure a smooth installation.

**Note**: The steps might vary based on your hosting environment. Be sure to adjust accordingly if you're using a different setup (e.g., Apache instead of Nginx, SQLite instead of MariaDB).

---

## Prerequisites

Before beginning the installation, ensure you have the following software and services available or installed on your server:

- **Operating System**: Rocky Linux, RHEL, or a similar Linux distribution
- **Web Server**: A web server capable of handling Laravel traffic:
  - [Nginx](https://nginx.org/en/download.html)
  - [Apache](https://httpd.apache.org/download.cgi)
  - [FrankenPHP](https://frankenphp.dev/)
- **Database**: A database server compatible with Laravel:
  - [MariaDB](https://mariadb.org/download/)
  - [MySQL](https://dev.mysql.com/downloads/)
  - [Microsoft SQL Server](https://www.microsoft.com/en-ca/sql-server/sql-server-downloads)
- **PHP**: Version 8.2 or higher
  - [PHP Downloads](https://www.php.net/downloads)
  - **Required PHP Extensions**:
    - `php-gd` (for image processing)
    - `php-bcmath` (for arbitrary precision mathematics)
    - `php-mbstring` (for multibyte string processing)
    - `php-openssl` (for encryption and secure data transmission)
    - `php-mysqlnd` (for interacting with MySQL/MariaDB)
    - `php-xml` (for XML processing)
    - `php-zip` (for working with ZIP archives)
    - `php-gmp` (for handling large integers)
- **Git**: For cloning repositories
  - [Git](https://git-scm.com/downloads)
- **Node.js**: Version 20.x or higher (for compiling frontend assets)
  - [Node.js](https://nodejs.org/en/download/)
- **Package Manager**: One of the following JavaScript package managers:
  - [NPM](https://github.com/npm/cli)
  - [Yarn](https://yarnpkg.com/getting-started/install)
  - [pnpm](https://pnpm.io/installation)
- **Composer**: PHP dependency manager
  - [Composer](https://getcomposer.org/download/)
- **Supervisor**: To manage Laravel queues and Reverb server as background processes
  - [Supervisor](http://supervisord.org/)

---

## 1. Clone and Configure the Laravel Project

### Clone the Repository

By default, cloning the repository will give you the latest "bleeding-edge" code from the main branch. If you prefer to use a stable, tagged release, use the instructions below.

#### Standard Clone

```bash
git clone https://github.com/SameOldNick/SameOldWebsite.git sameoldwebsite
```

#### Clone a Specific Release

To save bandwidth and ensure you are using a verified stable version (e.g., `v1.0.0`), use the `--branch` and `--depth 1` flags:

```bash
git clone --depth 1 --branch <version> https://github.com/SameOldNick/SameOldWebsite.git sameoldwebsite
```

 > Note: Replace `<version>` with the specific tag you wish to deploy. Using `--depth 1` creates a "shallow clone," which is faster and more storage-efficient as it does not download the entire git commit history.

Which version should you choose?

 * **Main Branch**: Best for contributors who want to see the latest experimental features or UI tweaks.
 * **Tagged Releases (v1.0.0)**: Best for production environments or self-hosting on your Linux server to ensure stability.

### Change to the Project Directory

```bash
cd sameoldwebsite
```

### Install Composer Packages

```bash
composer install
```

### Set Up Environment Configuration

Copy the ``.env`` file from the example and generate an application key:

```bash
cp .env.example .env
php artisan key:generate
```

Generate secrets for JSON Web Tokens (JWTs):

#### Linux

```bash
# Generates secret for authentication tokens:
sed -i "s/^LITTLEJWT_KEY_PHRASE=.*/LITTLEJWT_KEY_PHRASE=$(php artisan littlejwt:phrase -d | sed -n '/.*/{n;p}')/" .env
# Generates secret for refresh tokens:
sed -i "s/^LITTLEJWT_KEY_PHRASE_REFRESH=.*/LITTLEJWT_KEY_PHRASE_REFRESH=$(php artisan littlejwt:phrase -d | sed -n '/.*/{n;p}')/" .env
```

#### Windows (PowerShell)

```bat
# Generates secret for authentication tokens:
$phrase = php artisan littlejwt:phrase -d | Select-Object -Skip 1
(Get-Content .env) -replace "^LITTLEJWT_KEY_PHRASE=.*", "LITTLEJWT_KEY_PHRASE=$phrase" | Set-Content .env

# Generates secret for refresh tokens:
$phraseRefresh = php artisan littlejwt:phrase -d | Select-Object -Skip 1
(Get-Content .env) -replace "^LITTLEJWT_KEY_PHRASE_REFRESH=.*", "LITTLEJWT_KEY_PHRASE_REFRESH=$phraseRefresh" | Set-Content .env

```

Edit the ``.env`` file to configure the database credentials:

```bash
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=sameoldwebsite
DB_USERNAME=sameoldwebsite
DB_PASSWORD=secret
```

### Storage 

A symbolic link between the ``public/storage`` directory and the ``storage/app/public`` directory allows public access to stored files. 

To create this symbolic link, use the following command:

```bash
php artisan storage:link
```

### Permissions (Linux)

Ensure the app can write to directories like ``storage`` and ``bootstrap/cache``:

```bash
sudo chmod +x set_permissions.sh
# Change nginx to apache if using Apache
sudo ./set_permissions.sh nginx nginx
```

For security reasons, it's generally good practice to restrict access to the .env file, as it contains sensitive information:

```bash
chmod 600 .env
```

## 2. Run Laravel Setup

Run the Laravel setup command, which will call all ``setup:`` commands sequentially:

```bash
php artisan setup
```

Note: If you need to run individual setup commands, use the following order:

```bash
php artisan setup:database
php artisan setup:initial
php artisan setup:frontend
```

Add the ``-h`` option to any command to view its options.

**Important:** During the ``setup:initial`` command, make sure to note the login credentials for your web application:

```bash
User details:
+----------+--------------------------------------+
| Name     | Same Old User                        |
| Email    | admin@sameoldnick.com                |
| Password | <your password>                      |
+----------+--------------------------------------+
```

## 3. Configure Laravel Reverb (WebSocket Server)

### Install and Set Up Reverb

Run the following command to install and configure Reverb:

```bash
php artisan reverb:install
```

Start the Reverb server:

```bash
php artisan reverb:start
```

## 4. Configure Supervisor for Reverb

To run the Reverb server in the background, create the following configuration file for Supervisor at ``/etc/supervisord.d/sameoldwebsite-reverb.ini``:

```ini
[program:sameoldwebsite-reverb]
process_name=%(program_name)s_%(process_num)02d
command=php /path/to/sameoldwebsite/artisan reverb:start --no-interaction
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=nginx
numprocs=1
redirect_stderr=true
stdout_logfile=/path/to/sameoldwebsite/reverb.log
stopwaitsecs=3600
```

Restart Supervisor to apply the changes:

```bash
supervisorctl reload
```

Ensure the following environment variables in your ``.env`` file match your exposed URI for the Reverb server:

```env
REVERB_HOST="mywebsite.com"
REVERB_PORT=443
REVERB_SCHEME=https
```

You can also configure the bind address and port for the server:

```env
REVERB_SERVER_HOST=127.0.0.1
REVERB_SERVER_PORT=9000
```

For more details, refer to the [Laravel Reverb Documentation](https://reverb.laravel.com/).

## 5. Set Up Laravel Queues and Scheduler

Follow the [Laravel Queues Documentation](https://laravel.com/docs/11.x/queues#running-the-queue-worker) to configure and run your queue worker.

Set up the scheduler as outlined in the [Laravel Scheduling Documentation](https://laravel.com/docs/11.x/scheduling#running-the-scheduler).

## 6. Optimization (optional)

There's various ways to optimize Same Old Website for increased performance and responsiveness.

### Optimize Laravel

You can cache files that are commonly accessed by Laravel:

```bash
php artisan optimize
```

### Optimize Composer Autoloading

Use the following command to optimize Composer's autoloader. This can improve the speed of class loading:

```bash
composer dump-autoload --optimize
```

### Use Opcache

Enable the PHP Opcache extension on your server. Opcache stores precompiled script bytecode in memory, speeding up PHP execution. You can check and enable it in your ``php.ini``:

```ini
opcache.enable=1
opcache.memory_consumption=128
opcache.interned_strings_buffer=8
opcache.max_accelerated_files=10000
opcache.revalidate_freq=0
```

## Troubleshooting

The [Troubleshooting documentation](./Troubleshooting) has some tips on fixing some issues you might encounter.
