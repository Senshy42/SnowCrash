find / -name *fichier*
diff -u *path/fichier1* *fichier2* 

Rien à signaler ici. 

L'exécutable ne me donne rien lorsque je l'exécute, donc je fais un echo $? pour vérifier et j'ai bien une erreur car le code de retour est 1. 

On exécute avec strace, on trouve une erreur "permission denied" sur un fichier, on va le chercher, un cat, le mot de passe y est. 

Niveau suivant.
