# **CAHIER DES CHARGES \- Landing Page E-commerce Électronique**

## **1\. INFORMATIONS GÉNÉRALES**

**Projet** : Landing page pour vendeur d'électronique avec système de gestion  
 **Stack technique** :

* Backend : Python/Flask  
* Frontend : HTML, TailwindCSS  
* Base de données : SQLite  
* Déploiement : À définir (PythonAnywhere, Heroku, Railway)

**Objectif** : Site vitrine professionnel avec gestion autonome des produits par le client

---

## **2\. ARCHITECTURE DU PROJET**

project/  
│  
├── app.py                      \# Application Flask principale  
├── config.py                   \# Configuration (clés secrètes, etc.)  
├── requirements.txt            \# Dépendances Python  
│  
├── models.py                   \# Modèles de base de données  
├── database.db                 \# Base de données SQLite  
│  
├── templates/  
│   ├── base.html              \# Template de base  
│   ├── index.html             \# Landing page (vue publique)  
│   ├── admin/  
│   │   ├── login.html         \# Page de connexion admin  
│   │   ├── dashboard.html     \# Tableau de bord admin  
│   │   ├── products.html      \# Gestion des produits  
│   │   └── settings.html      \# Paramètres du site  
│  
├── static/  
│   ├── css/  
│   │   └── style.css          \# Styles personnalisés  
│   ├── js/  
│   │   └── main.js            \# JavaScript  
│   └── uploads/               \# Images des produits uploadées  
│  
└── utils/  
    ├── auth.py                \# Gestion authentification  
    └── helpers.py             \# Fonctions utilitaires

---

## **3\. BASE DE DONNÉES (SQLite)**

### **Schéma des tables**

**Table : users**

id INTEGER PRIMARY KEY AUTOINCREMENT  
username TEXT UNIQUE NOT NULL  
password\_hash TEXT NOT NULL  
email TEXT  
created\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP

**Table : products**

id INTEGER PRIMARY KEY AUTOINCREMENT  
name TEXT NOT NULL  
brand TEXT  
category TEXT  
price REAL NOT NULL  
old\_price REAL  
description TEXT  
image\_url TEXT  
in\_stock BOOLEAN DEFAULT 1  
is\_featured BOOLEAN DEFAULT 0  
is\_new BOOLEAN DEFAULT 0  
is\_promo BOOLEAN DEFAULT 0  
created\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP  
updated\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP

**Table : categories**

id INTEGER PRIMARY KEY AUTOINCREMENT  
name TEXT UNIQUE NOT NULL  
display\_order INTEGER DEFAULT 0

**Table : site\_settings**

id INTEGER PRIMARY KEY AUTOINCREMENT  
key TEXT UNIQUE NOT NULL  
value TEXT

---

## **4\. FONCTIONNALITÉS**

### **4.1 PARTIE PUBLIQUE (Landing Page)**

**Page d'accueil** (`/`)

**Section 1 : Hero**

* Titre principal accrocheur  
* Sous-titre de proposition de valeur  
* Image/slider de produits vedettes  
* Bouton CTA principal ("Voir nos produits")  
* Design moderne avec gradient/glassmorphism

**Section 2 : Catégories**

* Grille des catégories de produits (Téléphones, Casques, Accessoires, etc.)  
* Icônes/images pour chaque catégorie  
* Filtres cliquables

**Section 3 : Produits**

* Grille responsive des produits  
* Carte produit contenant :  
  * Image du produit  
  * Nom et marque  
  * Prix (prix barré si promo)  
  * Badge "Nouveauté", "Promo", "Rupture de stock"  
  * Bouton "Détails" ou "Commander"  
* Filtres :  
  * Par catégorie  
  * Par marque  
  * Par disponibilité  
  * Par prix (slider)  
* Recherche par mots-clés  
* Affichage : produits en vedette d'abord, puis par date

