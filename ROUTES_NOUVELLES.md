# 🛣️ Routes du Nouveau Système - Gestion des Employés avec Workspaces

## 📋 Vue d'Ensemble des Routes

### **Architecture des Routes**
- **Routes Système** : Pour les utilisateurs authentifiés via Clerk (HR, managers, admin)
- **Routes Employé** : Pour les employés avec authentification directe
- **Routes API** : Endpoints sécurisés avec vérification des permissions
- **Isolation par Workspace** : Toutes les routes sont contextuelles au workspace

---

## 🏢 Routes Système (Utilisateurs Clerk)

### **1. Routes Principales**

#### **Dashboard et Navigation**
```
/workspaces                                    # Liste des workspaces accessibles
/workspaces/[id]                               # Sélection du workspace
/workspaces/[id]/dashboard                     # Dashboard principal du workspace
/workspaces/[id]/settings                      # Paramètres du workspace
```

#### **Gestion des Employés**
```
/workspaces/[id]/employees                     # Liste des employés du workspace
/workspaces/[id]/employees/new                 # Créer un nouvel employé
/workspaces/[id]/employees/[employeeId]        # Profil détaillé d'un employé
/workspaces/[id]/employees/[employeeId]/edit  # Modifier un employé
/workspaces/[id]/employees/[employeeId]/delete # Supprimer un employé
```

#### **Gestion des Pointages**
```
/workspaces/[id]/attendance                    # Vue d'ensemble des pointages
/workspaces/[id]/attendance/upload             # Upload de fichiers Excel
/workspaces/[id]/attendance/records            # Enregistrements de pointage
/workspaces/[id]/attendance/records/[id]       # Détail d'un enregistrement
```

#### **Gestion des Contrats**
```
/workspaces/[id]/contracts                     # Liste des contrats
/workspaces/[id]/contracts/new                  # Nouveau contrat
/workspaces/[id]/contracts/[id]                 # Détail d'un contrat
/workspaces/[id]/contracts/[id]/edit           # Modifier un contrat
```

#### **Gestion des Évaluations**
```
/workspaces/[id]/evaluations                   # Liste des évaluations
/workspaces/[id]/evaluations/new                # Nouvelle évaluation
/workspaces/[id]/evaluations/[id]               # Détail d'une évaluation
/workspaces/[id]/evaluations/[id]/edit          # Modifier une évaluation
```

#### **Rapports et Analytics**
```
/workspaces/[id]/reports                       # Liste des rapports
/workspaces/[id]/reports/attendance            # Rapports de présence
/workspaces/[id]/reports/performance            # Rapports de performance
/workspaces/[id]/reports/department             # Rapports par département
/workspaces/[id]/reports/employee/[id]         # Rapport individuel employé
```

#### **Gestion RH**
```
/workspaces/[id]/hr                            # Dashboard RH
/workspaces/[id]/hr/departments                 # Gestion des départements
/workspaces/[id]/hr/positions                  # Gestion des postes
/workspaces/[id]/hr/skills                      # Gestion des compétences
/workspaces/[id]/hr/permissions                 # Gestion des permissions
```

---

## 👤 Routes Employé (Authentification Directe)

### **1. Authentification Employé**
```
/workspaces/[id]/employee/login                # Connexion employé
/workspaces/[id]/employee/logout               # Déconnexion employé
/workspaces/[id]/employee/forgot-password      # Mot de passe oublié
```

### **2. Dashboard Employé**
```
/workspaces/[id]/employee/dashboard            # Dashboard personnel
/workspaces/[id]/employee/profile              # Profil personnel (lecture seule)
/workspaces/[id]/employee/attendance           # Mes pointages
/workspaces/[id]/employee/contracts            # Mes contrats
/workspaces/[id]/employee/evaluations          # Mes évaluations
/workspaces/[id]/employee/history               # Mon historique
```

### **3. Actions Employé**
```
/workspaces/[id]/employee/clock-in             # Pointage d'arrivée
/workspaces/[id]/employee/clock-out            # Pointage de départ
/workspaces/[id]/employee/request-time-off     # Demande de congé
/workspaces/[id]/employee/update-profile       # Mettre à jour le profil
```

---

## 🔌 Routes API

