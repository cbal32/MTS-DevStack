# Bundled components

The ZIP packages independent local programs for development. Licenses and notices are retained in the respective component folders. DevStack configuration and launchers are separate from the server binaries.

- [MySQL Community Server 8.4.13.1 LTS for Windows x64](https://cdn.mysql.com/Downloads/MySQL-8.4/mysql-8.4.13.1-winx64.zip). Includes unmodified mysqld, mysql, mysqladmin, mysqldump, runtime libraries, plugins, ICU data and shared resources. See bin/mysql/LICENSE and bin/mysql/README. [Corresponding upstream source](https://cdn.mysql.com/Downloads/MySQL-8.4/mysql-8.4.13.1.tar.gz). The archive was checked against the detached signature from MySQL Release Engineering, fingerprint BCA43417C3B485DD128EC6D4B7B3B788A8D3785C. Original archive SHA-256 `b96b13299bd0e74deaf543ae77d7aea5dac57bfae24ae30902d8899912a43382`.
- [phpMyAdmin 5.2.3 all languages](https://files.phpmyadmin.net/phpMyAdmin/5.2.3/phpMyAdmin-5.2.3-all-languages.zip). PHP sources and notices in tools/phpmyadmin including LICENSE. DevStack supplies config.inc.php. The installer and documentation are omitted. Signature fingerprint 3D06A59ECE730EB71B511C17CE752F178259BD92. Original archive SHA-256 `2d2e13c735366d318425c78e4ee2cc8fc648d77faba3ddea2cd516e43885733f`.
- [Nginx for Windows](https://nginx.org/download/nginx-1.30.9.zip). See bin/nginx/docs for license notices. Signature fingerprint 43387825DDB1BB97EC36BA5D007C8D7C15D87369.
- Node.js, npm, PHP, Composer, Mozilla CA bundle from curl.se, Laravel, Vite and dependencies retain their upstream notices under bin and www/laravel. See composer.lock and package-lock.json for exact dependency versions.

## PHP for Windows · 2026-12-18

Official NTS x64 builds, each with a separate DevStack php.ini. SHA-256 values were checked against [PHP for Windows releases](https://downloads.php.net/~windows/releases/releases.json).

- php-8.3.38-nts-Win32-vs16-x64.zip — 609140c75d5a7af995ab350be3f5a0013940b9c36bfb5d7396ce11c94a50ca03
- php-8.4.29-nts-Win32-vs17-x64.zip — ed349675f2a8d34dd19867285465ee594e24157c4969c1fe7538366892f0eaa6
- php-8.5.14-nts-Win32-vs17-x64.zip — 4cebe0d74f4945e2713062466d5d7cd32c50868ea38bc5606fe95360d582d8ae
- php-8.6.1-nts-Win32-vs18-x64.zip — 48dc7691fd204713785e348f1556abf799524ef53694d5b237de388342dbe397

Local compatibility edit in tools/phpmyadmin/vendor/slim/psr7/src/Uri.php on 2026-12-18 replaces the deprecated is_integer alias with is_int.

## 0.9.3 additions · 2026-12-20

- [APCu 5.1.28](https://pecl.php.net/package/APCu/5.1.28), Windows x64 NTS for PHP 8.3–8.6. See scripts/apcu/README.md, LICENSE, NOTICE and SHA256SUMS. This product includes PHP software, freely available from <https://www.php.net/software/>.
- scripts/installer/laravel.zip is a minimal local Laravel 13.48.0 starter assembled from the original release dependencies. It includes its license, composer.lock and the original vendor notices. Each installation generates its own application key and MySQL credentials.
- The optional Install Kit contains unmodified [Joomla 6.2.2](https://downloads.joomla.org/cms/joomla6/6-2-2) and [WordPress 7.2](https://wordpress.org/download/releases/) release archives including their original source, licenses and notices. SHA-256 pins and download locations are in scripts/installer.cjs. The same releases may be downloaded on demand.

## Redis integration · 0.9.4

- [Redis 7.2.17 source](https://download.redis.io/releases/redis-7.2.17.tar.gz). Local static x86-64 Linux build for WSL 2. See scripts/redis-server/LICENSE.txt and PROVENANCE.txt for notices, validation and the build procedure.
- [PhpRedis 6.3.0](https://pecl.php.net/package/redis/6.3.0). PHP NTS x64 binaries for 8.3–8.6. See scripts/php-redis/LICENSE, CREDITS, README.md and SHA256SUMS.

MTS Mail uses smtp-server 3.23.0 (MIT-0), nodemailer 10.6.10 (MIT-0) and punycode.js 2.3.1 (MIT). Package licenses are included in bin/mail/node_modules under each package. The dependency lockfile is bin/mail/package-lock.json.

## 0.9.6 · Local sharing and offline installation

- scripts/qr-code contains QRCode for JavaScript, copyright (c) 2009 Kazuhiko Arase, MIT. The JavaScript files are unchanged from vendor/QRCode in qrcode-terminal 0.12.0 bundled with npm. See scripts/qr-code/LICENSE.txt.
- The full 0.9.6 ZIP includes the two unmodified upstream CMS archives described above in install-kit. The incremental update continues to support on-demand downloads.

## 0.9.7 · Bundled runtime updates

- npm CLI 10.9.11 (https://registry.npmjs.org/npm/) replaces the copy bundled with Node.js. See bin/node/node_modules/npm/LICENSE and the bundled dependency notices.
- SQLite 3.55.0 (Windows x64, https://www.sqlite.org/download.html) replaces libsqlite3.dll for PHP 8.3.38 x64 only. SQLite is in the public domain. The DLL SHA-256 is 1f6993a4eb45403b6bf7145a1f08193634aea21b69b84ee8ce5ce2861e7ac94d.
- Both copies were taken from the local DevStack updater, with file and directory checksums verified. The full distribution retains the offline installers and QR library listed above.

## 1.0.0 - Optional remote previews

- [cloudflared 2026.12.2 for Windows x64](https://github.com/cloudflare/cloudflared/releases/tag/2026.12.2), Cloudflare, Inc. Unmodified cloudflared-windows-amd64.exe is bundled as bin/cloudflared/cloudflared.exe under the [Apache License 2.0](bin/cloudflared/LICENSE). SHA-256 6957105acaf646bd45a85f651057bde93738a7124dc41d6324f8abfe530a7264.
- [Protected Quick Tunnels](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/) are an external development service. DevStack starts the connector only for an explicitly requested remote preview. The local Wi-Fi option works independently.