**Section 4 : Pourquoi nous choisir**

* 3-4 points de valeur (Garantie, Livraison rapide, Prix compétitifs, SAV)  
* Icônes \+ texte

**Section 5 : Témoignages** (optionnel v2)

* Carrousel d'avis clients  
* Note étoiles

**Section 6 : Contact**

* Boutons WhatsApp, Téléphone, Email  
* Adresse physique si applicable  
* Carte Google Maps (optionnel)

**Footer**

* Liens réseaux sociaux  
* Horaires d'ouverture  
* Mentions légales  
* Copyright

### **4.2 PARTIE ADMINISTRATION**

**Route** : `/admin`

**Authentification**

* Page de login (`/admin/login`)  
* Username \+ password  
* Session persistante  
* Protection CSRF  
* Logout (`/admin/logout`)

**Dashboard** (`/admin/dashboard`)

* Statistiques :  
  * Nombre total de produits  
  * Produits en stock / rupture  
  * Produits ajoutés cette semaine  
  * Catégories actives  
* Raccourcis vers actions principales

**Gestion des produits** (`/admin/products`)

*Liste des produits :*

* Tableau avec colonnes : Image, Nom, Marque, Catégorie, Prix, Stock, Actions  
* Recherche rapide  
* Filtres (catégorie, stock, nouveauté)  
* Pagination (20 produits/page)  
* Actions : Modifier, Supprimer, Dupliquer

*Ajouter un produit :* (`/admin/products/add`)

* Formulaire :  
  * Nom du produit (requis)  
  * Marque  
  * Catégorie (liste déroulante)  
  * Prix actuel (requis)  
  * Ancien prix (optionnel pour promotions)  
  * Description  
  * Upload d'image (avec preview)  
  * En stock (checkbox)  
  * Produit vedette (checkbox)  
  * Nouveauté (checkbox)  
  * En promotion (checkbox)  
* Validation côté serveur  
* Messages flash de succès/erreur

*Modifier un produit :* (`/admin/products/edit/<id>`)

* Formulaire pré-rempli  
* Possibilité de changer l'image  
* Sauvegarde avec timestamp updated\_at

*Supprimer un produit :* (`/admin/products/delete/<id>`)

* Confirmation JavaScript  
* Suppression de l'image associée

**Gestion des catégories** (`/admin/categories`)

* Liste des catégories  
* Ajouter/Modifier/Supprimer  
* Ordre d'affichage (drag & drop optionnel v2)

**Paramètres du site** (`/admin/settings`)

* Nom du site/boutique  
* Logo (upload)  
* Slogan/tagline  
* Numéro WhatsApp  
* Numéro téléphone  
* Email  
* Adresse physique  
* Liens réseaux sociaux (Facebook, Instagram, etc.)  
* Image hero principale  
* Couleurs du thème (optionnel v2)

---

## **5\. SPÉCIFICATIONS TECHNIQUES**

### **5.1 Backend (Flask)**

**Routes principales**

\# Publique  
GET  /                          \# Landing page  
GET  /products                  \# Liste produits (avec filtres)  
GET  /product/\<id\>              \# Détail produit (optionnel v2)  
GET  /search?q=\<query\>          \# Recherche

\# Admin  
GET  /admin/login               \# Page login  
POST /admin/login               \# Authentification  
GET  /admin/logout              \# Déconnexion  
GET  /admin/dashboard           \# Dashboard  
GET  /admin/products            \# Liste produits  
GET  /admin/products/add        \# Form ajout  
POST /admin/products/add        \# Création  
GET  /admin/products/edit/\<id\>  \# Form édition  
POST /admin/products/edit/\<id\>  \# Mise à jour  
POST /admin/products/delete/\<id\>\# Suppression  
GET  /admin/categories          \# Gestion catégories  
GET  /admin/settings            \# Paramètres  
POST /admin/settings            \# Sauvegarde paramètres

