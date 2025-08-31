Welcome to the openyourmath-v2 wiki!

## Logique de recherche

## 🗂️ **Résumé : Logique de recherche par arborescence**

### **📋 Architecture générale**
**Navigation hiérarchique** : `Chapitre → Sous-chapitre → Exercices`
- Les utilisateurs peuvent naviguer dans l'arbre OU faire une recherche textuelle
- Les deux approches peuvent être combinées (recherche + filtre par chapitre)

### **🔧 Fichiers concernés**

#### **1. Backend - Base de données**
- **`scripts/schema.sql`** : Structure DB avec colonnes `chapter`, `subchapter`
- **`src/lib/db/queries.js`** : Fonctions de recherche avec filtres hiérarchiques
  - `searchExercises()` : Recherche avec filtres chapter/subchapter
  - `getChapterStructure()` : Récupère l'arbre hiérarchique
  - `getSuggestions()` : Autocomplétion

#### **2. Backend - API**
- **`src/routes/api/search/+server.js`** : Endpoint de recherche
  - Extrait les paramètres `chapter`, `subchapter` de l'URL
  - Les transmet aux fonctions de recherche
- **`src/routes/api/chapters/+server.js`** : Endpoint pour la structure des chapitres

#### **3. Frontend - Composants**
- **`src/lib/components/ChapterNavigation.svelte`** : Navigation desktop
  - Arbre hiérarchique cliquable
  - Gestion expand/collapse
  - Émission d'événements `navigate`
- **`src/lib/components/MobileChapterNav.svelte`** : Navigation mobile
  - Menu déroulant avec hiérarchie
  - Interface tactile optimisée

#### **4. Frontend - Pages**
- **`src/routes/+page.svelte`** : Page principale de recherche
  - Combine barre de recherche + navigation par chapitres
  - Gestion des filtres actifs
  - Synchronisation entre tous les composants
- **`src/routes/browse/+page.svelte`** : Page dédiée à la navigation pure

### **⚡ Flux de données**

```
1. Clic utilisateur (chapitre/sous-chapitre)
   ↓
2. Composant navigation émet événement 'navigate' 
   ↓  
3. Page principale met à jour selectedFilters
   ↓
4. Fonction search() construit URL avec paramètres
   ↓
5. API /api/search extrait chapter + subchapter
   ↓
6. Fonction searchExercises() filtre en SQL
   ↓
7. Résultats filtrés remontés à l'interface
```

### **🎯 Logique de filtrage**
- **Sous-chapitre sélectionné** → Filtre UNIQUEMENT sur ce sous-chapitre
- **Chapitre seul sélectionné** → Filtre sur tout le chapitre  
- **Combinable** avec recherche textuelle, difficulté, auteur

### **🔄 Comportements UX**
- **Chapitre replié + clic** → Se déplie et se sélectionne
- **Chapitre déplié + clic** → Se replie (et se désélectionne si sélectionné)
- **Sous-chapitre + clic** → Sélectionne le sous-chapitre spécifiquement
- **Synchronisation** entre desktop/mobile parfaite

**Architecture modulaire** permettant d'ajouter facilement des niveaux supplémentaires (domaines, etc.) ! 🚀