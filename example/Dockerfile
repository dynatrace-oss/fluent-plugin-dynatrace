FROM fluent/fluentd-kubernetes-daemonset:v1.20-debian-forward-amd64-1@sha256:f7f5741fc5c736915ba032ba1397c1b75d8f1613ccb6ebe620bf947f0f94b05a

USER root
WORKDIR /

RUN apt update && \
    apt install make gcc -y && \ 
    rm -rf /var/lib/apt/lists/* && \
    gem install fluent-plugin-dynatrace -v 0.1.6 && \
    gem install fluent-plugin-kubernetes_metadata_filter -v 2.7.2 && \
    gem install fluent-plugin-multi-format-parser && \
    gem install fluent-plugin-concat
