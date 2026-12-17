# Linux
##1. Se déplacer et se repérer (Linux)
pwd : « print working directory », c'est-à-dire où suis-je ? Elle affiche le chemin complet du dossier où tu te trouves
whoami : affiche ton nom d'utilisateur.
id : affiche ton identité sur le système. Montre ton numéro d'utilisateur ( uid ), ton groupe principal ( gid ) et la liste de tes groupes.
id -un : affiche seulement ton nom d'utilisateur.-u demande l'utilisateur et -n demande son nom au lieu de son numéro. Le résultat est le même que whoami .
ls : « list », c'est-à-dire qu'est-ce qu'il y a ici ? Elle liste les fichiers et les dossiers.
ls -a : ls qui montre aussi les fichiers cachés.un nom qui commence par un point est caché. L'option -a (all) l'affiche.
ls -l et ls -la : la même chose, mais avec tous les détails et les fichiers cachés (comme .git).  ls avec des détails (-l ), avec ou sans les fichiers cachés (-la ).chaque ligne montre : type et permissions, propriétaire, groupe, taille en octets, date, nom. 
cd : entre dans un dossier (change directory).
cd dossier : « change directory », c'est-à-dire entrer dans un dossier.
cd .. : remonter d'un dossier (c'est ce que tu as fait deux fois).
cd ~ ou cd : retourner dans ton dossier personnel (/home/useryounes).

##2. Créer, copier, déplacer et supprimer
mkdir nom : «make directory» c-v-d créer un dossier nomé (Le nom).
touch : crée un fichier vide. Si le fichier n'existe pas, il le crée vide. S'il existe, il met seulement à jour sa date de modification.
cp source destination : copie un fichier ou un dossier (copy). Pour un dossier, ajoute -r (récursif : copie aussi tout son contenu : (cp -r source destination)).
mv : déplace ou renomme (move).mv source destination. Si la destination est un dossier existant, le fichier y est déplacé. Sinon, il est renommé.
rm : supprime un fichier (remove). Efface le fichier définitivement : il n'y a ni corbeille ni annulation. rm -i demande une confirmation. rm -r supprime un dossier et tout ce qu'il contient.
rmdir : supprime un dossier vide (remove directory). Refuse de supprimer un dossier qui contient quelque chose (« Directory not empty »). C'est une protection.

##3. Afficher, lire et écrire
echo : affiche un texte à l'écran. Écrit ses arguments dans le terminal. Avec > , il écrit dans un fichier en remplaçant le contenu. Avec >> , il ajoute à la fin du fichier.
cat : affiche le contenu d'un fichier.
less : lit un long fichier page par page. q : quitter.
head et tail : head affiche les premières lignes d'un fichier, tail les dernières. 10 lignes par défaut. -n 5 choisit 5 lignes.
wc : compte (word count). -l compte les lignes, -w les mots, -c les octets, -k les kilo octets, -m les mega octets, -g les gegat octets. (wc -l README.md)
nano : éditeur de texte dans le terminal. Ctrl+O et Entrée pour sauvegarder, Ctrl+X pour quitter
man : le manuel d'une commande (manual). Flèches ou espace pour défiler, /mot puis Entrée pour chercher, q pour quitter.

##4. Chercher, filtrer et transformer
file : dit de quel type est un fichier.Regarde le contenu du fichier, pas son nom, et répond : texte ASCII, texte UTF-8, données binaires, archive compressée, programme, image, etc.
find : cherche des fichiers et des dossiers selon des critères (nom, type, taille, propriétaire, permissions…). Find parcourt le dossier indiqué et tous ses sous-dossiers (c'est la récursivité). Pour chaque élément, il teste tes critères. Si tous sont vrais, il affiche le chemin. Forme : find où tests action .
grep : cherche, dans un texte, les lignes qui contiennent un motif. Grep motif fichier . Options : -i ignore les majuscules, -n montre les numéros de ligne, -v inverse (lignes sans le motif), -r cherche dans tous les fichiers d'un dossier, -c compte les lignes trouvées.
sort : trie les lignes d'un texte. Ordre alphabétique par défaut. -n trie comme des nombres, -r inverse l'ordre
uniq : gère les lignes identiques qui se suivent. Comme il ne compare que des lignes voisines, on trie d'abord avec sort . -c compte les répétitions, -d montre seulement les lignes répétées, -u montre seulement les lignes qui n'apparaissent qu'une fois.
cut :  extrait des colonnes d'un texte. -d choisit le séparateur, -f choisit le numéro de la colonne.

##5. Se connecter (SSH)
ssh : ouvre une session sécurisée sur une autre machine.
ssh utilisateur@serveur -p port : L'option -p donne le port. Les échanges sont chiffrés. Le mot de passe ne s'affiche pas quand tu le tapes. La première connexion pose la question de confiance : réponds yes .
ssh-keygen et ssh -T : ssh-keygen crée ta paire de clés, ssh -T git@github.com teste ta connexion à GitHub. la clé privée reste chez toi, la clé publique va chez GitHub. -t choisit le type de clé, -C ajoute un commentaire, -T veut dire « sans ouvrir de terminal sur le serveur ». Une phrase secrète (passphrase) protège la clé privée.(ssh-keygen -t ed25519 -C "nom" : créer ta paire de clés (privée et publique))
ssh -T git@github.com : tester ta connexion à GitHub.
exit : ferme la session en cours.

##6. Git
git --version : voir la version de Git installée.
git config --global user.name "…" : enregistrer ton nom (signature des commits).
git config --global user.email "…" : enregistrer ton courriel no-reply.
git config --list : Affiche tous les réglages (système, global et du dépôt courant)
git config --global --list : Affiche seulement tes réglages globaux, pour vérifier ton identité
git clone adresse : copier un dépôt GitHub sur ton ordinateur, avec son historique.
git status : où j'en suis ? Elle montre l'état de ton dépôt.
git add fichier : préparer un fichier pour le commit (le mettre dans l'« enveloppe »).
git commit -m "message" : enregistrer un changement avec un message.
git commit --amend -m "message" : corriger le dernier commit (seulement avant le push).
git log --oneline : voir l'historique des commits, un par ligne.
git remote -v : voir l'adresse du dépôt sur GitHub.
git remote set-url origin adresse : changer cette adresse (par exemple de HTTPS à SSH).
git push : envoyer tes commits vers GitHub.