**Sécurité**

* Hash des mots de passe avec `werkzeug.security`  
* Protection CSRF avec Flask-WTF  
* Sessions sécurisées  
* Login requis pour toutes les routes admin (décorateur `@login_required`)  
* Validation des uploads (types, taille max 5MB)  
* Sanitization des inputs

**Upload d'images**

* Formats acceptés : JPG, PNG, WEBP  
* Taille max : 5MB  
* Redimensionnement automatique (ex: 800x800px max)  
* Noms uniques (timestamp \+ uuid)  
* Stockage dans `/static/uploads/products/`

**Gestion des erreurs**

* Page 404 personnalisée  
* Page 500 personnalisée  
* Logs d'erreurs

### **5.2 Frontend**

**TailwindCSS**

* Utiliser CDN pour la v1  
* Configuration via `tailwind.config.js` pour v2  
* Design responsive mobile-first  
* Breakpoints : sm (640px), md (768px), lg (1024px), xl (1280px)

**Design moderne**

* Palette de couleurs cohérente (définir 1 couleur primaire \+ neutres)  
* Typographie claire (2 polices max)  
* Espaces généreux  
* Ombres et effets subtils  
* Animations au hover  
* Dark mode (optionnel v2)

**Composants réutilisables**

* Cartes produits  
* Boutons (primaire, secondaire, danger)  
* Badges (promo, nouveau, rupture)  
* Formulaires avec validation visuelle  
* Modals  
* Messages flash (succès, erreur, info)

**JavaScript**

* Vanilla JS ou Alpine.js (léger)  
* Fonctionnalités :  
  * Filtres produits dynamiques  
  * Recherche en temps réel (optionnel)  
  * Confirmation de suppression  
  * Preview d'image avant upload  
  * Menu burger mobile  
  * Smooth scroll  
  * Lazy loading images (optionnel)

**Accessibilité**

* Contraste WCAG AA minimum  
* Labels sur tous les inputs  
* Navigation au clavier  
* Alt text sur les images

### **5.3 Performance**

* Images optimisées (compression)  
* Lazy loading  
* Minification CSS/JS en production  
* Cache statique  
* Pagination des produits

---

## **6\. FLUX UTILISATEUR**

### **Client (vendeur) \- Gestion quotidienne**

1. Se connecte à `/admin/login`  
2. Accède au dashboard  
3. Va dans "Produits"  
4. Clique "Ajouter un produit"  
5. Remplit le formulaire, upload photo  
6. Sauvegarde  
7. Produit apparaît immédiatement sur la landing page  
8. Pour modifier : clique sur "Modifier", change le prix, sauvegarde  
9. Se déconnecte

### **Visiteur (acheteur potentiel)**

1. Arrive sur la landing page  
2. Voit les produits en vedette  
3. Utilise les filtres pour trouver un téléphone Samsung  
4. Clique sur un produit  
5. Voit les détails et le prix  
6. Clique sur "Commander via WhatsApp"  
7. Redirigé vers WhatsApp avec message pré-rempli

---

## **7\. DONNÉES INITIALES**

**Compte admin par défaut**

* Username : `admin`  
* Password : `admin123` (à changer au premier login)

**Catégories par défaut**

* Téléphones  
* Casques audio  
* Accessoires  
* Montres connectées  
* Tablettes

**Produits exemples** (5-10 pour démonstration)

* iPhone 15 Pro  
* Samsung Galaxy S24  
* AirPods Pro  
* Casque Sony WH-1000XM5  
* Chargeur USB-C rapide  
* etc.

**Settings par défaut**

* Site name : "ElectroShop"  
* WhatsApp : \+221 XX XXX XX XX  
* Slogan : "Votre partenaire tech de confiance"

---

## **8\. LIVRABLES**

### **Version 1 (MVP \- 1-2 semaines)**

