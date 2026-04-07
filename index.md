# Receev  
**Analyse personnelle de tickets de caisse — dépenses, inflation, tendances d’achat**

Receev est une plateforme d’analyse de dépenses personnelles basée sur le scan de tickets de caisse PDF.  
Elle permet d’extraire, consolider et visualiser les achats du quotidien afin de suivre son budget, détecter son inflation personnelle et comparer ses habitudes d’achat dans le temps.

---

## 🎯 Objectifs
- Centraliser automatiquement les informations issues de tickets de caisse PDF  
- Consolider les données en modèles structurés (tickets, articles, enseignes)  
- Générer des analyses avancées : dépenses, catégories, tendances, inflation personnelle  
- Comparer ses propres prix aux indices nationaux (INSEE)  
- Offrir une interface web moderne pour explorer ses données

---

## 🏗️ Architecture générale
Receev repose sur une architecture hybride combinant **Python** pour le moteur d’analyse et **.NET 9** pour l’interface web et l’API.

### 🔹 Backend Python — ETL & Analyse
- Extraction PDF → texte → JSON → CSV consolidé  
- Parsing spécialisé selon l’enseigne  
- 30+ analyses statistiques (tickets, articles, inflation, comparaisons annuelles)  
- Intégration des indices INSEE pour mesurer l’inflation personnelle  
- Génération automatique de graphiques, tableaux et rapports

### 🔹 Frontend .NET 9 — API & Dashboard
- API REST ASP.NET Core  
- Interface d’administration Blazor WebAssembly  
- Explorateur d’articles, visualisations annuelles, métriques clés  
- Upload de nouveaux tickets PDF

---

## 🔍 Fonctionnement du pipeline (vue simplifiée)
PDF → Extraction → Parsing → JSON → CSV → Analyses → Dashboard Web


### Étapes principales
1. Dépôt des fichiers PDF dans `dat/`  
2. Extraction du texte brut  
3. Détection de l’enseigne (SuperU, Intermarché, Fnac…)  
4. Parsing spécialisé selon le format du ticket  
5. Consolidation des données (JSON + CSV)  
6. Génération des analyses (PNG, CSV, rapports texte)  
7. Visualisation dans l’interface web

---

## 🛒 Enseignes supportées
| Enseigne      | Niveau de support |
|---------------|------------------|
| **SuperU**    | Complet (2 layouts) |
| **Intermarché** | Partiel |
| **Fnac**       | Minimal |

---

## 📊 Types d’analyses générées

### Tickets
- Totaux hebdomadaires et mensuels  
- Répartition par enseigne  
- Comparaisons annuelles  
- Burn rate  
- Panier moyen  

### Articles
- Résumé par catégorie virtuelle  
- Produits les plus achetés / les plus chers  
- Tendances de prix  
- Comparaisons année N vs N‑1  

### Macro (INSEE)
- Téléchargement automatique des indices de prix français  
- Comparaison inflation personnelle vs inflation nationale  

---

## 🧩 Structure interne (vue d’ensemble)
'''
Receev/
├── pyt/        # Backend Python (ETL + analyse)
├── net/        # API + Dashboard (.NET 9)
├── dat/        # Données (non versionnées)
├── doc/        # Documentation technique
└── config/     # Configuration globale
'''

---

## 📘 Documentation technique
Des guides détaillés existent dans le dépôt privé, notamment :

- Architecture du moteur ETL  
- Architecture du moteur d’analyse  
- Diagrammes de classes Python et .NET  

---

## 📬 Accès au projet
Le code source complet n’est pas public.  
Pour toute demande d’accès ou d’information, merci de me contacter.

