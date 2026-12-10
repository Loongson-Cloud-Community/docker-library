REGISTRY	?=lcr.loongnix.cn
ORGANIZATION	?=gaoyuan98
REPOSITORY	?=dameng_exporter
TAG		?=1.2.1
LATEST		?=false

IMAGE=$(REGISTRY)/$(ORGANIZATION)/$(REPOSITORY):$(TAG)
LATEST_IMAGE=$(REGISTRY)/$(ORGANIZATION)/$(REPOSITORY):latest
SRC_URL=https://github.com/gaoyuan98/dameng_exporter

default: image

src: clean
	git clone -b v${TAG} --depth 1 ${SRC_URL} ${REPOSITORY}-${TAG}
	cp Dockerfile ${REPOSITORY}-${TAG}

image: src
	cd ${REPOSITORY}-${TAG} && docker build \
		--build-arg http_proxy=$(http_proxy) \
		--build-arg https_proxy=$(https_proxy) \
		-t $(IMAGE) \
		.

push:
	docker push $(IMAGE)
	#latest image
	@if [ "$(LATEST)" = "true" ]; \
		then set -e; \
		docker tag $(IMAGE) $(LATEST_IMAGE); \
		docker push $(LATEST_IMAGE); \
	fi

clean:
	rm -rf ${REPOSITORY}-${TAG}
