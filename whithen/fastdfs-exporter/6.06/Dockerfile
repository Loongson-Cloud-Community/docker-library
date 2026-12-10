FROM lcr.loongnix.cn/library/alpine:3.24.4 as git

RUN apk add git \
  && cd /srv && git clone https://github.com/happyfish100/libfastcommon.git \
  && cd libfastcommon; git checkout V1.0.43 \
  && cd /srv &&  git clone https://github.com/happyfish100/fastdfs.git \
  && cd fastdfs; git checkout V6.06

FROM lcr.loongnix.cn/library/debian:forky
LABEL maintainer="1045002003@qq.com"

COPY --from=git /srv /srv
COPY requirements.txt /tmp/requirements.txt
COPY . /opt/

RUN apt-get update -y \
  && apt-get install build-essential -y \
  && cd /srv/libfastcommon \
  && sh -e ./make.sh clean && sh -e ./make.sh && sh -e ./make.sh install \
  && cd /srv/fastdfs \
  && sh -e ./make.sh clean && sh -e ./make.sh && sh -e ./make.sh install \
  && sh -e ./setup.sh /etc/fdfs \
  && sed -i 's#base_path.*=.*#base_path=/tmp#g' /etc/fdfs/client.conf \
  && apt install python3 python3-prometheus-client python3-flask gunicorn -y \
  && apt-get clean \
  && rm -rf /srv

WORKDIR /opt
EXPOSE 9018
CMD ["gunicorn", "--workers=4", "src.wsgi:app", "-b 0.0.0.0:9018"]
