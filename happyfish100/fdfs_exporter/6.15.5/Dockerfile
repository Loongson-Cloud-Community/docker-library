FROM lcr.loongnix.cn/library/debian:forky

COPY fdfs_exporter /usr/local/bin/fdfs_exporter
COPY lib/ /usr/local/lib/
COPY client.conf /etc/fdfs/client.conf

RUN mkdir -p /opt/fastdfs && chmod +x /usr/local/bin/fdfs_exporter && ldconfig

EXPOSE 9898
ENTRYPOINT ["/usr/local/bin/fdfs_exporter"]
CMD ["/etc/fdfs/client.conf", "9898"]
