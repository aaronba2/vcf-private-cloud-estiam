# Cloud privé VMware Cloud Foundation 9

Projet de groupe du cours Virtual Data Center Automation (5VIRTDC), ESTIAM Paris, CCSN E5, décembre 2026.

Mise en place d'un cloud privé VMware Cloud Foundation 9.1, puis automatisation, réseau, supervision et sécurité. Chaque projet est réalisé dans un Hands-on Lab VMware, sur la même architecture de référence VCF 9 (site A).

## Architecture de référence

| Domaine | Composants |
|---|---|
| Gestion | vCenter, NSX Manager, SDDC Manager, VCF Operations, VCF Automation, cluster Edge et Tier-0 (eBGP vers le réseau physique) |
| Charge de travail | vCenter et cluster vSAN ESA, Supervisor, VPC NSX et VM des utilisateurs |

## Projets

| Projet | Sujet | Environnement | Livrable |
|---|---|---|---|
| P1 | Mise en place d'un cloud privé avec VCF Automation | HOL-2711-21 | [Rapport](P1/Projet1_Cloud_prive_VCF_Automation.pdf) |
| P3 | Automatisation du déploiement des VM (blueprints YAML) | HOL-2711-24 | [Rapport](P3/Projet3_Automatisation_deploiement_VM.md) |
| P4 | Infrastructure réseau NSX en ligne de commande | HOL-2704-02 | [Résumé](P4/README.md) · [Dépôt](https://github.com/dspitech/Projets-VCF-ESTIAM) |
| P9 | Supervision et optimisation des ressources | HOL-2704-04, HOL-2711-03 | [Résumé](P9/README.md) · [Dépôt](https://github.com/aaronba2/vcf-private-cloud-monitoring) |
| P10 | Sécurisation et gouvernance du cloud | HOL-2770-03, HOL-2711-21 | [Résumé](P10/README.md) · [Dépôt](https://github.com/aaronba2/vcf-cloud-security-governance) |

## Fil conducteur

1. **Construire (P1)** : Provider, organisation, projet, namespace, première VM en libre-service vérifiée dans vCenter.
2. **Automatiser (P3)** : VM décrite en YAML dans un blueprint, redéployable à l'identique.
3. **Connecter (P4)** : sortie Nord-Sud (Edge, Tier-0, BGP), VPC et sous-réseaux, flux testés, applications web publiées.
4. **Superviser (P9)** : métriques du cluster, tests de charge CPU et disque, VMmark, rightsizing.
5. **Sécuriser (P10)** : identités LDAP, rôles, quotas, politiques de bail, pare-feu distribué (82 règles), audit.

## Contenu du dépôt

```
P1/    rapport du projet 1
P3/    rapport du projet 3
P4/    résumé et lien vers le dépôt du projet 4
P9/    résumé et lien vers le dépôt du projet 9
P10/   résumé et lien vers le dépôt du projet 10
```

## Équipe

Jihane FATHI, Pape LO, Fatou FATY, Elodie IPARRAGUIRRE, Nina-merveille TCHAMBA-NGUETGNIA, Arouna BA.
