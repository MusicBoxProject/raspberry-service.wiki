# Lancer les services au démarrage

Ajouter au fichier `/etc/rc.local` :

```
printf "Starting the RS522 NFC Card Reader daemon."
python3 /home/pi/raspberry-service/serial/raspberry_daemon.py &
python3 /home/pi/raspberry-service/serial/raspberry_web_reader.py &
```