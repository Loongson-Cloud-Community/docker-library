REGISTRY	?=lcr.loongnix.cn
ORGANIZATION	?=whithen
REPOSITORY	?=fastdfs-exporter
TAG		?=6.06
LATEST		?=false

IMAGE=$(REGISTRY)/$(ORGANIZATION)/$(REPOSITORY):$(TAG)
LATEST_IMAGE=$(REGISTRY)/$(ORGANIZATION)/$(REPOSITORY):latest
SRC_URL=https://github.com/whithen/fastdfs-exporter

default: image

src: clean
	git clone ${SRC_URL} ${REPOSITORY}
	cp Dockerfile ${REPOSITORY}

image: src
	cd ${REPOSITORY} && docker build \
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
	rm -rf ${REPOSITORY}
