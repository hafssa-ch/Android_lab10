# 🧭LAB 10 : Démo Navigation Drawer et Fragments
Cours : Programmation Mobile : Android avec Java

## 🎯 Objectif

Créer une application Android intégrant un menu latéral de navigation (*Navigation Drawer*) permettant d'afficher dynamiquement
plusieurs fragments dans une seule activité.  
Ce laboratoire couvre :

- La mise en place d'un `DrawerLayout` et d'un `NavigationView`
- La gestion des fragments avec `FragmentManager`
- L'utilisation moderne du `OnBackPressedDispatcher` (remplacement de `onBackPressed()`)
- La personnalisation du menu et des icônes vectorielles

## 🛠️ Technologies utilisées

- **Langage** : Java
- **SDK minimal** : API 24 (Android 7.0)
- **Bibliothèques** : AndroidX, Material Design Components
- **Modèle de départ** : *Empty Views Activity* (car `Navigation Drawer Views Activity` absent)

## 📁 Structure du projet

```
NavigationDrawerDemo10/
├── app/src/main/java/com/example/navigationdrawerdemo10/
│   ├── MainActivity.java
│   ├── BlankFragment.java
│   ├── BlankFragment2.java
│   └── FragmentList.java
├── app/src/main/res/
│   ├── layout/
│   │   ├── activity_main.xml
│   │   ├── nav_header_main.xml
│   │   ├── fragment_blank.xml
│   │   └── fragment_blank2.xml
│   ├── menu/
│   │   └── activity_main_drawer.xml
│   ├── drawable/
│   │   ├── ic_home.xml
│   │   ├── ic_dashboard.xml
│   │   └── ic_list.xml
│   └── values/
│       └── strings.xml
```

## 🚀 Installation et exécution

1. **Cloner le projet** ou importer les fichiers dans Android Studio.
2. **Vérifier les dépendances** dans `build.gradle` (Module: app) :
   ```gradle
   dependencies {
       implementation 'androidx.appcompat:appcompat:1.6.1'
       implementation 'com.google.android.material:material:1.9.0'
       implementation 'androidx.activity:activity:1.6.0'   // Pour OnBackPressedDispatcher
   }
   ```
3. **Sync** le projet avec Gradle.
4. **Exécuter** sur un émulateur ou un périphérique physique (API 24+).

## 🧩 Fonctionnalités

- **Menu latéral** accessible par glissé depuis la gauche ou via l'icône « hamburger » dans la Toolbar.
- **Trois destinations** :
  - *Fragment 1* → fond rose avec texte « Fragment 1 »
  - *Fragment 2* → fond bleu avec texte « Fragment 2 »
  - *Fragment List* → affiche une liste d'éléments (10 items) via un `ListFragment`
- **Gestion du bouton retour** : si le menu est ouvert, il se ferme ; sinon l'application quitte normalement.  
  → Utilisation de l'API moderne `OnBackPressedDispatcher` (compatible gestes Android 10+).


## 🧪 Résultat attendu



https://github.com/user-attachments/assets/a00b21e3-a61f-4f87-9fb0-b090d6478adf



## 📚 Bilan pédagogique

Ce laboratoire vous a permis de :

- Construire manuellement un `NavigationDrawer` sans assistant (à partir d'un projet *Empty*)
- Gérer la navigation entre fragments avec `replace()`
- Utiliser un `ListFragment` avec un `ArrayAdapter`
- Adapter votre code aux évolutions récentes d'Android (`OnBackPressedDispatcher`)
- Personnaliser les icônes et les couleurs des fragments

## ✨ Améliorations possibles

- Ajouter un `Toolbar` avec titre dynamique selon le fragment affiché
- Utiliser `beginTransaction().addToBackStack(null)` pour gérer un historique de navigation
- Charger les données de la liste depuis une source externe (base de données, API)

