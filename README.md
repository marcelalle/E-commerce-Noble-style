# 🛍️ Noble Style – Plateforme d'E-Commerce Premium

## 📋 Description du projet

**Noble Style** est une plateforme d'e-commerce moderne construite avec **Django**, conçue pour offrir une expérience d'achat haut de gamme. Elle combine une interface utilisateur élégante avec un backend robuste pour la gestion des produits, commandes, panier et comptes utilisateurs.

**Stack technique** : Django (Python), SQLite, HTML/CSS/JavaScript

---

## 🎯 Objectif

Créer une plateforme e-commerce premium qui :

- ✅ Offre une expérience d'achat fluide et intuitive
- ✅ Gère efficacement les produits et inventaire
- ✅ Sécurise les transactions et données utilisateur
- ✅ Facilite l'administration et la gestion des commandes
- ✅ Fournit une interface responsif et moderne

---

## 🏢 À propos de Noble Style

- **Type** : Plateforme d'e-commerce
- **Framework** : Django (Python)
- **Base de données** : SQLite
- **Architecture** : Application web complète

---

## 📚 Modules principaux

### 1. **Gestion des Produits** (`products/`)
- Catalogue de produits
- Détails des articles
- Catégories et filtrage
- Images et descriptions
- Gestion du stock

### 2. **Gestion du Panier** (`cart/`)
- Ajout/suppression d'articles
- Calcul du total
- Gestion des quantités
- Persistance du panier
- Mise à jour dynamique

### 3. **Gestion des Commandes** (`orders/`)
- Création de commandes
- Historique des achats
- Suivi des commandes
- Statuts de commande
- Factures

### 4. **Gestion des Comptes** (`accounts/`)
- Création de compte utilisateur
- Authentification sécurisée
- Profil utilisateur
- Adresses de livraison
- Historique d'achats
- Réinitialisation de mot de passe

### 5. **Configuration Django** (`noble_style/`)
- Settings (Configuration du projet)
- URLs (Routage)
- WSGI (Interface serveur web)
- ASGI (Interface asynchrone)

---

## 📂 Structure du projet

```
Noble Style/
├── manage.py                          # Interface de gestion Django
├── db.sqlite3                         # Base de données SQLite
├── Plan de Développement Stratégique.docx # Documentation stratégique
│
├── noble_style/                       # Configuration Django
│   ├── settings.py                    # Paramètres du projet
│   ├── urls.py                        # Routage URL
│   ├── wsgi.py                        # Interface WSGI
│   ├── asgi.py                        # Interface ASGI
│   └── __init__.py
│
├── products/                          # Application produits
│   ├── models.py                      # Modèles de données
│   ├── views.py                       # Vues (logique métier)
│   ├── urls.py                        # URLs de l'app
│   ├── forms.py                       # Formulaires
│   ├── admin.py                       # Interface admin Django
│   └── ... (autre fichiers)
│
├── cart/                              # Application panier
│   ├── models.py                      # Modèles du panier
│   ├── views.py                       # Logique du panier
│   ├── urls.py                        # URLs du panier
│   └── ... (autre fichiers)
│
├── orders/                            # Application commandes
│   ├── models.py                      # Modèles de commande
│   ├── views.py                       # Logique des commandes
│   ├── urls.py                        # URLs des commandes
│   └── ... (autre fichiers)
│
├── accounts/                          # Application comptes
│   ├── models.py                      # Modèles utilisateur
│   ├── views.py                       # Logique authentification
│   ├── urls.py                        # URLs des comptes
│   └── ... (autre fichiers)
│
├── templates/                         # Modèles HTML
│   ├── base.html                      # Template de base
│   ├── index.html                     # Accueil
│   ├── products.html                  # Catalogue
│   ├── product_detail.html            # Détail produit
│   ├── cart.html                      # Panier
│   ├── checkout.html                  # Paiement
│   ├── order_confirmation.html        # Confirmation
│   ├── user_profile.html              # Profil utilisateur
│   └── ... (autres templates)
│
└── static/                            # Fichiers statiques
    ├── css/                           # Feuilles de styles
    │   ├── style.css                  # Styles principaux
    │   ├── responsive.css             # Styles responsif
    │   └── ... (autres fichiers CSS)
    ├── js/                            # Scripts JavaScript
    │   ├── main.js                    # Script principal
    │   ├── cart.js                    # Logique panier
    │   ├── checkout.js                # Logique paiement
    │   └── ... (autres scripts)
    └── images/                        # Images du site
        ├── logo.png                   # Logo
        ├── products/                  # Images produits
        └── ... (autres images)
```

