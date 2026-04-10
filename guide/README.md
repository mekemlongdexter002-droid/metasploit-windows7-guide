# Prise de contrôle à distance d'une VM Windows 7 avec Metasploit

##  Description
Ce guide pas à pas explique comment prendre le contrôle à distance d'une VM Windows 7 en utilisant l'exploit EternalBlue (MS17-010) avec Metasploit.

##  Objectifs pédagogiques
- Comprendre les bases de la sécurité offensive
- Apprendre à utiliser Metasploit Framework
- Maîtriser la post-exploitation avec Meterpreter

##  Avertissement
Ce guide est **uniquement** destiné à un usage éducatif dans un environnement contrôlé (VMs). L'utilisation de ces techniques sur des systèmes sans autorisation est **illégale**.

## Environnement de test

Attaquant Kali Linux 
Cible Windows 7 Professional SP1 (32-bit) 
Réseau VirtualBox Host-Only (192.168.56.0/24) 

## Résultat final
![Meterpreter VNC](images/vnc-desktop.png)

##  Contenu
- [Guide complet](guide-complet.md)
- [Cheatsheet des commandes](cheatsheet.md)

##  Fonctionnalités couvertes
- [x] Reconnaissance avec Nmap
- [x] Scan de vulnérabilité MS17-010
- [x] Exploitation avec EternalBlue
- [x] Session Meterpreter
- [x] Accès graphique avec VNC/RDP
- [x] Commandes de post-exploitation

## Auteur
Mekemlong dexter - Apprenant en cybersécurité

## Licence
MIT