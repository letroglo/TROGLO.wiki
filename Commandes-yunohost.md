# Mise à niveau du serveur
```bash
sudo apt -y update && sudo apt -y full-upgrade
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
![image](https://user-images.githubusercontent.com/57456550/199595573-18644f09-4c4e-4b5a-bdea-86b48218433c.png)

De façon `très` simplifiée :  le navigateur -> nginx <- (serveur web) <- runtime (php, python, node.js,…) <- app

L'application est interprétée par le runtime, le runtime fournit ou non un serveur Web, sinon un serveur Web peut être ajouté, le serveur Web ou le runtime communiquent avec nginx, nginx sert la page Web à votre navigateur.

Le but de cette configuration est d'avoir plusieurs applications sur un serveur mais avec seulement le port https (443) ouvert au monde. 