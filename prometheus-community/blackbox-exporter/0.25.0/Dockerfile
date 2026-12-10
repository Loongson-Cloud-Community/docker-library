FROM lcr.loongnix.cn/library/alpine:3.24.4 AS prepare

RUN apk add wget && \
    wget -O /tmp/blackbox-exporter.tar.gz http://cloud.loongnix.cn/releases/loongarch64/prometheus/blackbox_exporter/0.25.0/blackbox_exporter-0.25.0.linux-loong64.tar.gz && \
    mkdir -p /tmp/blackbox-exporter && \
    tar -xzf /tmp/blackbox-exporter.tar.gz -C /tmp/blackbox-exporter --strip-components=1

FROM lcr.loongnix.cn/prometheus/busybox:glibc-1.37.0
LABEL maintainer="The Prometheus Authors <prometheus-developers@googlegroups.com>"

COPY --from=prepare /tmp/blackbox-exporter/blackbox_exporter  /bin/blackbox_exporter
COPY --from=prepare /tmp/blackbox-exporter/blackbox.yml       /etc/blackbox_exporter/config.yml

EXPOSE      9115
ENTRYPOINT  [ "/bin/blackbox_exporter" ]
CMD         [ "--config.file=/etc/blackbox_exporter/config.yml" ]
