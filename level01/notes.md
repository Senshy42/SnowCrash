Deuxième niveau, avec un peu de skills en plus.

Je vérifie les fichiers de configuration rapidement, rien à signaler. 
Je vérifie quels dossiers ou fichiers appartiennent à mon utilisateur et je constate que beaucoup de processus sont liés à lui. Je tombe sur une liste de /proc/UID/...
Avec ps -fp UID je confirme que l'UID correspond. 

Jusqu'ici ça ne me donne pas d'informations particulières si ce n'est que mon user possède des processus.

Je retourne dans le dossier snowcrash dans lequel j'avais trouvé l'exécutable du niveau précédent, il y'a un dossier pour chaque niveau. 
J'entre dans le dossier de mon niveau, un seul dossier, mais le fichier renvoie une erreur : "Floating point exception (core dumped)".

C'est un signal POSIX/Unix SIGFPE envoyé lorsqu'un programme tente d'effectuer une opération arityhmétique invalide ou incorrecte. Je fais echo $? histoire de confirmer le code d'erreur, 
et c'est bien celui qui correspond à SIGFPE (136).

Je fais un strings sur le binaire, avec plusieurs commandes et mots-clés, je vois que le binaire semble comporter des médias car je vois des "vidéos/ audios/ motions/" et notions de frames. 
Un path attire mon attention : var/spool/<nom_de_mon_executable> mais le fichier n'existe pas dans spool. 

Je cherche avec la commande string le nom de mon exécutable dans le binaire, je trouve un name-01, je fais une recherche de fichier mais il n'existe pas.

Rydom a trouvé le mot de passe ! 

Dans les fichiers possédés par notre utilisateur, un fichier a attiré son attention car son nom était "memory-pressure" et notre binaire a justement un problème de mémoire.
Un systemctl cat nous a montré le contenu du fichier, qui contenait le mot de passe. 

**************************************************************************************

Un fichier .service est une unité qui regroupe la configuration, les droits, l'environnement ou les commandes d'un service. Il est utilisé par systemd, qui est le gestionnaire de services Linux. 

https://www.stephane-robert.info/docs/admin-serveurs/linux/exploiter/systemd/
https://man.archlinux.org/man/systemd.1.fr

