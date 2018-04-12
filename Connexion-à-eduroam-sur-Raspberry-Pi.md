# Connexion à eduroam sur Raspberry Pi

éditer le fichier `/etc/wpa_supplicant/wpa_supplicant.conf` pour y ajouter :

```
network={
	ssid="eduroam" 
	scan_ssid=1
	key_mgmt=WPA-EAP
	eap=PEAP
	identity="XXXXXXXXXX"
	password="XXXXXXXXXX"
	phase1="peaplabel=0"
	phase2="auth=MSCHAPV2"
}
```
Puis relancer le service :

``` bash
$ sudo wpa_cli reconfigure
```
