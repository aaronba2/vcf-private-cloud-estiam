# P4 - Infrastructure réseau NSX en ligne de commande

Environnement : HOL-2704-02

- Sortie Nord-Sud : 2 Edge (cluster edgecl-mgmt-a), Tier-0 Actif/Passif AS 65003, eBGP avec le réseau physique AS 65000
- VPC : Corp-VPC (sous-réseau public, web-01a) et Shared SVC VPC (sous-réseaux Private-TGW et Private-VPC, app-01a et db-01a)
- Isolation des flux validée par tests de connectivité
- Deux applications web publiées sur web-01a (HTTP 200)
- Configuration 100 % en ligne de commande : API REST NSX, PowerCLI, SSH

Dépôt complet : https://github.com/dspitech/Projets-VCF-ESTIAM