### **1. API Workspaces**
```
GET    /api/workspaces                         # Liste des workspaces de l'utilisateur
POST   /api/workspaces                         # Créer un nouveau workspace
GET    /api/workspaces/[id]                    # Détails d'un workspace
PUT    /api/workspaces/[id]                    # Modifier un workspace
DELETE /api/workspaces/[id]                    # Supprimer un workspace

GET    /api/workspaces/[id]/members            # Membres du workspace
POST   /api/workspaces/[id]/invite             # Inviter un membre
PUT    /api/workspaces/[id]/members/[userId]   # Modifier le rôle d'un membre
DELETE /api/workspaces/[id]/members/[userId]   # Retirer un membre

GET    /api/workspaces/[id]/permissions        # Permissions de l'utilisateur
```

### **2. API Employés**
```
GET    /api/workspaces/[id]/employees          # Liste des employés du workspace
POST   /api/workspaces/[id]/employees          # Créer un employé
GET    /api/workspaces/[id]/employees/[id]     # Détails d'un employé
PUT    /api/workspaces/[id]/employees/[id]     # Modifier un employé
DELETE /api/workspaces/[id]/employees/[id]     # Supprimer un employé

GET    /api/workspaces/[id]/employees/search   # Recherche d'employés
POST   /api/workspaces/[id]/employees/bulk     # Import en masse
GET    /api/workspaces/[id]/employees/export   # Export des employés
```

### **3. API Pointages**
```
GET    /api/workspaces/[id]/attendance         # Pointages du workspace
POST   /api/workspaces/[id]/attendance/upload  # Upload de fichier Excel
GET    /api/workspaces/[id]/attendance/records # Enregistrements de pointage
POST   /api/workspaces/[id]/attendance/process # Traitement des pointages
GET    /api/workspaces/[id]/attendance/export  # Export des pointages
```

### **4. API Contrats**
```
GET    /api/workspaces/[id]/contracts          # Contrats du workspace
POST   /api/workspaces/[id]/contracts          # Créer un contrat
GET    /api/workspaces/[id]/contracts/[id]     # Détails d'un contrat
PUT    /api/workspaces/[id]/contracts/[id]     # Modifier un contrat
DELETE /api/workspaces/[id]/contracts/[id]    # Supprimer un contrat
```

### **5. API Évaluations**
```
GET    /api/workspaces/[id]/evaluations        # Évaluations du workspace
POST   /api/workspaces/[id]/evaluations        # Créer une évaluation
GET    /api/workspaces/[id]/evaluations/[id]   # Détails d'une évaluation
PUT    /api/workspaces/[id]/evaluations/[id]   # Modifier une évaluation
DELETE /api/workspaces/[id]/evaluations/[id]  # Supprimer une évaluation
```

### **6. API Employé (Authentification Directe)**
```
POST   /api/workspaces/[id]/employee/auth     # Authentification employé
GET    /api/workspaces/[id]/employee/profile   # Profil de l'employé connecté
PUT    /api/workspaces/[id]/employee/profile   # Mettre à jour le profil
GET    /api/workspaces/[id]/employee/attendance # Pointages de l'employé
POST   /api/workspaces/[id]/employee/clock     # Pointage (arrivée/départ)
GET    /api/workspaces/[id]/employee/contracts # Contrats de l'employé
GET    /api/workspaces/[id]/employee/evaluations # Évaluations de l'employé
```

### **7. API Rapports**
```
GET    /api/workspaces/[id]/reports/attendance # Rapport de présence
GET    /api/workspaces/[id]/reports/performance # Rapport de performance
GET    /api/workspaces/[id]/reports/department  # Rapport par département
GET    /api/workspaces/[id]/reports/employee/[id] # Rapport individuel
POST   /api/workspaces/[id]/reports/generate   # Générer un rapport
GET    /api/workspaces/[id]/reports/export     # Export de rapport
```

### **8. API RH**
```
GET    /api/workspaces/[id]/hr/departments     # Départements
POST   /api/workspaces/[id]/hr/departments     # Créer un département
GET    /api/workspaces/[id]/hr/positions       # Postes
POST   /api/workspaces/[id]/hr/positions       # Créer un poste
GET    /api/workspaces/[id]/hr/skills          # Compétences
POST   /api/workspaces/[id]/hr/skills          # Créer une compétence
```

---

## 🔐 Routes d'Authentification

### **1. Authentification Système (Clerk)**
```
/sign-in                                        # Connexion utilisateur système
/sign-up                                        # Inscription utilisateur système
/sign-out                                       # Déconnexion
/auth/callback                                  # Callback d'authentification Clerk
```