---

## 🎨 Technologies utilisées

### Backend
- **Django 3.2+** : Framework web Python
- **Python 3.8+** : Langage de programmation
- **SQLite** : Base de données légère (développement)
- **Django ORM** : Gestion des données

### Frontend
- **HTML5** : Structure
- **CSS3** : Styles et animations
- **JavaScript (ES6+)** : Interactivité
- **Responsive Design** : Compatible tous appareils

### Sécurité
- **Django Security** : Protection CSRF, XSS, etc.
- **Password Hashing** : Hashage sécurisé des mots de passe
- **Sessions** : Gestion sécurisée des sessions
- **Permissions** : Contrôle d'accès utilisateur

---

## 🚀 Installation & utilisation

### 1. **Prérequis**

- Python 3.8+
- pip (gestionnaire de paquets)
- Django 3.2+
- git

### 2. **Installation locale**

```bash
# Cloner le projet
git clone <url-du-repo>
cd "Noble Style"

# Créer un environnement virtuel
python -m venv env

# Activer l'environnement virtuel
# Windows
env\Scripts\activate
# macOS/Linux
source env/bin/activate

# Installer les dépendances
pip install -r requirements.txt

# Appliquer les migrations
python manage.py migrate

# Créer un compte admin
python manage.py createsuperuser
# Entrez : username, email, password

# Charger les fixtures (données de démonstration)
python manage.py loaddata initial_data  # si disponible
```

### 3. **Lancer le serveur**

```bash
# Mode développement
python manage.py runserver
# Le site sera accessible à http://localhost:8000

# Mode développement (port spécifique)
python manage.py runserver 0.0.0.0:8001
```

### 4. **Accès admin**

- URL : http://localhost:8000/admin
- Identifiants : ceux créés lors de `createsuperuser`
- Gestion des produits, commandes, utilisateurs, etc.

### 5. **Déploiement**

Pour la production :

```bash
# Configuration de production dans settings.py
# DEBUG = False
# ALLOWED_HOSTS = ['votredomaine.com']

# Collecter les fichiers statiques
python manage.py collectstatic

# Utiliser Gunicorn ou uWSGI
pip install gunicorn
gunicorn noble_style.wsgi:application

# Utiliser nginx ou Apache en reverse proxy
# Activer HTTPS (Let's Encrypt)
# Configurer le domaine
```

---

## 📊 Modèles de données

### User (Compte utilisateur)
```python
- username
- email
- password (hashé)
- first_name
- last_name
- date_joined
- is_active
```

### Product (Produit)
```python
- name (nom)
- description
- price (prix)
- category (catégorie)
- image (image)
- stock (stock disponible)
- created_at
- updated_at
```

### Cart (Panier)
```python
- user (lien utilisateur)
- products (articles du panier)
- quantities (quantités)
- created_at
- updated_at
```

### Order (Commande)
```python
- user (lien utilisateur)
- products (articles commandés)
- total_price (prix total)
- status (statut)
- created_at
- estimated_delivery
- shipping_address
```

---

## 🔐 Sécurité & Authentification

### Mesures de sécurité
- ✅ Hashage bcrypt des mots de passe
- ✅ Protection CSRF (tokens)
- ✅ Protection XSS (échappement HTML)
- ✅ Protection SQL Injection (ORM Django)
- ✅ Gestion sécurisée des sessions
- ✅ Validation des formulaires
- ✅ Authentification obligatoire pour les opérations

### Authentification
- ✅ Inscription utilisateur
- ✅ Connexion sécurisée
- ✅ Déconnexion
- ✅ Récupération de mot de passe
- ✅ Vérification d'email (optionnel)
- ✅ Permissions par rôle (admin, client)

---

## 📱 Responsivité

Le site est entièrement responsive et optimisé pour :

- 🖥️ **Desktop** : Affichage optimal sur grands écrans
- 📱 **Mobile** : Interface tactile, menus adaptatifs
- 📲 **Tablette** : Grilles ajustables

---

## 🎯 Palette de couleurs (suggérée)

| Élément | Couleur |
|---------|---------|
| Primaire | `#1a1a1a` (Noir élégant) |
| Accent | `#d4af37` (Or noble) |
| Fond | `#ffffff` ou `#f5f5f5` |
| Texte | `#333333` |
| Succès | `#28a745` (Vert) |
| Erreur | `#dc3545` (Rouge) |
| Info | `#17a2b8` (Bleu) |

