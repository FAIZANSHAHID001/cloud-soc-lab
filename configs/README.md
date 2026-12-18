# Config notes

- Wazuh single-node compose: every published port rebound to 127.0.0.1 before first start (manager 1514/1515/514/55000, indexer 9200, dashboard 8443 to 5601). Docker published ports bypass UFW, so binding is the control. Dashboard reached only through an SSH tunnel.
- Indexer kernel setting: vm.max_map_count=262144 persisted in /etc/sysctl.d/99-wazuh-indexer.conf.
- Suricata af-packet interfaces: eth0 and the soc-lab Docker bridge. ET Open rules via suricata-update.
- UFW: default deny incoming, allow OpenSSH only.