### **2. Authentification Employé**
```
/workspaces/[id]/employee/login                # Connexion employé
/workspaces/[id]/employee/logout               # Déconnexion employé
/workspaces/[id]/employee/forgot-password      # Mot de passe oublié
/workspaces/[id]/employee/reset-password       # Réinitialisation mot de passe
```

### **3. Gestion des Invitations**
```
/workspaces/invitations                         # Page des invitations
/workspaces/invitations/[token]                 # Accepter/refuser une invitation
/workspaces/invitations/[token]/accept          # Accepter une invitation
/workspaces/invitations/[token]/decline         # Refuser une invitation
```

---

## 📱 Routes Mobile (Responsive)

### **1. Interface Mobile Employé**
```
/workspaces/[id]/employee/mobile/dashboard    # Dashboard mobile
/workspaces/[id]/employee/mobile/clock         # Pointage mobile
/workspaces/[id]/employee/mobile/profile       # Profil mobile
/workspaces/[id]/employee/mobile/attendance    # Pointages mobile
```

### **2. Interface Mobile Système**
```
/workspaces/[id]/mobile/employees              # Liste employés mobile
/workspaces/[id]/mobile/attendance             # Pointages mobile
/workspaces/[id]/mobile/reports                # Rapports mobile
```

---

## 🛡️ Routes de Sécurité

### **1. Middleware de Sécurité**
```
Toutes les routes /workspaces/[id]/*           # Protégées par middleware
Toutes les routes /api/workspaces/[id]/*      # Protégées par middleware
```

### **2. Vérification des Permissions**
```
Chaque route vérifie :
- Accès au workspace
- Permissions sur la ressource
- Type d'utilisateur (système vs employé)
- Isolation des données
```

---

## 📊 Routes de Monitoring

### **1. Administration Système**
```
/admin                                         # Dashboard administrateur
/admin/workspaces                              # Gestion des workspaces
/admin/users                                   # Gestion des utilisateurs
/admin/analytics                               # Analytics système
/admin/logs                                    # Logs système
```

### **2. Monitoring et Debug**
```
/api/health                                    # Santé de l'API
/api/workspaces/[id]/health                   # Santé du workspace
/api/workspaces/[id]/logs                     # Logs du workspace
/api/workspaces/[id]/metrics                  # Métriques du workspace
```

---

## 🔄 Routes de Migration

### **1. Migration des Données**
```
/api/migration/employees                       # Migration des employés
/api/migration/attendance                      # Migration des pointages
/api/migration/workspaces                     # Migration des workspaces
/api/migration/validate                       # Validation de la migration
```

### **2. Scripts de Migration**
```
/scripts/migrate-employees                     # Script migration employés
/scripts/migrate-attendance                    # Script migration pointages
/scripts/validate-data                         # Script validation données
```

---

## 📋 Résumé des Routes par Catégorie

### **Routes Système (Clerk)**
- **Navigation** : 4 routes
- **Employés** : 6 routes
- **Pointages** : 4 routes
- **Contrats** : 4 routes
- **Évaluations** : 4 routes
- **Rapports** : 5 routes
- **RH** : 4 routes

### **Routes Employé**
- **Authentification** : 4 routes
- **Dashboard** : 6 routes
- **Actions** : 4 routes

### **Routes API**
- **Workspaces** : 8 routes
- **Employés** : 8 routes
- **Pointages** : 5 routes
- **Contrats** : 5 routes
- **Évaluations** : 5 routes
- **Employé** : 6 routes
- **Rapports** : 6 routes
- **RH** : 6 routes

### **Routes d'Authentification**
- **Système** : 4 routes
- **Employé** : 4 routes
- **Invitations** : 4 routes

### **Routes Spécialisées**
- **Mobile** : 6 routes
- **Sécurité** : Middleware sur toutes les routes
- **Monitoring** : 8 routes
- **Migration** : 6 routes

---

## 🎯 **Total des Routes**

- **Routes Système** : 31 routes
- **Routes Employé** : 14 routes
- **Routes API** : 49 routes
- **Routes d'Authentification** : 12 routes
- **Routes Spécialisées** : 20 routes

**Total : 126 routes** avec isolation complète par workspace et gestion des permissions granulaire.

---

**Cette architecture de routes garantit une séparation claire entre les utilisateurs système et les employés, avec une isolation totale des données par workspace et une gestion des permissions appropriée pour chaque type d'utilisateur.**
