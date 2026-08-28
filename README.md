# Turso-en-ligne-Django
Guide de connexion d'une bd en ligne a un projet local
# 🚀 Connecter Django à Turso

Ce guide explique comment connecter une application **Django** à une base de données **Turso (libSQL)** en utilisant le tableau de bord Turso en ligne.

L'objectif est de pouvoir utiliser une base de données distante avec Django tout en gardant les informations sensibles (`URL` et `TOKEN`) dans un fichier `.env`.

---

## 📌 Sommaire

* [1. Prérequis](#1-prérequis)
* [2. Créer une base de données Turso](#2-créer-une-base-de-données-turso)
* [3. Récupérer les informations Turso](#3-récupérer-les-informations-turso)
* [4. Installer les dépendances Django](#4-installer-les-dépendances-django)
* [5. Configurer le fichier `.env`](#5-configurer-le-fichier-env)
* [6. Protéger le fichier `.env`](#6-protéger-le-fichier-env)
* [7. Configurer Django](#7-configurer-django)
* [8. Tester les variables d'environnement](#8-tester-les-variables-denvironnement)
* [9. Tester la connexion à Turso](#9-tester-la-connexion-à-turso)
* [10. Effectuer les migrations](#10-effectuer-les-migrations)
* [11. Lancer Django](#11-lancer-django)
* [12. Préparer le projet pour GitHub](#12-préparer-le-projet-pour-github)
* [13. Erreurs fréquentes](#13-erreurs-fréquentes)
* [14. Structure finale du projet](#14-structure-finale-du-projet)
* [15. Résumé](#15-résumé)

---

# 1. Prérequis

Avant de commencer, il faut avoir :

* Python installé
* Django installé
* un projet Django
* un compte Turso
* une base de données Turso
* un environnement virtuel Python recommandé

Exemple :

```bash
python --version
```

Puis :

```bash
python -m django --version
```

---

# 2. Créer une base de données Turso

Rendez-vous sur :

https://turso.tech/

Connectez-vous à votre compte.

Depuis le **dashboard Turso** :

1. Créez une nouvelle base de données.
2. Donnez-lui un nom.

Exemple :

```text
django_database
```

3. Validez la création.

La base de données est maintenant hébergée sur Turso.

> ℹ️ Dans ce tutoriel, nous utilisons uniquement le dashboard Turso. Il n'est pas nécessaire d'utiliser la CLI Turso pour créer la base.

---

# 3. Récupérer les informations Turso

Après avoir créé votre base de données, ouvrez-la depuis le dashboard.

Vous devez récupérer deux informations :

### Database URL

Elle ressemble généralement à :

```text
libsql://xxxxxxxx.turso.io
```

### Authentication Token

Il s'agit d'un token permettant à Django de s'authentifier auprès de la base.

Il peut ressembler à :

```text
eyJhbGciOi...
```

⚠️ **Ne partagez jamais votre token.**

Ne le mettez pas directement dans :

* GitHub
* Git
* une capture d'écran
* un message public
* votre code source

---

# 4. Installer les dépendances Django

Activez votre environnement virtuel.

### Windows

```bash
venv\Scripts\activate
```

ou, si votre environnement s'appelle `.venv` :

```bash
.venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

Ensuite, installez les packages nécessaires :

```bash
pip install django-libsql-backend python-dotenv
```

Vérifiez l'installation :

```bash
pip show django-libsql-backend
```

Vous pouvez également enregistrer les dépendances :

```bash
pip freeze > requirements.txt
```

---

# 5. Configurer le fichier `.env`

À la racine du projet Django, créez un fichier :

```text
.env
```

Exemple de structure :

```text
mon_projet/
│
├── manage.py
├── .env
├── requirements.txt
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   └── ...
│
└── ...
```

Dans `.env`, ajoutez vos informations Turso :

```env
TURSO_DATABASE_URL=libsql://xxxxxxxx.turso.io
TURSO_AUTH_TOKEN=votre_token
```

Remplacez les valeurs par celles fournies par Turso.

---

# 6. Protéger le fichier `.env`

Le fichier `.env` contient des informations sensibles.

Il ne doit donc **jamais être envoyé sur GitHub**.

Dans `.gitignore`, ajoutez :

```gitignore
.env
```

Vous pouvez également ajouter :

```gitignore
__pycache__/
*.py[cod]
*.sqlite3
venv/
.venv/
env/
.env
```

---

# 7. Configurer Django

Dans :

```text
config/settings.py
```

importez `os` et `load_dotenv` :

```python
import os
from dotenv import load_dotenv

load_dotenv()
```

Puis configurez la base de données :

```python
DATABASES = {
    "default": {
        "ENGINE": "django_libsql",
        "NAME": os.getenv("TURSO_DATABASE_URL"),
        "AUTH_TOKEN": os.getenv("TURSO_AUTH_TOKEN"),
    }
}
```

### ⚠️ Important

Ne faites pas ceci :

```python
DATABASES = {
    "default": {
        "ENGINE": "django_libsql",
        "NAME": "libsql://xxxxxxxx.turso.io",
        "AUTH_TOKEN": "eyJ..."
    }
}
```

Cette méthode expose vos informations sensibles directement dans le code.

La bonne pratique est d'utiliser `.env`.

---

# 8. Tester les variables d'environnement

Avant de lancer les migrations, vérifions que Django arrive à récupérer les variables.

Lancez :

```bash
python manage.py shell
```

Puis :

```python
import os

print(os.getenv("TURSO_DATABASE_URL"))
```

Vous devriez obtenir quelque chose comme :

```text
libsql://xxxxxxxx.turso.io
```

Vous pouvez également vérifier le token :

```python
print(os.getenv("TURSO_AUTH_TOKEN"))
```

⚠️ Ne copiez jamais le résultat du token dans GitHub ou dans une publication.

Pour une vérification plus sûre, vous pouvez simplement faire :

```python
print(bool(os.getenv("TURSO_AUTH_TOKEN")))
```

Si le résultat est :

```text
True
```

le token est bien chargé.

---

# 9. Tester la connexion à Turso

Toujours dans le shell Django :

```python
from django.db import connection
```

Puis :

```python
connection.ensure_connection()
```

Si aucune exception n'est affichée, Django arrive à établir la connexion avec la base.

Vous pouvez également vérifier le backend :

```python
print(connection.vendor)
```

---

# 10. Effectuer les migrations

Une fois la connexion fonctionnelle, vous pouvez créer les migrations :

```bash
python manage.py makemigrations
```

Puis appliquer les migrations :

```bash
python manage.py migrate
```

Django va créer les tables nécessaires dans la base de données Turso.

Vous pouvez ensuite vérifier les données depuis le dashboard Turso.

---

# 11. Lancer Django

Vous pouvez maintenant démarrer le serveur :

```bash
python manage.py runserver
```

Django sera accessible à :

```text
http://127.0.0.1:8000/
```

Vous pouvez également utiliser :

```bash
python manage.py runserver 0.0.0.0:8000
```

si vous souhaitez rendre le serveur accessible sur le réseau local.

---

# 12. Préparer le projet pour GitHub

Pour permettre à d'autres développeurs de reproduire le projet, ne publiez pas votre `.env`.

À la place, créez :

```text
.env.example
```

Avec :

```env
TURSO_DATABASE_URL=
TURSO_AUTH_TOKEN=
```

Cette version peut être envoyée sur GitHub.

Le développeur qui clone votre projet devra ensuite :

1. copier `.env.example`
2. créer `.env`
3. renseigner ses propres informations Turso

Exemple :

```bash
cp .env.example .env
```

Sur Windows, vous pouvez simplement créer manuellement le fichier `.env`.

---

# 13. Erreurs fréquentes

## ❌ `ModuleNotFoundError: No module named 'dotenv'`

Installez :

```bash
pip install python-dotenv
```

---

## ❌ `NAME = None`

Si :

```python
print(os.getenv("TURSO_DATABASE_URL"))
```

retourne :

```text
None
```

vérifiez :

### 1. Le fichier `.env`

Il doit être présent dans le projet.

### 2. Le nom de la variable

Il doit être exactement :

```env
TURSO_DATABASE_URL=...
```

et non :

```env
TURSO_URL=...
```

### 3. `load_dotenv()`

Vérifiez que vous avez :

```python
from dotenv import load_dotenv

load_dotenv()
```

---

## ❌ `AUTH_TOKEN = None`

Vérifiez :

```env
TURSO_AUTH_TOKEN=votre_token
```

Puis :

```python
print(bool(os.getenv("TURSO_AUTH_TOKEN")))
```

Le résultat attendu est :

```text
True
```

---

## ❌ Erreur pendant `migrate`

Si une erreur apparaît pendant :

```bash
python manage.py migrate
```

ne supprimez pas immédiatement vos migrations.

Commencez par vérifier :

* la version de Django
* la version de `django-libsql-backend`
* l'URL Turso
* le token
* la configuration `DATABASES`
* les migrations existantes

Certaines opérations de migration SQLite/libSQL peuvent avoir des limitations selon les versions du backend.

---

# 14. Structure finale du projet

Une structure propre peut ressembler à :

```text
mon_projet/
│
├── .env
├── .env.example
├── .gitignore
├── manage.py
├── requirements.txt
│
├── config/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── mon_app/
│   ├── migrations/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── views.py
│   └── ...
│
└── templates/
```

### Fichiers importants

| Fichier            | Rôle                               |
| ------------------ | ---------------------------------- |
| `.env`             | Contient les informations secrètes |
| `.env.example`     | Modèle à publier sur GitHub        |
| `.gitignore`       | Empêche `.env` d'être envoyé       |
| `settings.py`      | Configuration Django               |
| `requirements.txt` | Liste des dépendances              |
| `manage.py`        | Commandes Django                   |

---

# 15. Résumé

Le fonctionnement général est :

```text
             ┌─────────────────┐
             │     Turso       │
             │                 │
             │  Base libSQL    │
             └────────┬────────┘
                      │
             DATABASE URL
             AUTH TOKEN
                      │
                      ▼
              ┌───────────────┐
              │     .env      │
              │               │
              │ URL + TOKEN   │
              └───────┬───────┘
                      │
                      ▼
              ┌───────────────┐
              │    Django     │
              │  settings.py  │
              └───────┬───────┘
                      │
                      ▼
              django-libsql
                      │
                      ▼
              ┌───────────────┐
              │     Turso     │
              │    Database   │
              └───────────────┘
```

## Commandes principales

Installation :

```bash
pip install django-libsql-backend python-dotenv
```

Migrations :

```bash
python manage.py makemigrations
python manage.py migrate
```

Serveur :

```bash
python manage.py runserver
```

---

# 🔐 Règle de sécurité importante

**Ne mettez jamais votre `TURSO_AUTH_TOKEN` sur GitHub.**

Votre `.gitignore` doit contenir :

```gitignore
.env
```

Et votre dépôt GitHub doit contenir uniquement :

```text
.env.example
```

avec des valeurs vides :

```env
TURSO_DATABASE_URL=
TURSO_AUTH_TOKEN=
```

---

## 📚 Ressources

* Turso : https://turso.tech/
* Django : https://www.djangoproject.com/
* Python dotenv : https://pypi.org/project/python-dotenv/
* Django LibSQL Backend : https://pypi.org/project/django-libsql-backend/

---

# ⭐ Conclusion

Turso permet à une application Django d'utiliser une base de données **SQLite/libSQL distante**.

La méthode recommandée dans ce projet consiste à :

1. créer la base depuis Turso ;
2. récupérer l'URL et le token ;
3. installer le backend libSQL ;
4. stocker les informations dans `.env` ;
5. charger les variables avec `python-dotenv` ;
6. configurer `DATABASES` dans Django ;
7. tester la connexion ;
8. effectuer les migrations ;
9. lancer Django ;
10. protéger les secrets avant de publier le projet sur GitHub.

**Bon développement ! 🚀**
