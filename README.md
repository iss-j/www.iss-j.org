# www.iss-j.org

Forwards every page of https://www.iss-j.org/ to the same page on https://iss-j.github.io/.

## Fallback: forwarding from valueserver

If GitHub Pages cannot issue a certificate for www.iss-j.org, point the DNS of iss-j.org
and www to valueserver (157.7.184.15) and replace the `.htaccess` in its document root with
`valueserver.htaccess` of this repository (keep the old one as a backup).
Then remove the custom domain from the Pages settings of this repository.
