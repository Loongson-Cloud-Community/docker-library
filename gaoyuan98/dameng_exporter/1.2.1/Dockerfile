FROM lcr.loongnix.cn/library/golang:1.27.4-alpine AS builder

ARG GIT_REVISION=7bdcb170498e6e491ba0ca3bb23bf86344f04e03
ARG GIT_BRANCH=v1.2.1
ARG GOARCH=loong64

WORKDIR /app

COPY . .

RUN go env -w GOPROXY=https://goproxy.cn,direct && go mod download

RUN GOOS=linux GOARCH=${GOARCH} go build \
    -ldflags "-s -w -X 'dameng_exporter/collector.GitRevision=${GIT_REVISION}' -X 'dameng_exporter/collector.GitBranch=${GIT_BRANCH}'" \
    -o dameng_exporter

FROM lcr.loongnix.cn/library/alpine:3.24.4

RUN apk add --no-cache tzdata
WORKDIR /app
COPY --from=builder /app/dameng_exporter .

EXPOSE 9200

ENTRYPOINT ["/app/dameng_exporter"]
