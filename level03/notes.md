On arrive dans le level03 avec facilité et confiance. Comme à son habitude Sheïnez regarde à l'aide d'un "diff" si les fichiers de config ont été modifiés. Toujours rien à signaler. On se dirige naturellement vers le dossier level03 localisé
dans le répertoire "/opt/snowcrash/" et à notre grande surprise, aucun fichier exécutable n'était présent, seulement un fichier nommé "CMakeLists.txt". On effectue la commande "less", on aperçoit une multitude d'instruction dans un langage s'apparentant à du C, rangée dans 3 blocs distincts.

CMake est un outil qui permet d'automatiser la création de Makefile pour Linux, ou d'autres fichiers en fonction de l'environnement dans lequel on travaille. Un de ses atouts majeurs est sa portabilité, si je veux partager mon code qui a été implémenté dans un environnement sous Windows avec une personne qui est sous Linux, CMake identifiera l'environnement dans lequel il se trouve et se chargera de générer un Makefile qui à son tour générera un exécutable.

Comment ça marche ? 
Pour que CMake puisse fonctionner, il a besoin d'un fichier CMakeLists.txt contenant les instructions. Le fichier doit être créer à la racine du projet et par convention on crée un dossier "build/" dans lequel on va exécuter la commande "cmake .." ( les 2 points indique à la commande que le fichier CMakeList se trouve au dessus de lui). Une fois exécuté, CMake génère un Makefile (ou un autre fichier en fonction de l'environnement) avec d'autres fichiers de configuration dans le dossier build/.

Comment un fichier CMakeLists.txt de base, le strict minimum, se présente ?
La première ligne du fichier "cmake_minimum_required(VERSION )" précise le version de CMake réquis. Elle est OBLIGATOIRE.
Ensuite il y a "project ()" qui permet d'attribuer un nom au projet.
Et pour finir "add_executable (Nom de l'exe, fichier source 1, fichier source 2, etc..)" qui permet d'indiquer au Makefile, qui sera généré à la suite de la commande CMake, quel exécutable créer et à partir de quels fichiers sources. 
