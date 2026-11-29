# Snow Crash (v4.0) — Boîte à outils & Commandes

Documentation générale des commandes Linux utilisées au fil des niveaux de **Snow Crash** (école 42).  
Les démarches détaillées niveau par niveau sont rangées dans leurs dossiers respectifs (`level00/`, `level01/`, etc.).

---

## Index des niveaux

| Niveau | Cible / Vecteur | Faille principale | Fiche |
| :--- | :--- | :--- | :--- |
| **Level 00** | `/opt/snowcrash/level00/hiro` | Secret compilé en dur dans une section ELF (`.flag_data`) | [level00](./level00/resources/README.md) |
| **Level 01** | `gargoyle.service` (`systemd`) | Mot de passe en clair dans un fichier `.service` lisible par tous (`644`) | [level01](./level01/resources/README.md) |
| **Level 02** | *(En cours)* | *(À compléter)* | [level02](./level02/resources/README.md) |

---

## 1. Connexion et gestion de session

| Commande | Options clés | Explication | Niveau |
| :--- | :--- | :--- | :--- |
| `ssh` | `-p 4242` | Se connecte à distance à la VM via SSH (`ssh level00@<ip> -p 4242`). `-p` précise le port. | `level00` |
| `su` | `su <user>` | Change d'utilisateur dans la session courante (*Switch User*). Utilisé pour passer au niveau suivant (`su level01`, `su level02`) avec le flag comme mot de passe. | `level00`, `level01` |

---

## 2. Navigation et inspection de fichiers

| Commande | Options clés | Explication | Niveau |
| :--- | :--- | :--- | :--- |
| `cd` | `cd <chemin>` | Change de répertoire courant (ex. `cd /opt/snowcrash/level00`). | `level00` |
| `ls` | `-la`, `-ld` | Liste le contenu d'un dossier. `-l` affiche les permissions, propriétaires et tailles ; `-a` inclut les fichiers cachés (`.flag`) ; `-d` inspecte le dossier lui-même sans lister son contenu. | `level00`, `level01` |

---

## 3. Reconnaissance système et services

| Commande | Options clés | Explication | Niveau |
| :--- | :--- | :--- | :--- |
| `find` | `-perm -4000` | Parcourt l'arborescence pour trouver tous les fichiers possédant le bit **SUID** (`4000`), c'est-à-dire exécutés avec les droits de leur propriétaire. Ajouter `-ls` pour voir les permissions et propriétaires. | `level01` |
| `find` | `-user <nom>` | Recherche tous les fichiers et répertoires appartenant à un utilisateur donné (ex. `find / -user flag01 2>/dev/null`). | `level01` |
| `systemctl` | `cat`, `status` | Interagit avec le gestionnaire de services `systemd`. `cat <service>` affiche le contenu complet du fichier de configuration `.service` ; `status` montre son état, son PID et ses logs récents. | `level01` |
| `ss` | `-tulpn` | Liste les ports réseau ouverts et en écoute sur la machine (`-t` TCP, `-u` UDP, `-l` en écoute, `-p` processus associé, `-n` ports numériques). | `level01` |

---

## 4. Analyse de binaires (dynamique et statique)

| Commande | Options clés | Explication | Niveau |
| :--- | :--- | :--- | :--- |
| `strace` | `strace ./binaire` | **Analyse dynamique :** trace en temps réel tous les appels système (`open`, `read`, `write`, `execve`…) effectués par un programme. Utile pour voir quels fichiers il tente de lire ou repérer un leurre. *(Note : le bit SUID est ignoré pendant le traçage).* | `level00` |
| `strings` | `strings ./binaire` | **Analyse statique :** extrait toutes les chaînes de caractères ASCII lisibles contenues dans un fichier binaire (messages en dur, chemins, noms de sections ELF, secrets oubliés). | `level00` |
| `grep` | `-E "<motif>"` | Filtre une sortie ligne par ligne selon un motif. `-E` active les expressions régulières étendues (ex. `grep -E "flag\|sh\|cat"` pour chercher plusieurs mots-clés en même temps). | `level00` |
| `objdump` | `-s -j <section>` | **Analyse statique :** inspecte la structure d'un binaire ELF. `-s` affiche le contenu brut en hexadécimal et ASCII ; `-j` cible une section précise (ex. `objdump -s -j .flag_data ./hiro`). | `level00` |

---

## 5. Syntaxe Shell et concepts récurrents

* **Pipe (`|`)** : redirige la sortie standard d'une commande vers l'entrée de la suivante (ex. `strings ./hiro | grep -E "..."`).
* **Redirection d'erreurs (`2>/dev/null`)** : masque les messages d'erreur (*stderr*, descripteur `2`), notamment les `Permission denied` lors d'un `find /`.
* **Bit SUID (`s` dans `-rwsr-x---`)** : permission spéciale sur un exécutable permettant de le lancer temporairement avec les privilèges de son propriétaire plutôt que ceux de l'utilisateur courant.
* **Permissions `systemd` (`644`)** : par défaut, les fichiers `.service` sont lisibles par tous les utilisateurs locaux ; les secrets doivent être isolés via `EnvironmentFile=` (en `chmod 600`) ou `LoadCredential=`.
