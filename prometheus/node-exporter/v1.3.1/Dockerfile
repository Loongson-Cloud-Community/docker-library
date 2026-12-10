FROM lcr.loongnix.cn/library/alpine:3.23.4 as builder

WORKDIR /

RUN apk update && \
    apk add wget

RUN wget -q http://cloud.loongnix.cn/releases/loongarch64/prometheus/node_exporter/v1.3.1/node_exporter-1.3.1.linux-loong64.tar.gz && \
    tar xf node_exporter-1.3.1.linux-loong64.tar.gz && \
    chmod +x /node_exporter-1.3.1.linux-loong64/node_exporter

FROM lcr.loongnix.cn/prometheus/busybox@sha256:d3544d02a3ca457941691389d31d05c80f2cd1547b7f0f0d6147d0850c4d65e3
LABEL maintainer="The Prometheus Authors <prometheus-developers@googlegroups.com>"

ARG ARCH="loong64"
ARG OS="linux"
COPY --from=builder /node_exporter-1.3.1.linux-loong64/node_exporter /bin/node_exporter

EXPOSE      9100
USER        nobody
ENTRYPOINT  [ "/bin/node_exporter" ]
