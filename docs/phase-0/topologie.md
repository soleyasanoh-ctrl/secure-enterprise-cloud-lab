# Topologie du lab

État à la fin de la phase 1. GitHub affiche ce schéma automatiquement. Les traits pleins existent, les éléments en pointillés sont prévus.

```mermaid
flowchart TB
    NET((Internet)) --- NAT[NAT VirtualBox]
    NAT ---|"WAN em0"| FW["fw01<br/>OPNsense 26.7.11p3"]
    PC["PC Windows<br/>192.168.56.1"] ---|"LAN em1, 192.168.56.2<br/>administration"| FW
    FW ---|"em2, lab-trunk, 802.1Q"| T{{"9 VLAN"}}
    T --- U["VLAN 10 USERS<br/>172.16.0.0/25"]
    T --- F["VLAN 20 FINANCE<br/>172.16.0.128/26"]
    T --- A["VLAN 30 ADMIN<br/>172.16.0.192/27"]
    T --- I["VLAN 40 IT<br/>172.16.0.224/27"]
    T --- D["VLAN 50 DMZ<br/>172.16.1.0/28"]
    T --- P["VLAN 60 APP<br/>172.16.1.32/27"]
    T --- B["VLAN 70 DATA<br/>172.16.1.64/28"]
    T --- S["VLAN 80 SIEM<br/>172.16.1.80/28"]
    T --- M["VLAN 99 MGMT<br/>172.16.1.16/29"]
    I --- C["client01<br/>déplacé dans 10, 20, 30 puis 40"]
    D -.- PX["proxy01, prévu"]
    P -.- AP["app01, prévu"]
    B -.- DB["db01, prévu"]
    S -.- W["wazuh01, prévu"]
    M -.- DC["dc01 et bastion01, prévus"]
```

`fw01` est le seul passage entre les zones. C'est donc lui qui autorise ou bloque chaque échange.
