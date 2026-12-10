FROM lcr.loongnix.cn/library/alpine:3.24.4 AS prepare

RUN apk add wget && \
    wget -O /tmp/nginx-vts-exporter.tar.gz https://cloud.loongnix.cn/releases/loongarch64/sysulq/nginx-vts-exporter/0.10.8/nginx-vts-exporter_0.10.8_linux_loong64.tar.gz && \
    mkdir -p /tmp/nginx-vts-exporter && \
    tar -xzf /tmp/nginx-vts-exporter.tar.gz -C /tmp/nginx-vts-exporter --strip-components=1

FROM lcr.loongnix.cn/prometheus/busybox:glibc-1.37.0
LABEL       Sophos <hnlq.sysu@gmail.com>

COPY --from=prepare /tmp/nginx-vts-exporter/nginx-vts-exporter  /bin/nginx-vts-exporter
COPY docker-entrypoint.sh /bin/docker-entrypoint.sh

ENV NGINX_HOST "http://localhost"
ENV METRICS_ENDPOINT "/metrics"
ENV METRICS_ADDR ":9913"
ENV DEFAULT_METRICS_NS "nginx"

ENTRYPOINT [ "docker-entrypoint.sh" ]
