FROM alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc
RUN apk add --no-cache age curl jq \
 && adduser -D -H -u 10001 backup
COPY backup.sh run.sh /
USER backup
HEALTHCHECK --interval=1h --timeout=10s --start-period=30m CMD find /target -name 'life-*.zip.age' -mtime -2 | grep -q .
CMD ["/bin/sh", "/run.sh"]
