# Lab 3 Android – Formulaire et Récapitulatif

Application Android avec 2 écrans réalisée avec Android Studio en Java.

## Objectif
Créer un formulaire de saisie qui transmet les données vers un écran récapitulatif via un Intent.

## Fonctionnalités
- Saisie : Nom & Prénom, Email, Téléphone, Adresse, Ville
- Validation : Nom et Email obligatoires
- Bouton **"Envoyer"** → transmet les données à l'écran 2
- Bouton **"Retour"** → revient au formulaire

## Captures d'écran

### 1. Formulaire vide
<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/4e66e1de-c350-4681-980b-0aec49f0b616" />


### 2. Formulaire rempli
<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/7a8dfb95-2976-48fb-ad1b-e02875c74381" />


### 3. Récapitulatif
<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/d6f43527-bbd8-466a-8ee9-763ce415c9a0" />


## Structure du projet
```
FormulaireApp/
 └── app/src/main/
      ├── java/com/example/formulaireapp/
      │    ├── MainActivity.java       → Écran 1 (formulaire)
      │    └── Screen2Activity.java    → Écran 2 (récapitulatif)
      └── res/layout/
           ├── activity_main.xml       → UI Écran 1
           └── activity_screen2.xml    → UI Écran 2
```

