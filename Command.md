# Snow Crash — Boîte à outils & Glossaire

Ce document regroupe les commandes Linux utiles et les notions fondamentales de cybersécurité à maîtriser pour le projet. Les démarches propres à chaque niveau sont détaillées dans des fichiers séparés.

---

## 1. Commandes Linux

### Connexion et changement d'utilisateur

| Commande | Options utiles | Explication |
| :--- | :--- | :--- |
| `ssh` | `ssh user@<ip> -p <port>` | Ouvre un terminal sécurisé à distance sur une autre machine (ici, ta VM). L'option `-p` permet d'indiquer un port différent du port par défaut (`22`). |
| `su` | `su <user>` | *Switch User* : change d'utilisateur directement dans ton terminal actuel en demandant le mot de passe du compte cible. |

### Navigation et inspection de fichiers

| Commande | Options utiles | Explication |
| :--- | :--- | :--- |
| `cd` | `cd <chemin>` | *Change Directory* : permet de se déplacer dans un autre dossier. |
| `ls` | `-l`, `-a`, `-d` | Liste le contenu d'un dossier. `-l` affiche les détails (permissions, propriétaire, groupe, taille) ; `-a` affiche aussi les fichiers cachés (ceux qui commencent par un point `.`) ; `-d` affiche les infos du dossier lui-même au lieu de son contenu. |

### Recherche et inspection du système

| Commande | Options utiles | Explication |
| :--- | :--- | :--- |
| `find` | `find / -perm -4000` | Parcourt tout le système de fichiers à partir de la racine (`/`) pour trouver les fichiers possédant le bit **SUID** (`4000`). Ajouter `-ls` à la fin affiche directement leurs permissions et leur propriétaire. |
| `find` | `find / -user <nom>` | Recherche tous les fichiers et dossiers qui appartiennent à un utilisateur précis. |
| `systemctl` | `cat <service>` / `status <service>` | Permet d'interagir avec **systemd** (le gestionnaire de services de Linux). `cat` affiche le fichier de configuration complet du service ; `status` montre s'il est actif, son identifiant de processus (**PID**) et ses derniers journaux (logs). |
| `ss` | `ss -tulpn` | Liste les connexions et ports réseau actifs sur la machine. `-t` : ports TCP ; `-u` : ports UDP ; `-l` : uniquement les ports en écoute (qui attendent une connexion) ; `-p` : nom du programme associé ; `-n` : affiche les numéros de ports bruts au lieu de leur nom. |

### Analyse de programmes (binaires)

| Commande | Options utiles | Explication |
| :--- | :--- | :--- |
| `strace` | `strace ./programme` | **Analyse dynamique** : lance un programme et affiche en direct tous ses **appels système** (ouverture de fichiers, lecture, écriture à l'écran, lancement d'autres commandes…). *(Attention : par sécurité, Linux désactive le bit SUID quand un programme tourne sous `strace`).* |
| `strings` | `strings ./programme` | **Analyse statique** : scanne un fichier binaire et affiche toutes les suites de caractères lisibles (texte) qu'il contient. Très utile pour repérer des messages cachés, des chemins de fichiers ou des mots de passe laissés en dur dans le code. |
| `grep` | `grep -E "mot1\|mot2"` | Filtre un texte pour ne garder que les lignes contenant un motif précis. L'option `-E` active les expressions régulières étendues, ce qui permet par exemple d'utiliser `\|` pour signifier « OU ». |
| `objdump` | `objdump -s -j <section> ./programme` | **Analyse statique** : démonte et inspecte l'intérieur d'un fichier **ELF**. `-s` affiche le contenu brut en hexadécimal et en texte ASCII ; `-j` permet de cibler une seule section précise du fichier (ex. `.flag_data`). |

### Syntaxe Shell utile

* **Le pipe (`|`)** : relie deux commandes entre elles. Ce qu'affiche la commande de gauche est directement envoyé en entrée à celle de droite (ex. `strings ./binaire | grep "flag"`).
* **`2>/dev/null`** : masque les messages d'erreur dans le terminal. Sous Linux, la sortie normale porte le numéro `1` (*stdout*) et la sortie d'erreur le numéro `2` (*stderr*). Rediriger `2` vers `/dev/null` (une sorte de poubelle virtuelle) évite d'être noyé sous les lignes `Permission denied` pendant un `find /`.

---

## 2. Glossaire des notions clés (Linux & Cybersécurité)

### Binaire et format ELF (*Executable and Linkable Format*)
Quand tu écris du code (en C par exemple) et que tu le compiles, le compilateur le transforme en langage machine compréhensible par le processeur : c'est un **binaire** (un fichier exécutable).
* **ELF** est le format standard des fichiers exécutables sous Linux (c'est l'équivalent du `.exe` sous Windows).
* Un fichier ELF n'est pas un bloc de code en vrac : il est découpé en **sections** organisées, un peu comme les chapitres d'un livre :
  * `.text` : contient les instructions machine (le code du programme).
  * `.data` / `.rodata` : contient les variables et les chaînes de texte constantes (les phrases affichées par le programme).
  * **Sections personnalisées** : un développeur peut créer sa propre section (comme `.flag_data`) pour y ranger des données spécifiques. Même si le programme ne les affiche jamais à l'écran, elles restent présentes dans le fichier et lisibles avec `objdump` ou `strings`.

