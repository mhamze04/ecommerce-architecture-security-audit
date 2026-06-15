# Rapport d'Évaluation de la Sécurité : Logique Métier & Validation d'API E-Commerce

## 1. Présentation du Projet & Méthodologie
Ce dépôt présente les résultats d'un audit de sécurité en boîte noire (*black-box assessment*) réalisé sur une application web moderne de e-commerce avant sa mise en production. L'objectif était d'évaluer la robustesse de la logique métier, des contrôles de validation des données et des intégrations tierces.

### Démarche Globale & Méthodologie :
1. **Reconnaissance & Cartographie :** Utilisation des outils de développement du navigateur (onglet *Network*) pour analyser les flux de requêtes et comprendre l'architecture globale.
2. **Analyse des Points de Contact (Endpoints) :** Identification d'une architecture sécurisée par proxy d'API backend (`/api/*`), masquant les interactions directes avec l'infrastructure de base de données.
3. **Fuzzing & Manipulation de Données :** Injection de paramètres inattendus, de formats de données corrompus et de modifications logiques dans les formulaires clients pour tester la résilience des endpoints.
4. **Validation de la Logique Métier :** Simulation complète du tunnel d'achat afin de tester la gestion des prix, le contrôle des sessions et la sanitization des variables.

---

## 2. Vulnérabilités Identifiées & Analyse

### 🔴 Faille 1 : Défaut de Validation des Entrées / Corruption de Données (Sévérité : Moyenne)
* **Type de vulnérabilité :** CWE-20: Improper Input Validation
* **Cible :** `POST /api/orders`

**Actions menées & Constat :**
Lors de la phase de validation de la commande, j'ai testé la résistance du formulaire en modifiant les types de données attendus (fuzzing). J'ai soumis une commande réelle en injectant une chaîne de caractères alphabétiques (`"helloo"`) dans le champ obligatoire réservé au numéro de téléphone.

**Résultat & Impact :**
Le proxy d'API backend a traité la requête et a renvoyé un code d'état `200 OK`, enregistrant avec succès la commande corrompue dans la base de données. L'absence de vérification par expression régulière (Regex) ou de sanitization côté serveur expose le système à des vagues de spams automatisés par script, à une pollution de la base de données et à un blocage des processus logistiques.

---

### 🟡 Faille 2 : Absence de Restriction sur Clé API Tierce (Sévérité : Basse)
* **Type de vulnérabilité :** CWE-522: Insufficiently Protected Credentials
* **Cible :** Intégration d'API de Cartographie (Maps)

**Actions menées & Constat :**
En surveillant les en-têtes réseau, j'ai identifié et extrait la clé d'API statique exposée dans les scripts du client. L'analyse des en-têtes de requête a révélé que l'intégration via une Iframe force le navigateur à envoyer un contexte générique (`Referer: https://www.google.com/`).

**Résultat & Impact :**
En raison de ce contexte lié à l'Iframe, le développeur est techniquement dans l'impossibilité d'appliquer une restriction HTTP basée sur son propre domaine (`*.target.com/*`) sans bloquer la fonctionnalité. Un attaquant peut donc cloner cette clé pour l'utiliser de manière illimitée sur des projets externes à fort trafic, transférant ainsi les coûts financiers de consommation d'API vers le propriétaire initial.

---

## 3. Contrôles de Sécurité Validés (Points Forts)
* **Intégrité de la tarification (Sécurisé) :** Les tentatives de manipulation des prix via le DOM/HTML lors du passage au panier ont échoué. Le payload client transmet uniquement les identifiants structurels des produits, forçant le backend à recalculer lui-même les montants de manière étanche.
* **Cloisonnement des accès (Sécurisé) :** Les requêtes directes non authentifiées vers les répertoires sensibles de gestion des commandes ont été systématiquement rejetées par le serveur avec un code `401 Unauthorized`, confirmant la bonne validation des privilèges de session.

---

## 4. Remédiations Proposées
À la suite de cet audit, des recommandations concrètes ont été fournies à l'équipe de développement :
1. **Validation Stricte des Schémas :** Implémentation d'une bibliothèque de validation côté serveur (ex: Zod) pour rejeter les formats incorrects avant toute interaction avec la base de données.
2. **Durcissement des Clés Clouds :** Configuration de restrictions strictes au niveau des services dans la console cloud tierce pour limiter l'usage de la clé exposée uniquement au service de carte embarquée (*Maps Embed API*).
