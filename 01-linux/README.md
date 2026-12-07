## Linux
# Se déplacer et regarder (Linux)
pwd : « print working directory », c'est-à-dire où suis-je ? Elle affiche le chemin complet du dossier où tu te trouves
ls : « list », c'est-à-dire qu'est-ce qu'il y a ici ? Elle liste les fichiers et les dossiers.
ls -la : la même chose, mais avec tous les détails et les fichiers cachés (comme .git).
cd dossier : « change directory », c'est-à-dire entrer dans un dossier.
cd .. : remonter d'un dossier (c'est ce que tu as fait deux fois).
cd ~ ou cd : retourner dans ton dossier personnel (/home/useryounes).

# Créer, lire et modifier
mkdir nom : «make directory» c-v-d créer un dossier nomé (Le nom).
cat fichier : afficher le contenu d'un fichier dans le terminal.
nano fichier : ouvrir un fichier pour le modifier. Ctrl+O puis Entrée pour sauvegarder, Ctrl+X pour quitter.
man commande : ouvrir le manuel d'une commande (on le quitte avec q).
exit : fermer la session en cours (par exemple pour quitter un serveur distant comme Bandit).

# Se connecter (SSH)
ssh-keygen -t ed25519 -C "nom" : créer ta paire de clés (privée et publique).
ssh -T git@github.com : tester ta connexion à GitHub.
ssh utilisateur@serveur -p port : se connecter à un serveur distant (c'est ce que tu feras pour Bandit).

# Git
git --version : voir la version de Git installée.
git config --global user.name "…" : enregistrer ton nom (signature des commits).
git config --global user.email "…" : enregistrer ton courriel no-reply.
git config --global --list : afficher tes réglages pour les vérifier.
git clone adresse : copier un dépôt GitHub sur ton ordinateur.
git status : où j'en suis ? Elle montre l'état de ton dépôt.
git add fichier : préparer un fichier pour le commit (le mettre dans l'« enveloppe »).
git commit -m "message" : enregistrer un changement avec un message.
git commit --amend -m "message" : corriger le dernier commit (seulement avant le push).
git log --oneline : voir l'historique des commits, un par ligne.
git remote -v : voir l'adresse du dépôt sur GitHub.
git remote set-url origin adresse : changer cette adresse (par exemple de HTTPS à SSH).
git push : envoyer tes commits vers GitHub.
