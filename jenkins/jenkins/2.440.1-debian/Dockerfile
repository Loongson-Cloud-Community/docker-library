#FROM lcr.loongnix.cn/library/alpine:latest AS build
FROM lcr.loongnix.cn/library/debian:20261228T203752Z

RUN apt update || apt update
#RUN apk add --no-cache \
RUN apt install -y libatomic1 \ 
    coreutils \
    curl \
    bash \
    git \
    git-lfs \
    gnupg \
    tini \
    fonts-dejavu-core \
    openssh-client \
    tzdata \
    unzip \
  && git lfs install

ENV LANG C.UTF-8

ARG TARGETARCH
ARG COMMIT_SHA

ARG user=jenkins
ARG group=jenkins
ARG uid=1000
ARG gid=1000
ARG http_port=8080
ARG agent_port=50000
ARG JENKINS_HOME=/var/jenkins_home
ARG REF=/usr/share/jenkins/ref

ENV JENKINS_HOME $JENKINS_HOME
ENV JENKINS_SLAVE_AGENT_PORT ${agent_port}
ENV REF $REF

# Jenkins is run with user `jenkins`, uid = 1000
# If you bind mount a volume from the host or a data container,
# ensure you use the same uid
#RUN mkdir -p $JENKINS_HOME \
#  && chown ${uid}:${gid} $JENKINS_HOME \
#  && addgroup -g ${gid} ${group} \
#  && adduser -h "$JENKINS_HOME" -u ${uid} -G ${group} -s /bin/bash -D ${user}
RUN mkdir -p $JENKINS_HOME \
 && groupadd -g 1000 jenkins \
 && useradd -u 1000 -g jenkins -d $JENKINS_HOME -s /bin/bash -M jenkins \
 && chown -R 1000:1000 $JENKINS_HOME

# Jenkins home directory is a volume, so configuration and build history
# can be persisted and survive image upgrades
VOLUME $JENKINS_HOME

# $REF (defaults to `/usr/share/jenkins/ref/`) contains all reference configuration we want
# to set on a fresh new installation. Use it to bundle additional plugins
# or config file with your custom jenkins Docker image.
RUN mkdir -p ${REF}/init.groovy.d

# jenkins version being bundled in this docker image
ARG JENKINS_VERSION
ENV JENKINS_VERSION ${JENKINS_VERSION:-2.442}

# jenkins.war checksum, download will be validated using it
#ARG JENKINS_SHA=0a4dee3276867329745bc9d253dad8565fab00b4c2f06e1a22d492d6d464495d
ARG JENKINS_SHA=b0bc35b59ca923629cc440d79bebfa78d67cd0448c7a485168fc2719ac445e7b

#Can be used to customize where jenkins.war get downloaded from
ARG JENKINS_URL=https://repo.jenkins-ci.org/public/org/jenkins-ci/main/jenkins-war/${JENKINS_VERSION}/jenkins-war-${JENKINS_VERSION}.war
RUN curl -fsSL ${JENKINS_URL} -o /usr/share/jenkins/jenkins.war \
  && echo "${JENKINS_SHA}  /usr/share/jenkins/jenkins.war" >/tmp/jenkins_sha \
  && sha256sum -c --strict /tmp/jenkins_sha \
  && rm -f /tmp/jenkins_sha

ENV JENKINS_UC https://updates.jenkins.io
ENV JENKINS_UC_EXPERIMENTAL=https://updates.jenkins.io/experimental
ENV JENKINS_INCREMENTALS_REPO_MIRROR=https://repo.jenkins-ci.org/incrementals
RUN chown -R ${user} "$JENKINS_HOME" "$REF"

ARG PLUGIN_CLI_VERSION=2.12.15
ARG PLUGIN_CLI_URL=https://github.com/jenkinsci/plugin-installation-manager-tool/releases/download/${PLUGIN_CLI_VERSION}/jenkins-plugin-manager-${PLUGIN_CLI_VERSION}.jar
RUN curl -fsSL ${PLUGIN_CLI_URL} -o /opt/jenkins-plugin-manager.jar

# for main web interface:
EXPOSE ${http_port}

# will be used by attached agents:
EXPOSE ${agent_port}

ENV COPY_REFERENCE_FILE_LOG $JENKINS_HOME/copy_reference_file.log

RUN mkdir -p /usr/lib/jvm
ARG JDK_CLI_URL=https://ftp.loongnix.cn/Java/openjdk17/loongson17.19.26-fx-jdk17.0.20_8-linux-loongarch64-glibc2.34.tar.gz

#RUN curl -fsSL "${JDK_CLI_URL}" -o /usr/lib/jvm/jdk.tar.gz \
#    && tar xf /usr/lib/jvm/jdk.tar.gz -C /usr/lib/jvm \
#    && mv /usr/lib/jvm/jdk-17.0.20 /usr/lib/jvm/jdk-build \
#    && /usr/lib/jvm/jdk-build/bin/jlink \
#        --add-modules java.base,java.desktop,java.logging,java.management,java.naming,java.net.http,java.rmi,java.scripting,java.sql,java.xml,java.instrument \
#        --output /usr/lib/jvm/java-17-openjdk \
#    && rm -rf /usr/lib/jvm/jdk-build /usr/lib/jvm/jdk.tar.gz
RUN curl -fsSL "${JDK_CLI_URL}" -o /usr/lib/jvm/jdk.tar.gz \
    && tar xf /usr/lib/jvm/jdk.tar.gz -C /usr/lib/jvm \
    && mv /usr/lib/jvm/jdk-17.0.20 /usr/lib/jvm/java-17-openjdk \
    && rm -rf /usr/lib/jvm/jdk.tar.gz


ENV JAVA_HOME=/usr/lib/jvm/java-17-openjdk
ENV PATH="${JAVA_HOME}/bin:${PATH}"

RUN apt-get update || apt update \
    && apt-get install -y --no-install-recommends \
        fontconfig \
        fonts-dejavu-core \
        libfreetype6 \
    && fc-cache -f \
    && rm -rf /var/lib/apt/lists/*

RUN ln -s /bin/tini /sbin/tini
USER ${user}

COPY jenkins-support /usr/local/bin/jenkins-support
COPY jenkins.sh /usr/local/bin/jenkins.sh
COPY jenkins-plugin-cli.sh /bin/jenkins-plugin-cli

ENTRYPOINT ["/sbin/tini", "--", "/usr/local/bin/jenkins.sh"]

# metadata labels
LABEL \
    org.opencontainers.image.vendor="Jenkins project" \
    org.opencontainers.image.title="Official Jenkins Docker image" \
    org.opencontainers.image.description="The Jenkins Continuous Integration and Delivery server" \
    org.opencontainers.image.version="${JENKINS_VERSION}" \
    org.opencontainers.image.url="https://www.jenkins.io/" \
    org.opencontainers.image.source="https://github.com/jenkinsci/docker" \
    org.opencontainers.image.revision="${COMMIT_SHA}" \
    org.opencontainers.image.licenses="MIT"
