## créer un accès FTP

```bash
chown passimmopro:users /home/<chemin/vers/repertoire>
pure-pw useradd <username> -d /home//home/<chemin/vers/repertoire> -u <username> && pure-pw mkdb #pure-pw créer un utilisateur <username> && inscrit dans la base de données “pureftpd.pdb” qui est créée en même temps dans “/etc/pure-ftpd”
pure-pw show <username> #voir le profil dun utilisateur
pure-pw userdel <username> #supprimer un utilisateur
pure-pw passwd <username> #réinitialiser le mot de passe

```
### resources

- <https://linuxpedia.fr/doku.php/yast/serveur_pure_ftpd>
- <https://linux.die.net/man/8/pure-pw>
- <https://linux.die.net/man/1/chown>