### Analyse statique vs Analyse dynamique
Ce sont les deux grandes méthodes pour comprendre ce que fait un programme sans avoir son code source :
* **Analyse statique** : on examine le fichier *à l'arrêt*, sans l'exécuter. On lit son contenu, ses chaînes de caractères (`strings`), ses sections (`objdump`) ou son code assembleur. C'est comme lire une recette de cuisine pour deviner le plat.
* **Analyse dynamique** : on *lance* le programme et on observe son comportement en direct, par exemple en surveillant ses interactions avec le système grâce à `strace`. C'est comme regarder le cuisinier travailler pour voir quels placards il ouvre.

### Appels système (*syscalls*)
Un programme normal n'a pas le droit de toucher directement au matériel (disque dur, écran, réseau). Pour lire un fichier ou afficher du texte, il doit demander au noyau Linux (*kernel*) de le faire à sa place via des fonctions spéciales appelées **appels système** :
* `open` / `openat` : ouvrir un fichier.
* `read` / `write` : lire ou écrire des données (dans un fichier ou dans le terminal).
* `execve` : lancer un autre programme.
C'est exactement cette liste de demandes qu'affiche `strace`.

### Permissions Linux (`rwx` et chiffres octaux)
Sur Linux, chaque fichier possède des droits définis pour trois catégories : le **propriétaire** (*user*), le **groupe** (*group*) et **tous les autres** (*others*).
* `r` (*read* = 4) : droit de lire.
* `w` (*write* = 2) : droit de modifier / écrire.
* `x` (*execute* = 1) : droit d'exécuter (pour un programme) ou d'entrer dedans (pour un dossier).

On additionne ces valeurs pour obtenir un code à 3 chiffres :
* **`644` (`-rw-r--r--`)** : le propriétaire peut lire et modifier (`4+2=6`), le groupe et tous les autres peuvent lire (`4`).
* **`600` (`-rw-------`)** : seul le propriétaire peut lire et modifier ; personne d'autre n'y a accès. C'est le réglage recommandé pour un fichier contenant des mots de passe.

### Bit SUID (*Set User ID*)
En fonctionnement normal, quand tu lances un programme, celui-ci tourne avec **tes** permissions. Si tu n'as pas le droit de lire un fichier protégé, le programme ne pourra pas le lire non plus.
* Le **bit SUID** (représenté par `4000` en octal et par un **`s`** à la place du `x` du propriétaire dans `ls -l`, ex. `-rwsr-x---`) est une permission spéciale sur un exécutable.
* Quand un binaire a le bit SUID, il s'exécute temporairement avec les droits de **son propriétaire** (par exemple `root` ou `flag00`), et non les tiens.
* **Exemple légitime** : la commande `passwd` appartient à `root` et a le bit SUID. Cela permet à un utilisateur normal de modifier son propre mot de passe dans `/etc/shadow`, un fichier normalement réservé à `root`.
* **Enjeu en cybersécurité** : si un programme SUID est mal codé (faille dans son code ou mauvaise configuration), un attaquant peut le détourner pour exécuter ses propres actions avec les droits du propriétaire du fichier.

### Service `systemd` et fichiers `.service`
Un **service** (ou *daemon*) est un programme qui tourne automatiquement en arrière-plan sur un serveur (par exemple un serveur web, SSH, ou une tâche système) sans qu'un utilisateur ait besoin de le lancer à la main.
* **`systemd`** est le chef d'orchestre qui démarre, surveille et redémarre ces services sous Linux.
* Chaque service est décrit par un fichier de configuration texte appelé **fichier d'unité** (`.service`), qui indique quel programme lancer (`ExecStart=`), sous quel utilisateur (`User=`), et parfois avec quelles variables d'environnement (`Environment=`).
* **Piège classique** : par défaut, ces fichiers `.service` ont des permissions **`644`** (lisibles par tout le monde via `systemctl cat`). Y écrire un mot de passe en clair revient donc à l'exposer à n'importe quel utilisateur de la machine. Pour éviter ça, on stocke les secrets dans un fichier séparé protégé en `chmod 600` (chargé via `EnvironmentFile=`) ou via la directive sécurisée `LoadCredential=`.

### Principe du moindre privilège & Élévation de privilèges
* **Principe du moindre privilège** : règle d'or en sécurité informatique qui consiste à ne donner à un utilisateur, un fichier ou un programme *que* le strict minimum de droits dont il a besoin pour fonctionner, et rien de plus.
* **Élévation de privilèges (*Privilege Escalation*)** : technique consistant à exploiter une faille, un oubli ou une mauvaise configuration pour obtenir des droits supérieurs à ceux qu'on possède au départ (par exemple passer d'un compte simple utilisateur à un compte `flagNN` ou `root`).

### Ports réseau (`TCP` / `UDP`) et `localhost`
Une machine peut faire tourner plusieurs services réseau en même temps. Un **port** (un numéro entre `1` et `65535`) agit comme un numéro de porte permettant d'orienter le trafic vers le bon programme (ex. `22` pour SSH, `80` pour HTTP).
* **TCP** et **UDP** sont les deux protocoles principaux utilisés pour transporter les données (TCP vérifie que tout arrive dans l'ordre, UDP envoie plus vite sans vérification).
* **`127.0.0.1` (*localhost*)** est une adresse spéciale qui désigne la machine elle-même : un service qui écoute uniquement sur `127.0.0.1` n'est pas accessible depuis Internet, mais reste joignable par toute personne connectée sur la machine.
