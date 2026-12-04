# ACL et DMZ sous Packet Tracer

Sécurisation du réseau d'une entreprise sous Cisco Packet Tracer : routage, translation d'adresses (NAT), listes de contrôle d'accès (ACL) et zone démilitarisée (DMZ).

## Contexte
TP Architecture des réseaux sécurisés, Licence 3 SRT (ESP/UCAD), 2023-2024. Encadrant : Dr Diop.

## Ce qui a été fait
1. **Réseau** : postes, serveurs, nuage Internet et configuration de base des routeurs.
2. **Routage et DNS** : RIP sur tous les routeurs, tests de connectivité, observation en mode simulation.
3. **NAT** :
   - interfaces interne et externe ;
   - NAT statique pour publier le serveur web ;
   - NAT dynamique pour les postes, avec l'ACL standard 1.
4. **Protection du réseau interne** : ACL étendues sur l'interface du routeur, puis vérification des flux DNS et HTTP en mode simulation.
5. **Protection de la DMZ** : ACL 111 appliquée à la DMZ, tests de connectivité. On a aussi vérifié que tout protocole non autorisé est bien bloqué par le `deny ip any any` implicite.
6. **Évolution** : règles à ajouter pour que le serveur web héberge aussi un serveur FTP (ports TCP 20 et 21).

## Ce que j'en retiens
- Une ACL se lit de haut en bas et se termine par un refus implicite : tout ce qui n'est pas explicitement autorisé est bloqué, y compris le DNS.
- Une DMZ n'est utile que si les flux entre Internet, la DMZ et le réseau interne sont décrits un par un.

## Contenu
- `docs/` : rapport de TP (32 pages).

## Licence
Contenu rédactionnel — tous droits réservés.
