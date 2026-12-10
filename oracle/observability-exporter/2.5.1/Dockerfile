ARG BASE_IMAGE=lcr.loongnix.cn/library/debian:forky
FROM lcr.loongnix.cn/library/golang:1.27.4 AS build

ARG GOOS
ENV GOOS=${GOOS:-linux}

ARG GOARCH
ENV GOARCH=${GOARCH:-loong64}

ARG TAGS
ENV TAGS=${TAGS:-goora}

ARG CGO_ENABLED
ENV CGO_ENABLED=${CGO_ENABLED:-0}


WORKDIR /go/src/oracledb_exporter
RUN git clone --depth 1 --branch v2.5.1 https://github.com/oracle/oracle-db-appdev-monitoring.git . && \
    test "$(git rev-parse HEAD)" = b578a3abc050113957f7aa50e0ae8f748095fd77 && \
    rm -rf .git
RUN go mod download

ARG VERSION
ENV VERSION=${VERSION:-2.5.1}

RUN CGO_ENABLED=${CGO_ENABLED} GOOS=${GOOS} GOARCH=${GOARCH} go build --tags=${TAGS} -v -ldflags "-X main.Version=${VERSION} -s -w"

FROM ${BASE_IMAGE} AS exporter-goora

RUN apt-get update && \
    apt-get install -y --no-install-recommends ca-certificates && \
    rm -rf /var/lib/apt/lists/*

COPY --from=build /go/src/oracledb_exporter/oracle-db-appdev-monitoring /oracledb_exporter
COPY --from=build /go/src/oracledb_exporter/default-metrics.toml /default-metrics.toml

# create the mount point for alert log exports (default location)
RUN mkdir /log && chown 1000:1000 /log
RUN mkdir /wallet && chown 1000:1000 /wallet

EXPOSE 9161

USER 1000

ENTRYPOINT ["/oracledb_exporter"]
