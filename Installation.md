# Comment installer SuiviCovid ?

Téléchargez :
* Docker : [https://www.docker.com/get-started](https://www.docker.com/get-started)
* Docker compose : [https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/)

**Etape 1 :** Clonez (ou téléchargez le zip de ce respository et dézipper-le) : 
```bash
git clone https://github.com/remialban/SuiviCovid.git
```
**Etape 2 :** Rentrez dans le dossier : 
```bash
cd SuiviCovid
```
**Etape 3 :** Générer l'image Docker à partir du ```Dockerfile```: 
```bash
docker build -t "remialban/suivicovid" .
```
_Le point à la fin de la commande est important._

**Etape 4 :** Modifiez le fichier ```docker-compose.yml``` situé à la racine du dossier. Remplacez ```/tmp/data``` par le chemin du dossier vide sur votre ordinateur qui va contenir les données de TypeSense. Si vous êtes sous linux et que vous laissez cette valeur là alors les données ne persisteront pas lors du redémarrage de votre ordinateur.
```yml
version: '3'
services:
   # ...
   typesense:
      # ...
      volumes:
         - /tmp/data:/data
```
**Etape 5 :** Exécutez l'application avec Docker Compose : 
```bash
docker-compose up -d
```
### C'est fini !
Vous n'avez plus qu'à vous rendre sur cette url : <http://localhost:8000>

_Attention ! Ne supprimez pas le dossier que vous avez cloné au quel cas le conteneur risque de ne pas continuer à fonctionner et risque de ne pas se relancer au redémarrage de votre ordinateur. Dans le cas où cela arrive, veuillez redémarrer votre ordinateur et refaire les étapes d'installation._