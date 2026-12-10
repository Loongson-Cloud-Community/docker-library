FROM lcr.loongnix.cn/library/alpine:3.23.4 as builder

WORKDIR /

RUN apk update && \
    apk add wget

RUN wget -q https://github.com/loongarch64-releases/elasticsearch_exporter/releases/download/1.6.0/elasticsearch_exporter-1.6.0.linux-loong64.tar.gz && \
    tar xf elasticsearch_exporter-1.6.0.linux-loong64.tar.gz && \
    chmod +x /elasticsearch_exporter-1.6.0.linux-loong64/elasticsearch_exporter

FROM lcr.loongnix.cn/prometheus/busybox@sha256:d3544d02a3ca457941691389d31d05c80f2cd1547b7f0f0d6147d0850c4d65e3
LABEL maintainer="The Prometheus Authors <prometheus-developers@googlegroups.com>"

ARG ARCH="loong64"
ARG OS="linux"
COPY --from=builder /elasticsearch_exporter-1.6.0.linux-loong64/elasticsearch_exporter /bin/elasticsearch_exporter

EXPOSE      7979
USER        nobody
ENTRYPOINT  [ "/bin/elasticsearch_exporter" ]
