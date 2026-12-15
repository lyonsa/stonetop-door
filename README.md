# Stonetop door

One link to the Stonetop portal that works both at home and away:
https://lyonsa.github.io/stonetop-door/

Allen's router doesn't loop its public address back inside the house, so on the home
Wi-Fi `https://stonetop.duckdns.org` can't be reached. This page compares the visitor's
public IP (from api.ipify.org) with the address the DuckDNS name points at (looked up
through Cloudflare's DNS-over-HTTPS). If they match, the visitor is at home and goes to
`http://192.168.1.103:8471`; otherwise to `https://stonetop.duckdns.org`. If either lookup
fails, it shows both links.

`…/stonetop-door/#/people` lands on `/people`, and likewise for any path.

It is a single static page with no build step. The portal itself lives in a private repo.
