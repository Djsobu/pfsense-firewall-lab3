# Laboratoire 3 : Configuration et gestion des règles de firewall avec pfSense

**Cours :** Sécurisation d'une infrastructure réseau (Cours 16, Livrable 3)
**Programme :** A.E.C. en cybersécurité et sécurité infonuagique, Cégep de Sherbrooke
**Remise :** 8 décembre 2026

Ce dépôt documente la vérification de la configuration de base du pare-feu **pfSense 2.8.1** et l'ajout de cinq règles de filtrage pour un réseau virtualisé composé d'Ubuntu Server, de Kali Linux et de Windows 10. Chaque règle est configurée, appliquée puis testée, avec captures d'écran à l'appui.

Le rapport complet se trouve dans [`rapport/Rapport_Livrable3_pfSense.docx`](rapport/Rapport_Livrable3_pfSense.docx).

## Environnement

| Machine | Adresse IP | Rôle |
|---|---|---|
| pfSense 2.8.1 | LAN 192.168.1.1 / WAN 10.30.192.133 (DHCP) | Pare-feu et passerelle |
| Kali Linux | 192.168.1.4 | Administration de pfSense, cible de la règle 2 |
| Ubuntu Server 24.04 | 192.168.1.5 | Cible de la règle 1 |
| Windows 10 | 192.168.1.40 | Poste de test des règles 3, 4 et 5 |

Réseau LAN : `192.168.1.0/24`. Interfaces : WAN = `vtnet0`, LAN = `vtnet1`.

## Résumé des règles

| Règle | Interface | Action | Protocole | Source | Destination | Description |
|---|---|---|---|---|---|---|
| R1 | WAN | Block | Any | Any | 192.168.1.5 | Bloquer l'accès externe vers Ubuntu |
| R2 | LAN | Block | Any | 192.168.1.4 | Any | Bloquer Internet pour Kali |
| R3 | LAN | Block | Any | LAN subnets | Alias `Site_Cegep` | Bloquer cegepsherbrooke.qc.ca |
| R4 | LAN | Block | ICMP (any) | LAN subnets | `! LAN subnets` | Bloquer l'ICMP du LAN vers Internet |
| R5 | LAN | Block | UDP | LAN subnets | `! LAN subnets` | Bloquer l'UDP du LAN vers Internet |

Toutes les règles sont journalisées. Sur le LAN, elles sont placées **au-dessus** de la règle « Default allow LAN to any », car pfSense applique la première règle qui correspond, de haut en bas.

Les règles R4 et R5 utilisent l'option **Invert match** sur `LAN subnets` pour viser uniquement le trafic vers l'extérieur. Les pings vers pfSense et le DNS interne (UDP 53 vers 192.168.1.1) restent donc fonctionnels.

## Tests réalisés

| Règle | Test | Résultat attendu et observé |
|---|---|---|
| R1 | `pfctl -sr \| grep 192.168.1.5` sur pfSense | La règle `block drop in log quick on vtnet0 ... to 192.168.1.5` est chargée |
| R2 | `ping 8.8.8.8` et `ping google.com` depuis Kali | 100 % de perte et échec de la résolution de noms |
| R3 | `nslookup cegepsherbrooke.qc.ca` puis navigateur depuis Windows 10 | Nom résolu en 166.117.108.210, page inaccessible (`ERR_CONNECTION_TIMED_OUT`), autres sites accessibles |
| R4 | `ping 8.8.8.8` et `ping 192.168.1.1` depuis Windows 10 | Premier ping en échec, second ping réussi |
| R5 | `nslookup google.com 8.8.8.8` (UDP), `nslookup -vc google.com 8.8.8.8` (TCP), `nslookup google.com` | UDP bloqué, TCP autorisé, DNS via pfSense fonctionnel |

Le compteur d'états de chaque règle et les journaux du pare-feu (Status > System Logs > Firewall) confirment son application.

**Remarque sur R1 :** les machines sont dans un réseau privé derrière le NAT de pfSense, et le WAN refuse déjà par défaut le trafic entrant non sollicité. La règle ajoute un blocage explicite et journalisé, vérifié par sa présence dans le moteur de filtrage.

## Structure du dépôt

```
.
├── README.md
├── rapport/
│   └── Rapport_Livrable3_pfSense.docx
└── captures/
    ├── 01-analyse-base/               Version, mise à jour, interfaces, routes, journaux, règles initiales
    ├── 02-regle1-bloquer-acces-ubuntu/
    ├── 03-regle2-bloquer-internet-kali/
    ├── 04-regle3-bloquer-site-cegep/
    ├── 05-regle4-bloquer-icmp/
    └── 06-regle5-bloquer-udp/
```

## Aperçu des captures

### Analyse de la configuration de base

![Tableau de bord](captures/01-analyse-base/04-dashboard.png)
![Mise à jour](captures/01-analyse-base/05-mise-a-jour.png)
![État des interfaces](captures/01-analyse-base/07-status-interfaces.png)
![Routes IPv4](captures/01-analyse-base/10-routes-ipv4.png)

### Règle 1 : bloquer l'accès externe vers Ubuntu

![R1 appliquée](captures/02-regle1-bloquer-acces-ubuntu/03-appliquee.png)
![R1 chargée dans le filtre](captures/02-regle1-bloquer-acces-ubuntu/04-test-pfctl.png)

### Règle 2 : bloquer Internet pour Kali

![R2 appliquée](captures/03-regle2-bloquer-internet-kali/02-appliquee.png)
![R2 test](captures/03-regle2-bloquer-internet-kali/03-test-ping.png)

### Règle 3 : bloquer cegepsherbrooke.qc.ca

![R3 appliquée](captures/04-regle3-bloquer-site-cegep/06-appliquee.png)
![R3 site bloqué](captures/04-regle3-bloquer-site-cegep/08-site-bloque.png)

### Règle 4 : bloquer l'ICMP

![R4 appliquée](captures/05-regle4-bloquer-icmp/02-appliquee.png)
![R4 test](captures/05-regle4-bloquer-icmp/03-test-ping.png)

### Règle 5 : bloquer l'UDP

![R5 appliquée](captures/06-regle5-bloquer-udp/02-appliquee.png)
![R5 test](captures/06-regle5-bloquer-udp/03-test-udp-tcp-dns.png)

## Sécurité

Le fichier de configuration exporté de pfSense (`config-*.xml`) contient des comptes, des hachages de mots de passe et des clés SSH : il est exclu du dépôt par le `.gitignore` et ne doit jamais être publié.
