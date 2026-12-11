# Invision Community 4 (IPS / IPB) - Nginx configuration for Centmin Mod

## Update - 11 December 2026

I originally put this configuration together in December 2021 and tested it with Invision Community 4.6.9+ and Centmin Mod 123.09beta01.

I have not used IPS for many years. I have reviewed and updated the original configuration in December 2026, but the revised configuration has **not been tested on a live IPS installation or a Centmin Mod server**. I have left it here as a legacy reference for anyone still running IPS4. It is not intended for IPS5, and I am not actively maintaining or supporting it.

Invision has announced that version 4 will reach end of support on 31 December 2026. I would not recommend deploying a new IPS4 installation. No Nginx configuration can compensate for an unsupported application.

## Before using this file

- This example assumes Invision Community 4 is installed in the root of the domain, using Centmin Mod's standard directory structure and local file storage. Subdirectory installations, remote storage, additional applications and API rewrites may require different rules.
- Use an up-to-date Centmin Mod installation, with its normal Git update mechanism, and PHP versions supported by your exact IPS release. The original 2021 versions are historical, not current recommendations.
- In `/etc/centminmod/custom_config.inc`, ensure `LETSENCRYPT='y'` is set if you intend to use Centmin Mod's Let's Encrypt integration. Create a new HTTPS vhost with `centmin.sh` menu option 2 (or the current documented equivalent), issue a certificate and confirm that HTTPS works first. Do not recreate an existing vhost simply to install this example.
- The certificate must cover both `MYDOMAIN.com` and `www.MYDOMAIN.com` if both names are enabled. Replace all occurrences of `MYDOMAIN.com` with your real domain, and ensure the DNS records exist. If you do not use www, omit its HTTPS redirect block and www aliases.
- Back up your existing vhost files, web files and database. Make changes on a test installation first.

## Installation

1. Use `IPS4-CentminMod-2026.conf` as a template for your existing HTTPS vhost (usually `/usr/local/nginx/conf/conf.d/MYDOMAIN.com.ssl.conf`). Do not blindly replace the Centmin Mod generated configuration.
2. Replace the domain placeholders. Compare the certificate include, generated ACME challenge handler, PHP include, static-file includes and maintenance/autoprotection includes with the files on your own server. Keep the generated certificate directives if the `.crt.key.conf` file does not exist. Preserve the actual challenge root and renewal method. Retain any necessary site-specific configuration and remove duplicate server blocks, including the superseded HTTP vhost.
3. The updated HTTP/2 directive requires Nginx 1.25.1 or later with HTTP/2 support. For older versions only, the historical syntax was `listen 443 ssl http2;` without `http2 on;`. Do not deploy obsolete Nginx versions simply to use this template.
4. Review the effective TLS settings in the Centmin Mod includes. Use TLS 1.2 and TLS 1.3. Make sure obsolete OCSP stapling directives are not enabled for Let's Encrypt certificates. Avoid duplicating SSL directives at the same configuration level. Review header inheritance: a location with its own `add_header` directives may not inherit the server-level security headers.
5. Verify the PHP include checks that a requested script exists before passing it to PHP-FPM. Check that the included protection and static-file locations cannot bypass the PHP restrictions. In particular, examine exact locations and `^~` prefixes, which can take precedence over regex locations. Review the generated `block.conf` and autoprotection rules for application-specific conflicts.
6. Test the full configuration, including all local includes, before reloading:

   ```sh
   nginx -t && systemctl reload nginx
   ```

   `nginx -T` can be used locally to inspect the effective configuration. Do not post its full output publicly without checking for sensitive information.

7. The template uses temporary HTTP 302 redirects for testing. Once both HTTP and HTTPS redirect correctly to the non-www HTTPS address, change both 302 redirects to 301 and test/reload again. HSTS is disabled initially; enable it only after confirming HTTPS works reliably and checking header inheritance. If used, increase its lifetime gradually.

