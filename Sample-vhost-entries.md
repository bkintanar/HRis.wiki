```
## HRis -- Start
<VirtualHost *:80>
  ServerName api.hris.dev
  CustomLog "/Users/bkintanar/Sites/logs/api.hris.dev-access_log" combined
  ErrorLog "/Users/bkintanar/Sites/logs/api.hris.dev-error_log"
  DocumentRoot "/Users/bkintanar/Sites/hris/api/public"
</VirtualHost>

<VirtualHost *:80>
  ServerName web.hris.dev
  CustomLog "/Users/bkintanar/Sites/logs/web.hris.dev-access_log" combined
  ErrorLog "/Users/bkintanar/Sites/logs/web.hris.dev-error_log"
  DocumentRoot "/Users/bkintanar/Sites/hris/web/public"
</VirtualHost>
## HRis -- End
```