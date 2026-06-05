# nginx-common-scan-blocklist

nginx scanner blocklist for Laravel servers.

Any Laravel server exposed to the internet immediately attracts automated scans for `.env`, `wp-config.php`, phpMyAdmin, and hundreds of other paths. This repo provides nginx `location` blocks that drop those requests at the nginx level using `return 444` (TCP close, no response), before they ever reach php-fpm.

Hits are recorded in the access log as status `444` and can be fed into fail2ban for IP banning.

## Files

| File | Purpose |
|---|---|
| `block-scanners-core.conf` | **Safe for all Laravel servers.** Blocks WordPress/CMS paths, PHP admin tools, credential file extensions, webshells, and more. |
| `block-scanners-noadmin.conf` | **Only for servers with no admin panel.** Adds blocks for `/admin`, `/backend`, `/telescope`, etc. Do not include if your app has routes at those paths. |

## Installation

```bash
# Download to nginx snippets directory
sudo curl -fsSL \
  https://raw.githubusercontent.com/catatsumuri/nginx-common-scan-blocklist/main/block-scanners-core.conf \
  -o /etc/nginx/snippets/block-scanners-core.conf

# Also download noadmin rules if your app has no admin panel
sudo curl -fsSL \
  https://raw.githubusercontent.com/catatsumuri/nginx-common-scan-blocklist/main/block-scanners-noadmin.conf \
  -o /etc/nginx/snippets/block-scanners-noadmin.conf

# Verify syntax before reloading
sudo nginx -t
```

For production use, pin to a specific commit hash rather than `main` to avoid unexpected changes:

```bash
COMMIT=6726804  # replace with the commit hash you have reviewed
sudo curl -fsSL \
  https://raw.githubusercontent.com/catatsumuri/nginx-common-scan-blocklist/${COMMIT}/block-scanners-core.conf \
  -o /etc/nginx/snippets/block-scanners-core.conf \
  && sudo nginx -t && sudo nginx -s reload
```

## nginx Configuration

```nginx
server {
    root /var/www/your-laravel-app/public;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # ============================================================
    # !! Include BEFORE location ~ \.php$ !!
    #
    # nginx evaluates regex locations in order of appearance.
    # If placed after the PHP handler, scanner paths like
    # /wp-login.php will be passed to php-fpm instead of
    # being blocked.
    # ============================================================
    include snippets/block-scanners-core.conf;
    include snippets/block-scanners-noadmin.conf;  # omit if you have an admin panel

    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

After adding the includes:

```bash
sudo nginx -s reload
```

## Updating

```bash
sudo curl -fsSL \
  https://raw.githubusercontent.com/catatsumuri/nginx-common-scan-blocklist/main/block-scanners-core.conf \
  -o /etc/nginx/snippets/block-scanners-core.conf \
  && sudo nginx -t && sudo nginx -s reload
```

## Common Pitfalls

### Include order matters

Placing the includes after `location ~ \.php$` causes scanner paths containing `.php` (e.g. `/wp-login.php`) to be matched by the PHP handler first. They will return 404 instead of 444 and will not be counted by fail2ban.

### Do not use nested location blocks for PHP extensions

The following pattern looks reasonable but silently breaks PHP execution:

```nginx
# WRONG — causes PHP source code to be served as plain text
location ~* \.(php\d*|phtml|phar)$ {
    location ~* \.(php5|php7|php8|phtml|phar)$ {
        return 444;
    }
}
```

`php\d*` matches zero or more digits, so it also matches plain `.php`. When the inner location does not match (e.g. for `index.php`), nginx falls through to the outer block which has no directives and serves the file statically. `nginx -t` passes but your app serves raw PHP source to every visitor.

The correct form is a flat location block:

```nginx
# CORRECT
location ~* \.(php5|php7|php8|phtml|phar)$ {
    return 444;
}
```

### return 444 does not write to the error log

`return 444` closes the TCP connection immediately. Nothing is written to the nginx error log. The hit is only visible in the access log as `status 444`. If you use fail2ban, point it at the access log, not the error log.

### block-scanners-noadmin.conf will break your own admin routes

If you later implement `/admin` and forget this file is included, every request to your admin panel will silently return 444. Always review this file when adding new top-level routes to your application.

## fail2ban Integration

To ban IPs that hit these blocks, watch the access log for status `444`:

```ini
# /etc/fail2ban/filter.d/nginx-444.conf
[Definition]
failregex = ^<HOST> - \S+ \[\] "[^"]*" 444

datepattern = {^LN-BEG}%%ExY(?P<_sep>[-/.])%%m(?P=_sep)%%d[T ]%%H:%%M:%%S(?:[.,]%%f)?(?:\s*%%z)?
              ^[^\[]*\[({DATE})
              {^LN-BEG}
```

```ini
# /etc/fail2ban/jail.d/nginx.conf
[nginx-444]
enabled  = true
port     = http,https
logpath  = /var/log/nginx/your-access.log
maxretry = 1
bantime  = 1w
```

The `\[\]` in `failregex` looks like it would not match `[05/Jun/2026:03:50:39 +0000]`, but fail2ban's datepattern `^[^\[]*\[({DATE})` extracts and replaces the timestamp with an empty string before applying `failregex`, so `\[\]` matches correctly. You can verify with:

```bash
sudo fail2ban-regex /var/log/nginx/your-access.log /etc/fail2ban/filter.d/nginx-444.conf
```

## What Gets Blocked

**block-scanners-core.conf**

- WordPress: `wp-login.php`, `wp-config.php`, `xmlrpc.php`, `/wp-admin/`, `/wp-includes/`, `/wp-content/`
- Joomla: `/administrator/`
- Drupal: `/sites/default/files/`, `core/install.php`
- PHP tools: `phpinfo.php`, phpMyAdmin variants
- Credential files: `.env`, `.git`, `.sql`, `.bak`, `.dump`, `.htaccess`, etc.
- Dependency files: `composer.json`, `package.json`, `yarn.lock`, etc.
- Cloud credentials: `.aws/`, `.azure/`, `.gcloud/`
- Archives: `.zip`, `.tar.gz`, `.rar`, etc.
- CGI/scripts: `/cgi-bin/`, `/scripts/`, `/shell/`, etc.
- Webshells: `c99.php`, `r57.php`, `b374k.php`, `wso.php`, etc.
- Alternate PHP extensions: `.php5`, `.php7`, `.php8`, `.phtml`, `.phar`

**block-scanners-noadmin.conf**

- Admin paths: `/admin`, `/backend`, `/cpanel`, `/webmaster`, etc.
- Laravel tools: `/telescope`, `/horizon`, `/debugbar`
- Login variants: `signin.php`, `logon.php`, etc.

## License

MIT