---

## 📝 Points importants

### À mettre à jour / À finaliser

- [ ] Configuration des settings.py
- [ ] Migration initiale de la base de données
- [ ] Implémentation des modèles complètement
- [ ] Création des vues (views) pour chaque app
- [ ] Création des templates HTML
- [ ] Intégration du système de paiement
- [ ] Système d'emails (confirmations, notifications)
- [ ] Optimisation des images
- [ ] SEO (meta tags, structured data)
- [ ] Tests unitaires
- [ ] Tests d'intégration

### Améliorations futures

- [ ] Système de paiement complet (Stripe, PayPal)
- [ ] Panier persistant (stockage serveur)
- [ ] Historique des achats
- [ ] Wishlist/Favoris
- [ ] Avis et commentaires produits
- [ ] Recommandations personnalisées
- [ ] Moteur de recherche avancé
- [ ] Filtres et facettes
- [ ] Dashboard administrateur
- [ ] Gestion des expéditions
- [ ] Suivi des commandes en temps réel
- [ ] Programme de fidélité
- [ ] Newsletter
- [ ] Intégration des réseaux sociaux
- [ ] Application mobile
- [ ] API REST (pour frontend moderne ou app)

---

## 🔄 Commandes Django utiles

```bash
# Créer une nouvelle application
python manage.py startapp nom_app

# Créer les migrations
python manage.py makemigrations

# Appliquer les migrations
python manage.py migrate

# Créer superutilisateur
python manage.py createsuperuser

# Shell interactif Django
python manage.py shell

# Collecter les fichiers statiques
python manage.py collectstatic

# Tests
python manage.py test

# Analyser les dépendances
python manage.py check

# Exporter les données
python manage.py dumpdata > backup.json

# Importer les données
python manage.py loaddata backup.json
```

---

## 📦 Dépendances requises

Créer un fichier `requirements.txt` :

```
Django==4.2.0
Pillow==10.0.0
python-decouple==3.8
gunicorn==21.2.0
whitenoise==6.5.0
psycopg2-binary==2.9.7
celery==5.3.0
stripe==5.13.0
```

Installer :
```bash
pip install -r requirements.txt
```

---

## 📞 Support & Contact

Pour toute question ou support :

📧 **Email** : support@noblestyle.com  
🐙 **GitHub** : [Noble Style Repository]  
💼 **LinkedIn** : [Noble Style]  

---

## 🤝 Contribution

Les contributions sont les bienvenues ! Pour contribuer :

1. Fork le projet
2. Créer une branche (`git checkout -b feature/AmazingFeature`)
3. Commit les changements (`git commit -m 'Add some AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

### Guide de contribution
- Respecter les conventions Django
- Écrire des tests pour les nouvelles fonctionnalités
- Documenter les changements
- Suivre PEP 8 pour Python

---

## 📚 Ressources & Documentation

- **Django Official** : https://www.djangoproject.com/
- **Django Documentation** : https://docs.djangoproject.com/
- **Django REST Framework** : https://www.django-rest-framework.org/
- **Python** : https://www.python.org/
- **SQLite** : https://www.sqlite.org/
- **Bootstrap** : https://getbootstrap.com/ (optionnel)

---

## ⚖️ Licence

© 2026 **Noble Style** – Tous droits réservés.

---

## 🌟 Avantages de Noble Style

✅ **Framework robuste** : Django pour la fiabilité  
✅ **Base de données intégrée** : SQLite pour commencer  
✅ **Sécurité** : Protection intégrée contre les attaques  
✅ **Scalabilité** : Facilement upgradable à PostgreSQL  
✅ **Admin panel** : Interface d'administration complète  
✅ **Authentification** : Système d'utilisateurs intégré  
✅ **Flexible** : Architecture modulaire et extensible  
✅ **Gratuit** : Open source et sans coût initial  

---

## 📊 Cas d'utilisation

### E-commerce de luxe
- Vente de produits haut de gamme
- Gestion du stock premium
- Expérience d'achat raffinée

### Boutique en ligne
- Catalogue de produits variés
- Gestion des commandes
- Historique d'achats utilisateur

### Marketplace
- Support pour plusieurs vendeurs (extension future)
- Système de commission
- Gestion décentralisée

---

**Dernière mise à jour** : 2 mai 2026  
**Version** : 1.0 (En développement)  
**Créé avec** ❤️ **pour une expérience d'achat premium**
