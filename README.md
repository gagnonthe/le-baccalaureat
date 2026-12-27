# Le Baccalauréat — jeu multijoueur

Jeu multijoueur en ligne inspiré du jeu du Baccalauréat : un présentateur
anime la partie, les joueurs répondent en temps réel depuis leur navigateur.
Le serveur est en Python (Flask + Flask-SocketIO), avec trois écrans :
présentateur, joueur et TV.

Le code du jeu vit dans [`baccalaureat-game/`](baccalaureat-game/), qui
contient son propre README détaillé (structure, installation, tests).

## Lancer en local

```bash
cd baccalaureat-game
python -m venv .venv
source .venv/bin/activate   # Windows : .venv\Scripts\activate
pip install -r requirements.txt
python run.py
```

## État du projet

Projet ancien (octobre 2025), conservé tel quel. Le dossier `.venv/`
committé par erreur à l'époque doit encore être retiré du dépôt
(`git rm -r --cached .venv`) ; le `.gitignore` empêche désormais
de le recommiter.
