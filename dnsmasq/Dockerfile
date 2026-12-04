FROM alpine:3.20

RUN apk add --no-cache dnsmasq

EXPOSE 53/udp 53/tcp 67/udp

# -k: mantém em primeiro plano; logs vão para a saída do container
ENTRYPOINT ["dnsmasq", "-k", "--log-queries", "--log-dhcp", "--log-facility=-"]
CMD ["-C", "/etc/dnsmasq.conf"]
