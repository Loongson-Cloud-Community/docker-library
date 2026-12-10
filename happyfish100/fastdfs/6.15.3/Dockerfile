FROM lcr.loongnix.cn/library/debian:forky-slim
ADD fastdfs-6.15.3-linux-loong64.tar.gz /
RUN ldconfig
VOLUME /etc/fdfs
EXPOSE 22122 23000 8888 80
ENTRYPOINT ["/home/fastdfs.sh"]
