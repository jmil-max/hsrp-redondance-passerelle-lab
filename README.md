# Redondance de passerelle avec HSRP

Lab Cisco Packet Tracer réalisé par Hiba Jmil, étudiante en première année de Technicien Spécialisé en Infrastructure Digitale à la Cité des Métiers et des Compétences de Béni Mellal.

## Objectif

Comprendre et pratiquer la redondance de passerelle avec le protocole HSRP (Hot Standby Router Protocol) : deux routeurs partagent une adresse IP virtuelle qui sert de passerelle par défaut. L'un est actif, l'autre est en standby et prend automatiquement le relais si le routeur actif tombe en panne.

## Contenu

- `hiba_redondonce.pkt` : fichier du laboratoire Cisco Packet Tracer

## Ce que j'ai appris

- Le rôle de l'adresse IP virtuelle partagée par les deux routeurs
- Les rôles actif et standby dans HSRP
- La bascule automatique en cas de panne du routeur principal
- L'importance de la redondance pour éviter un point de défaillance unique dans un réseau

## Outils

- Cisco Packet Tracer
