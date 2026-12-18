FROM ubuntu:24.04
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y nmap hydra curl iputils-ping iproute2 && rm -rf /var/lib/apt/lists/*
CMD tail -f /dev/null
