# DEBIAN

```bash
sudo reboot # redémarrage (intégral) serveur
sudo reboot -f # forcer un redémarrage si ne redmarre pas avec reboot
``` 

## fichiers

```bash
/etc # fichiers de configuration
/opt # outils commerciaux
/tmp # fichiers temporaires
/usr/share # fichiers de données
``` 

## gestion fichiers et dossiers 
https://technique.arscenic.org/commandes-linux-de-base/la-gestion-des-fichiers-et-dossiers/article/se-deplacer-dans-l-arborescence-du

```bash
cd # change directory
cd / # C:\
cd ~ # dossier home
cd /home/user/ # équivaut à cd ~

mkdir # make directory
mkdir /truc/machin/toto # si on connait l'arbo
mkdir -p /truc/machin/toto # -p force la création de l'arbo
touch fichier.txt # créer le fichier dans le répertoire courant/met à jour le timestamp d'un fichier existant

rm # remove directory
rm -Rv # supprime de manière récursive un répertoire

cp # copy
cp fichier.txt /var/www/ # copier un fichier dans..
cp -Rv /home/toto /var/www/ # copier le dossier toto dans www
cp -aRv /home/toto /var/www # idem en conservant autorisations et liens symboliques

chown # change owner / only in root mode
chown -R # idem pour la récursivité

chmod u+w index.html # changer les droits d'utilisation

	# options possibles
	u+r # ajouter lecture à l’user ; 4 = read
	u+w # ajouter ecriture à l’user ; 2 = write
	u+x # ajouter l’exécution à l’user ; 1 = execute
	u # user
	g # groupe
	o # other
	a # all
	e # edit
	l # list
``` 