## Changes made in December 2026

- Corrected the server/location block structure and restored the missing `location /` context.
- Removed the broken, truncated TLS cipher list and obsolete SSL tuning overrides. Retained Centmin Mod's managed TLS configuration.
- Updated HTTP/2 syntax and added a separate HTTPS www redirect. Retained ACME challenge handling for certificate renewal (confirm the generated handler on your server).
- Removed obsolete X-XSS-Protection, SPDY, PageSpeed and Let's Encrypt OCSP settings.
- Preserved query strings in friendly URL routing and corrected the Pages rewrite to use an internal redirect into the PHP handler.
- Reworked PHP protection in uploads, datastore, system, plugins and applications. Application interface endpoints can use the normal PHP handler; no writable uploads directory is exempted for PHP execution.
- Corrected image hotlink matching and made it optional, along with the old admin-directory block, Cloudflare settings and HSTS.

## Testing required

The template passed an isolated `nginx -t` syntax check using Nginx 1.26.3, temporary certificates and mock Centmin Mod include files. This does not validate the actual Centmin Mod includes, PHP-FPM integration or IPS functionality.

The PHP and routing changes are deliberately conservative but have not been verified with IPS. Check at least the following on a staging installation before considering deployment:

- Both hostnames, redirects, certificate renewal and TLS settings.
- Installation, upgrades, admin login, renamed admin directory (if used), and any additional access restrictions.
- Forums, friendly URLs, Pages URLs ending in `.php`, query strings, REST API and any special rewrites required by your installation.
- Member registration, profile photo uploads, attachments, themes, editor resources, third-party apps, application interface endpoints and background tasks.
- Requests for PHP files in writable directories, hidden files, configuration files, logs and non-existent scripts must be rejected. Confirm that PHP source is never served as plain text. Use harmless dummy files on staging, not malicious uploads.
- Review the Nginx and PHP-FPM error logs, and verify the expected security headers on dynamic and static responses.

The original version had a known issue with profile photo uploads when direct PHP access to the core application was blocked. The revised interface exception is intended to address that without opening the entire core application directory. This has **not** been confirmed with IPS; do not weaken the uploads protection to make it work.

If using a proxy such as Cloudflare, the optional settings are not a complete proxy security configuration. Confirm trusted proxy ranges, real client IP processing, origin restrictions and certificate renewal before enabling them.

## Credits and useful reading

Original configuration assembled using guidance from:

- [Centmin Mod community - IPB v4.1.x files](https://community.centminmod.com/threads/ipb-v4-1-x-files.4922/)
- [Invision Community - secure Nginx and PHP-FPM configuration for IPS4](https://invisioncommunity.com/forums/topic/424510-setting-up-a-secure-nginxphp-fpm-installation-for-ips4/)
- [Mozilla SSL configuration generator (historical reference)](https://ssl-config.mozilla.org/)

2026 review references:

- [Centmin Mod getting started](https://centminmod.com/getstarted)
- [Centmin Mod domain and vhost setup](https://centminmod.com/nginx_domain_dns_setup)
- [Centmin Mod configuration files](https://centminmod.com/configfiles)
- [Nginx core module and location matching](https://nginx.org/en/docs/http/ngx_http_core_module.html)
- [Nginx HTTP/2 module](https://nginx.org/en/docs/http/ngx_http_v2_module.html)
- [Nginx SSL module](https://nginx.org/en/docs/http/ngx_http_ssl_module.html)
- [Let's Encrypt - OCSP service end of life, August 2025](https://letsencrypt.org/2025/08/06/ocsp-service-has-reached-end-of-life.html)
- [Invision Community 4.7.24 release notes and end-of-support notice](https://invisioncommunity.com/release-notes/4724-r136/)

If anyone still using IPS4 finds an issue or has a tested improvement, please open an issue or submit a pull request on GitHub.

Use at your own risk. No warranty is given; refer to the repository licence.
