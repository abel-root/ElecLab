# 📘 Modèle de base de données – Plateforme de formation en ligne (type Udemy)

Ce document décrit **de manière exhaustive** le modèle de base de données d’une plateforme de formation en ligne proche d’**Udemy**, conçu pour être implémenté avec **Node.js + Sequelize + PostgreSQL/MySQL**.

👉 Objectif : servir de **référence de conception** pour coder le backend (API, services, sécurité, paiements).

---

## 1️⃣ Vue d’ensemble du système

### Acteurs
- **Utilisateur (User)** : étudiant, formateur ou administrateur
- **Formateur (Instructor)** : crée et gère des cours
- **Étudiant (Student)** : achète et suit des cours
- **Administrateur (Admin)** : modère la plateforme

### Concepts clés
- Cours structurés en sections et leçons
- Accès aux cours après paiement
- Suivi de progression
- Certifications

---

## 2️⃣ Liste complète des tables

### Tables principales
1. `users`
2. `roles`
3. `courses`
4. `course_categories`
5. `course_instructors`
6. `sections`
7. `lessons`
8. `enrollments`
9. `lesson_progress`
10. `orders`
11. `payments`
12. `reviews`
13. `certificates`

---

## 3️⃣ Détail des tables

---

## 🧑‍💻 3.1 users

Représente tous les utilisateurs de la plateforme.

| Champ | Type | Description |
|-----|-----|------------|
| id | UUID (PK) | Identifiant unique |
| email | STRING (UNIQUE) | Email utilisateur |
| password | STRING | Mot de passe hashé |
| full_name | STRING | Nom complet |
| role_id | FK → roles.id | Rôle utilisateur |
| is_active | BOOLEAN | Compte actif ou non |
| created_at | DATE | Date de création |

🔗 Relations :
- `users` → `roles` (N:1)
- `users` → `orders` (1:N)
- `users` → `enrollments` (1:N)
- `users` → `reviews` (1:N)

---

## 🧾 3.2 roles

Définit les rôles utilisateurs.

| Champ | Type | Description |
|-----|-----|------------|
| id | INT (PK) | Identifiant |
| name | ENUM | STUDENT / INSTRUCTOR / ADMIN |

🔗 Relations :
- `roles` → `users` (1:N)

---

## 📚 3.3 courses

Représente une formation.

| Champ | Type | Description |
|-----|-----|------------|
| id | UUID (PK) | Identifiant du cours |
| title | STRING | Titre |
| description | TEXT | Description |
| price | FLOAT | Prix |
| level | ENUM | BEGINNER / INTERMEDIATE / ADVANCED |
| language | STRING | Langue |
| published | BOOLEAN | Visible ou non |
| created_at | DATE | Date de création |

🔗 Relations :
- `courses` → `sections` (1:N)
- `courses` → `enrollments` (1:N)
- `courses` → `reviews` (1:N)
- `courses` ↔ `users` (N:N via course_instructors)

---

## 🗂️ 3.4 course_categories

Catégorisation des cours.

| Champ | Type | Description |
|-----|-----|------------|
| id | UUID (PK) | Identifiant |
| name | STRING | Nom catégorie |

🔗 Relations :
- `course_categories` → `courses` (1:N)

---

## 👨‍🏫 3.5 course_instructors

Table pivot entre cours et formateurs.

| Champ | Type | Description |
|-----|-----|------------|
| id | UUID (PK) | Identifiant |
| user_id | FK → users.id | Formateur |
| course_id | FK → courses.id | Cours |

🔗 Relations :
- `users` ↔ `courses` (N:N)

---

## 📑 3.6 sections

Structure un cours en parties.

| Champ | Type | Description |
|-----|-----|------------|
| id | UUID (PK) | Identifiant |
| title | STRING | Titre section |
| order | INT | Ordre d’affichage |
| course_id | FK → courses.id | Cours |

🔗 Relations :
- `sections` → `lessons` (1:N)

---

## 🎥 3.7 lessons

Contenu pédagogique (vidéo, texte).

| Champ | Type | Description |
|-----|-----|------------|
| id | UUID (PK) | Identifiant |
| title | STRING | Titre |
| content_type | ENUM | VIDEO / ARTICLE / QUIZ |
| video_url | STRING | URL vidéo |
| duration | INT | Durée (secondes) |
| order | INT | Ordre |
| section_id | FK → sections.id | Section |

🔗 Relations :
- `lessons` → `lesson_progress` (1:N)

---

## 📝 3.8 enrollments

Accès d’un utilisateur à un cours.

| Champ | Type | Description |
|-----|-----|------------|
| id | UUID (PK) | Identifiant |
| user_id | FK → users.id | Étudiant |
| course_id | FK → courses.id | Cours |
| enrolled_at | DATE | Date |

🔗 Relations :
- `users` ↔ `courses` (N:N)

---

## 📈 3.9 lesson_progress

Suivi de progression.

| Champ | Type | Description |
|-----|-----|------------|
| id | UUID (PK) | Identifiant |
| user_id | FK → users.id | Étudiant |
| lesson_id | FK → lessons.id | Leçon |
| completed | BOOLEAN | Terminée |
| progress | FLOAT | % progression |

---

## 💳 3.10 orders

Commande utilisateur.

| Champ | Type | Description |
|-----|-----|------------|
| id | UUID (PK) | Identifiant |
| user_id | FK → users.id | Acheteur |
| total_amount | FLOAT | Montant |
| status | ENUM | PENDING / PAID / FAILED |
| created_at | DATE | Date |

---

## 💰 3.11 payments

Paiement réel (Stripe).

| Champ | Type | Description |
|-----|-----|------------|
| id | UUID (PK) | Identifiant |
| order_id | FK → orders.id | Commande |
| provider | STRING | Stripe |
| provider_ref | STRING | ID externe |
| status | ENUM | SUCCESS / FAILED |

---

## ⭐ 3.12 reviews

Avis des étudiants.

| Champ | Type | Description |
|-----|-----|------------|
| id | UUID (PK) | Identifiant |
| user_id | FK → users.id | Étudiant |
| course_id | FK → courses.id | Cours |
| rating | INT | Note 1–5 |
| comment | TEXT | Commentaire |

---

## 🎓 3.13 certificates

Certificat de réussite.

| Champ | Type | Description |
|-----|-----|------------|
| id | UUID (PK) | Identifiant |
| user_id | FK → users.id | Étudiant |
| course_id | FK → courses.id | Cours |
| issued_at | DATE | Date |

---

## 4️⃣ Résumé des relations

- User ↔ Course : **N:N (enrollments)**
- Course → Section → Lesson : **1:N**
- User → LessonProgress : **1:N**
- User → Order → Payment : **1:N**
- Course ↔ Instructor : **N:N**

---

## 5️⃣ Prêt pour le code ✅

Ce modèle est :
- Compatible Sequelize
- Proche d’Udemy
- Scalable
- Orienté production

👉 Prochaine étape possible :
- Génération **des modèles Sequelize**
- **Diagramme UML / ERD**
- **Migrations Sequelize**
- Mapping API (routes REST)

Dis-moi ce que tu veux faire ensuite.

