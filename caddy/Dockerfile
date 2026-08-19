# Custom Caddy build with the Route53 DNS-01 plugin - not in the stock
# image, and there's no runtime plugin loading in Caddy (modules are
# statically linked), so this has to be a build step. Deliberately not
# using a third-party pre-built image (several exist) - this container
# terminates TLS in front of a secrets manager, and trusting an unofficial
# binary for that is a real supply-chain question, not just convenience.
# Both versions pinned explicitly rather than floating on `2-builder`/latest.
FROM caddy:2.11.4-builder AS builder
RUN xcaddy build v2.11.4 --with github.com/caddy-dns/route53@v1.6.2

FROM caddy:2.11.4
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
COPY Caddyfile /etc/caddy/Caddyfile
