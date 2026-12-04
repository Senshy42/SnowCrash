On arrive dans le level03 avec facilité et confiance. Comme à son habitude Sheïnez regarde à l'aide d'un "diff" si les fichiers de config ont été modifiés. Toujours rien à signaler. On se dirige naturellement vers le dossier level03 localisé
dans le répertoire "/opt/snowcrash/" et à notre grande surprise, aucun fichier exécutable n'était présent, seulement un fichier nommé "CMakeLists.txt". On effectue la commande "less", on aperçoit une multitude d'instruction dans un langage s'apparentant à du C, rangée dans 3 blocs distincts.

CMake est un outil qui permet d'automatiser la création de Makefile pour Linux, ou d'autres fichiers en fonction de l'environnement dans lequel on travaille. Un de ses atouts majeurs est sa portabilité, si je veux partager mon code qui a été implémenté dans un environnement sous Windows avec une personne qui est sous Linux, CMake identifiera l'environnement dans lequel il se trouve et se chargera de générer un Makefile qui à son tour générera un exécutable.

Comment ça marche ? 
