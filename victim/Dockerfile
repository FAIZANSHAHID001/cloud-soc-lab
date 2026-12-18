FROM ubuntu:24.04
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y openssh-server apache2 curl gnupg iproute2 iputils-ping sudo && rm -rf /var/lib/apt/lists/*
# Deliberately weak lab account for brute-force simulation. Change before use.
RUN useradd -m -s /bin/bash labuser && echo 'labuser:CHANGE_ME_LAB_PASSWORD' | chpasswd && mkdir -p /var/run/sshd
RUN curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --dearmor -o /usr/share/keyrings/wazuh.gpg \
 && echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" > /etc/apt/sources.list.d/wazuh.list \
 && apt-get update && WAZUH_MANAGER='172.30.0.2' WAZUH_AGENT_NAME='victim-01' apt-get install -y wazuh-agent && rm -rf /var/lib/apt/lists/*
RUN sed -i 's/^#PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config
CMD service ssh start && service apache2 start && /var/ossec/bin/wazuh-control start && tail -f /dev/null
