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

## service apache

```bash
sudo systemctl start apache2` # démarrer le service
sudo /etc/init.d/apache2 start

sudo systemctl stop apache2` # arrêter
sudo systemctl restart apache2` # redémarrer
```

---------------- 
## service php
```bash
php -m #lister les modules php
dpkg --get-selections php* #lister les paquets php
dpkg --get-selections php* | grep -i curl #idem en filtrant uniquement sur les paquets curl
``` 

## commande
https://doc.ubuntu-fr.org/tutoriel/console_ligne_de_commande

```bash
cd .. # remonter d'un niveau - ! attention à l'espace 
cd ~ # remonter à la racine
cd # remonter au répertoire par défaut du root
clear # nettoie écran
dpkg # gestionnaire de paquets pour debian https://www.debian.org/doc/manuals/debian-faq/pkgtools.fr.html#dpkg
find #retrouver des fichiers
grep #recherche avec expression régulière
history # historique des commandes passées
ls
mv # déplacer ou renommer
nano #éditer
open # ouvre avec app par défaut
pwd # chemin du fichier
scp
systemctl # commande des services
tar # archiver ou désarchiver des répertoires et fichiers
vim
wget # télécharger un fichier
su - # switch user - e.g. su – www-cms4
``` 

## options

```bash
-a # all
-h # human readable
-s # single result
-f # follow
-p # parameter/password
-R # recursive
-v # verbose
-i # install - eg. dpkg -i [package_name]
-w #format standard
``` 

### history > see time stamps 
# e.g. 986  11/03/10 04:31:36 memcached-tool  10.10.28.22:11211 stats

```bash
HISTTIMEFORMAT="%d/%m/%y %T " #OR: $ echo 'export HISTTIMEFORMAT="%d/%m/%y %T "' >> ~/.bash_profile
. ~/.bash_profile # OR: $ source ~/.bash_profile
history
``` 

## services

```bash
sudo service --status-all #lister les services
# ---------------- 
sudo systemctl start name.service # démarrage d'un service
sudo systemctl stop name.service # arrêt d'un service
sudo systemctl restart name.service # redémarrage d'un service
sudo systemctl reload name.service # redémarrage du fichier de configuration seulement
sudo systemctl status name.service # état du service
``` 

## ls - list
```bash
df -h # lister l'espace disque libre / identique à df -PBh
df -PBh /home/passimmopro | tail -1 | awk '{print $4}' # Espace disponible sur la partition du répertoire spécifié
ls -lsha # liste ordonnée avec date
ls # /list - liste les fichiers et sous répertoires 
lsblk # lister les disques et les partitions du système

du -sh /chemin/du/repertoire # taille d’un répertoire et de ses sous-répertoire
# eg. taille d'une boite sur postfix
cd /var/spool/mail/lesclesdumidi.com/
du -hs * | sort -h
``` 

------------------------------------ 
## recherche > find et grep
```bash
find #permet de retrouver des fichiers à partir de certains critères
grep #explorer un ou une série de fichiers d'un même répertoire (et ses sous-répertoires) à la recherche de chaîne satisfaisant une expression régulière
```

### grep - recherche d'une chaine de caractère dans un fichier

	https://geekflare.com/grep-command-examples/
```bash
	grep -nirw <string>
	grep --include "*.php" -noir "vitrine" > liste.txt # n'inclure que les fichiers php , afficher les fichiers+n° de ligne où il existe "vitrine" > nom de fichier texte en sortie
``` 

### lister les versions de php sur différents environnements (⚠ nécessite fpm*)

[\*tuto install fpm](https://grafikart.fr/tutoriels/php-fpm-689) 
```SHELL
grep "fpm7." /etc/apache2/sites-available/* | grep -v ".ssl" | sed -e "s/Include samples\///" | cut -d "/" -f 5
```

### find > eg.avoir les derniers fichiers modifiés (ou sur une période donnée)

```bash
find . -type f -newermt "2021-05-09" ! -newermt "2021-12-31" -not -path "*/vendor/*"  -path "*.php*" -exec stat  -c "%n %y" {} \;
find . -type f -newermt "2021-10-01" ! -newermt "2021-12-31" -not -path "*/corbeille/*"  -not -path "*/routes.php*" -not -path "*/temp/*"  -not -path "*passimmopro.com/*"   -not -path "*/debugbar/*"   -path "*.php*"  -exec stat  -c "%n %y" {} \;
#explication
	find . -type f  # je cherche les fichiers
	-newermt "2021-05-09" ! -newermt "2021-12-31" # entre deux dates
	-not -path "*/vendor/*" # pas dans ce dossier du type (vendor etc)
	-not -path "*/cache/*" # pas dans ce dossier du type (cache etc)
	-path "*.php*" # que les fichier php dans mon exemple
	-exec stat  -c "%n %y" {} \; # affiche moi la date dans le resultat
```
