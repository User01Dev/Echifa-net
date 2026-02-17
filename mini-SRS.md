# 📘 Mini-SRS  
# EchifaNet – Plateforme de Réservation de Vaccins

---

## 1. Introduction

### 1.1 Objectif

EchifaNet est une plateforme web permettant aux citoyens de réserver un vaccin en ligne auprès des centres de santé disponibles.

L’objectif principal est de :

- Faciliter la prise de rendez-vous pour les vaccins  
- Réduire le temps d’attente dans les centres de santé  
- Centraliser la gestion des réservations  

---

### 1.2 Portée du projet

La plateforme permet :

- Aux patients de créer un compte et se connecter  
- De consulter les vaccins disponibles  
- De réserver un créneau de vaccination  
- Aux administrateurs de gérer les vaccins, centres et réservations  

---

## 2. Description Générale

### 2.1 Acteurs du Système

#### 👤 Patient
- S’inscrire
- Se connecter / Se déconnecter
- Consulter les vaccins
- Réserver un rendez-vous
- Annuler une réservation
- Consulter ses réservations

#### 🛠 Administrateur
- Gérer les vaccins (Ajouter / Modifier / Supprimer)
- Gérer les centres de vaccination
- Gérer les créneaux horaires
- Consulter toutes les réservations

---

## 3. Exigences Fonctionnelles

### 3.1 Gestion des Comptes

- Le système doit permettre à un utilisateur de s’inscrire.
- Le système doit permettre à un utilisateur de se connecter.
- Le système doit permettre la déconnexion sécurisée.
- Le système doit distinguer les rôles (patient / administrateur).

---

### 3.2 Gestion des Vaccins

- L’administrateur peut ajouter un vaccin.
- L’administrateur peut modifier un vaccin.
- L’administrateur peut supprimer un vaccin.
- Le patient peut consulter la liste des vaccins disponibles.

---

### 3.3 Gestion des Centres

- L’administrateur peut ajouter un centre.
- L’administrateur peut modifier un centre.
- L’administrateur peut supprimer un centre.

---

### 3.4 Réservation

- Le patient peut réserver un vaccin dans un centre.
- Le système doit vérifier la disponibilité du créneau.
- Le patient peut annuler une réservation.
- Le système doit enregistrer la date et l’heure de la réservation.
- Une réservation est liée à un utilisateur, un vaccin et un centre.

---

## 4. Exigences Non Fonctionnelles

### 4.1 Sécurité

- Les mots de passe doivent être chiffrés.
- L’accès administrateur doit être sécurisé.
- Les données personnelles doivent être protégées.

---

### 4.2 Performance

- Le système doit répondre en moins de 3 secondes.
- La plateforme doit supporter plusieurs utilisateurs simultanément.

---

### 4.3 Disponibilité

- La plateforme doit être accessible 24h/24 et 7j/7.

---

### 4.4 Compatibilité

- Compatible avec les navigateurs modernes (Chrome, Edge, Firefox).
- Interface responsive (mobile et desktop).

---


## 5. Contraintes Techniques

- Développement Web (ex: Laravel / React / autre stack)
- Base de données relationnelle (MySQL)
- Hébergement web obligatoire
- Utilisation de Git pour le versionnement

---

## 6. Améliorations Futures

- Notifications par email
- Confirmation par SMS
- Tableau de bord statistique
- Paiement en ligne (optionnel)
