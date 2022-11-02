# Mise à niveau du serveur
```bash
sudo apt-get update && sudo apt-get dist-upgrade
```

# Commandes YUNOHOST
Aide yunohost : <https://yunohost.org/fr/overview>

Problème sur yunohost
```bash
yunohost diagnosis show --issues --human-readable
```

Pour voir l'état des services Yunohost
```bash
sudo yunohost service status
```

Démarrez ou arrêtez un service enregistré auprès de yunohost
```bash
sudo yunohost service start servicename
sudo yunohost service stop servicename
```

En mode Debian
```
sudo service servicename start/stop/restart
```

# Accès aux logs

```
cd /var/log/yunohost/
```

# Conf

## Configuration de yunohost
```
cd /etc/yunohost/
```

## Configurations des applications yunohost
```
cd /etc/yunohost/apps/<appname>/
```

Pour chaque application, il y a les fichiers suivant :
* manifest.json : manifeste de l'application
* scripts/ : répertoire avec le script d'installation, de mise à niveau et de suppression avec lequel l'application a été installée
* settings.yml : configuration de l'application, également accessible via sudo yunohost app setting appname settingname

# Architecture yunohost
![image](uploads/b7b297f458041c5e1d2be83f9330d43f/image.png)

De façon `très` simplifiée :  le navigateur -> nginx <- (serveur web) <- runtime (php, python, node.js,…) <- app

L'application est interprétée par le runtime, le runtime fournit ou non un serveur Web, sinon un serveur Web peut être ajouté, le serveur Web ou le runtime communiquent avec nginx, nginx sert la page Web à votre navigateur.

Le but de cette configuration est d'avoir plusieurs applications sur un serveur mais avec seulement le port https (443) ouvert au monde. 