REGISTRY	?=lcr.loongnix.cn
ORGANIZATION	?=happyfish100
REPOSITORY	?=fastdfs
TAG		?=6.15.3
LATEST		?=false

IMAGE=$(REGISTRY)/$(ORGANIZATION)/$(REPOSITORY):$(TAG)
LATEST_IMAGE=$(REGISTRY)/$(ORGANIZATION)/$(REPOSITORY):latest

default: image

src: clean
        wget http://cloud.loongnix.cn/releases/loongarch64/happyfish100/fastdfs/6.15.3/fastdfs-6.15.3-linux-loong64.tar.gz

image: src
	docker build \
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
	rm -f fastdfs-* 
