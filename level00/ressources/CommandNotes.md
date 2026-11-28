# Snow Crash — Level 00

## 1. Connexion et reconnaissance

Connexion SSH à la VM (port `4242`, identifiants `level00` / `level00`) :

```bash
ssh level00@<vm-ip> -p 4242
```

Déplacement dans le dossier du challenge et vérification des permissions du binaire `hiro` :

```bash
cd /opt/snowcrash/level00
ls -la ./hiro
```

- Le binaire possède le bit **SUID (`s`)** et appartient à `flag00` (`-rwsr-x---`).

---

## 2. Analyse dynamique

Lancement du binaire puis traçage des appels système :

```bash
./hiro
strace ./hiro
```

Vérification de la piste du fichier de configuration vu dans `strace` (`/etc/snowcrash/hiro.conf`) :

```bash
ls -ld /etc/snowcrash
```

- `/etc/snowcrash` n'existe pas (`ENOENT`) et `/var/log/snowcrash/hiro.log` renvoie `EACCES` sous `strace` (le SUID est désactivé pendant le traçage).
- `hiro` affiche un faux prompt (`flag00@snowcrash:~$ `) via `write` et lit l'entrée via `read` sans lancer de vrai shell : c'est un leurre.

---

## 3. Analyse statique et extraction du flag

Recherche des chaînes de caractères utiles dans le binaire :

```bash
strings ./hiro | grep -E "bin|sh|cat|flag|help|exit|ls|id|getflag"
```

- Confirme que les réponses du faux shell sont codées en dur et révèle la présence d'une section ELF personnalisée : **`.flag_data`**.

Extraction du contenu de la section `.flag_data` :

```bash
objdump -s -j .flag_data ./hiro
```

Sortie obtenue :

```text
4640 66326176 35696c30 32707561 6e6f376e  f2av5il02puano7n
4650 61616636 61646166 336100             aaf6adaf3a.
```

- `objdump -s` affiche 16 octets par ligne ; les deux lignes forment une seule chaîne de 26 caractères (le `.` final correspond à l'octet nul `\0`).
- **Flag :** `f2av5il02puano7naaf6adaf3a`

---

## 4. Passage au Level 01

Connexion au compte `level01` avec le flag comme mot de passe :

```bash
su level01
# ou en SSH :
ssh level01@<vm-ip> -p 4242
```

---

## 5. Rendu Git

- `level00/flag` : `f2av5il02puano7naaf6adaf3a`
- `level00/resources/` : notes / scripts (sans inclure le binaire `hiro`)