✅ Landing page responsive  
 ✅ Affichage des produits avec filtres basiques  
 ✅ Admin : CRUD complet produits  
 ✅ Admin : Gestion catégories  
 ✅ Admin : Paramètres de base  
 ✅ Upload d'images  
 ✅ Authentification admin  
 ✅ Base de données SQLite fonctionnelle  
 ✅ README avec instructions d'installation

### **Version 2 (Améliorations \- optionnel)**

⬜ Page détail produit  
 ⬜ Recherche avancée avec AJAX  
 ⬜ Statistiques détaillées (graphiques)  
 ⬜ Gestion des commandes (formulaire contact avancé)  
 ⬜ Multi-langues (FR/EN)  
 ⬜ Dark mode  
 ⬜ PWA (Progressive Web App)  
 ⬜ Notifications push  
 ⬜ Export CSV des produits

---

## **9\. DÉPLOIEMENT**

### **Options recommandées**

1. **PythonAnywhere** (gratuit)

   * Idéal pour débuter  
   * 512MB storage gratuit  
   * Domaine : `username.pythonanywhere.com`  
2. **Railway** (gratuit avec limites)

   * Plus moderne  
   * Déploiement Git automatique  
   * $5 de crédit/mois gratuit  
3. **Render** (gratuit)

   * Alternative à Heroku  
   * Auto-déploiement depuis GitHub

### **Instructions de déploiement (à inclure)**

* Variables d'environnement  
* Configuration base de données  
* Commandes d'initialisation  
* Domaine personnalisé (optionnel)

---

## **10\. FICHIERS À CRÉER**

**requirements.txt**

Flask==3.0.0  
Flask-SQLAlchemy==3.0.5  
Flask-Login==0.6.3  
Pillow==10.1.0  
python-dotenv==1.0.0

**.env** (exemple)

SECRET\_KEY=votre\_clé\_secrète\_aléatoire  
DATABASE\_URL=sqlite:///database.db  
UPLOAD\_FOLDER=static/uploads/products  
MAX\_CONTENT\_LENGTH=5242880

**.gitignore**

\_\_pycache\_\_/  
\*.pyc  
.env  
database.db  
static/uploads/products/\*  
\!static/uploads/products/.gitkeep  
venv/  
.DS\_Store

**README.md**

* Description du projet  
* Installation  
* Configuration  
* Utilisation  
* Déploiement  
* Licence

---

## **11\. CRITÈRES DE VALIDATION**

Le projet est considéré comme réussi si :

✅ Un utilisateur peut voir les produits sur la landing page  
 ✅ Le design est professionnel et responsive  
 ✅ L'admin peut se connecter de manière sécurisée  
 ✅ L'admin peut ajouter un produit avec image en moins de 2 minutes  
 ✅ L'admin peut modifier/supprimer des produits  
 ✅ Les filtres fonctionnent correctement  
 ✅ Le site se charge en moins de 3 secondes  
 ✅ Pas d'erreurs dans la console  
 ✅ Le code est commenté et organisé  
 ✅ Le site fonctionne sur mobile

---

## **12\. BUDGET TEMPS ESTIMÉ**

* Setup projet \+ base de données : **2-3h**  
* Modèles et routes backend : **4-5h**  
* Templates HTML : **6-8h**  
* Styling TailwindCSS : **4-6h**  
* JavaScript interactions : **3-4h**  
* Admin panel : **6-8h**  
* Upload images : **2-3h**  
* Tests et debugging : **4-5h**  
* Documentation : **2h**

**TOTAL : 33-44 heures** (4-6 jours à temps plein)

---

## **13\. RESSOURCES UTILES**

* Flask docs : https://flask.palletsprojects.com/  
* TailwindCSS : https://tailwindcss.com/docs  
* SQLite : https://www.sqlitetutorial.net/  
* Unsplash (images gratuites) : https://unsplash.com/  
* Heroicons (icônes) : https://heroicons.com/

---

