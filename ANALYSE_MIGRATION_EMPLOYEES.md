# 📋 Analyse de Migration : De la Gestion des Pointages à la Gestion Complète des Employés

## 🎯 Vue d'Ensemble de la Migration

### État Actuel
Le système actuel est centré sur le **traitement des pointages** avec une approche "rapport par rapport" :
- Les employés sont des **entités temporaires** liées aux rapports
- Pas de **profil employé persistant**
- Gestion **réactive** basée sur les uploads Excel
- Focus sur l'**analyse des données de présence**

### Objectif de la Migration
Transformer le système en une **plateforme de gestion RH complète** :
- **Profils employés permanents** et centralisés
- **Gestion proactive** des ressources humaines
- **Historique complet** des employés
- **Fonctionnalités RH avancées**

## 📊 Analyse de l'Architecture Actuelle

### 1. Structure de Données Actuelle

#### Tables Existantes
```sql
-- Rapports (entité centrale)
CREATE TABLE reports (
  id VARCHAR(255) PRIMARY KEY,
  file_name VARCHAR(255) NOT NULL,
  upload_date TIMESTAMP NOT NULL,
  date_range_start VARCHAR(50) NOT NULL,
  date_range_end VARCHAR(50) NOT NULL,
  user_id VARCHAR(255) NOT NULL
);

-- Employés (liés aux rapports)
CREATE TABLE employees (
  id VARCHAR(255) NOT NULL,
  report_id VARCHAR(255) NOT NULL,
  first_name VARCHAR(255) NOT NULL,
  department VARCHAR(255) NOT NULL,
  PRIMARY KEY (id, report_id),
  FOREIGN KEY (report_id) REFERENCES reports(id) ON DELETE CASCADE
);

-- Pointages bruts
CREATE TABLE attendance_records (
  id SERIAL PRIMARY KEY,
  report_id VARCHAR(255) NOT NULL,
  employee_id VARCHAR(255) NOT NULL,
  first_name VARCHAR(255) NOT NULL,
  department VARCHAR(255) NOT NULL,
  date VARCHAR(50) NOT NULL,
  time VARCHAR(50) NOT NULL,
  timestamp VARCHAR(255) NOT NULL
);

-- Pointages traités
CREATE TABLE processed_records (
  id SERIAL PRIMARY KEY,
  report_id VARCHAR(255) NOT NULL,
  employee_id VARCHAR(255) NOT NULL,
  first_name VARCHAR(255) NOT NULL,
  department VARCHAR(255) NOT NULL,
  date VARCHAR(50) NOT NULL,
  arrival_time VARCHAR(50) NOT NULL,
  departure_time VARCHAR(50) NOT NULL,
  duration VARCHAR(50) NOT NULL,
  punch_count INTEGER NOT NULL,
  others_punch TEXT NOT NULL
);
```

#### Problèmes Identifiés
1. **Duplication des données** : `first_name` et `department` répétés partout
2. **Pas de profil centralisé** : Aucune table `employees` permanente
3. **Dépendance aux rapports** : Les employés n'existent que dans le contexte d'un rapport
4. **Pas d'historique** : Impossible de suivre l'évolution d'un employé
5. **Gestion des doublons** : Même employé peut avoir des IDs différents selon les rapports

### 2. Composants et Pages Actuels

#### Pages Existantes
- `/employees/[id]` : Page individuelle d'employé (basique)
- `/reports` : Gestion des rapports
- `/dashboard` : Vue d'ensemble des données

#### Composants Existants
- `EmployeeSchedule` : Planning individuel
- `DepartmentReport` : Rapports par département
- `ShiftAssignment` : Assignation de quarts

#### Limitations Actuelles
1. **Pas de CRUD employés** : Impossible de créer/modifier des employés
2. **Pas de gestion des profils** : Informations limitées
3. **Pas de validation** : Pas de vérification des données employé
4. **Pas de relations** : Pas de liens entre employés et autres entités

## 🚀 Stratégie de Migration

### Phase 1 : Refactoring de la Base de Données

#### 1.1 Création de la Table Employés Centrale
```sql
-- Nouvelle table employés permanente
CREATE TABLE employees (
  id VARCHAR(255) PRIMARY KEY,
  employee_number VARCHAR(50) UNIQUE NOT NULL,
  first_name VARCHAR(255) NOT NULL,
  last_name VARCHAR(255) NOT NULL,
  email VARCHAR(255) UNIQUE,
  phone VARCHAR(20),
  department VARCHAR(255) NOT NULL,
  position VARCHAR(255),
  hire_date DATE,
  status VARCHAR(50) DEFAULT 'active', -- active, inactive, terminated
  manager_id VARCHAR(255),
  workspace_id VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  created_by VARCHAR(255) NOT NULL,
  FOREIGN KEY (manager_id) REFERENCES employees(id),
  FOREIGN KEY (workspace_id) REFERENCES workspaces(id),
  FOREIGN KEY (created_by) REFERENCES users(id)
);

-- Index pour optimiser les requêtes
CREATE INDEX idx_employees_workspace_id ON employees(workspace_id);
CREATE INDEX idx_employees_department ON employees(department);
CREATE INDEX idx_employees_status ON employees(status);
CREATE INDEX idx_employees_employee_number ON employees(employee_number);
```

#### 1.2 Refactoring des Tables de Pointages
```sql
-- Modifier attendance_records pour référencer la table employés
ALTER TABLE attendance_records 
ADD CONSTRAINT fk_attendance_employee 
FOREIGN KEY (employee_id) REFERENCES employees(id);

-- Modifier processed_records de même
ALTER TABLE processed_records 
ADD CONSTRAINT fk_processed_employee 
FOREIGN KEY (employee_id) REFERENCES employees(id);

-- Supprimer les colonnes redondantes
ALTER TABLE attendance_records 
DROP COLUMN first_name,
DROP COLUMN department;

ALTER TABLE processed_records 
DROP COLUMN first_name,
DROP COLUMN department;
```

#### 1.3 Nouvelles Tables RH
```sql
-- Historique des employés
CREATE TABLE employee_history (
  id SERIAL PRIMARY KEY,
  employee_id VARCHAR(255) NOT NULL,
  field_name VARCHAR(100) NOT NULL, -- department, position, status, etc.
  old_value TEXT,
  new_value TEXT,
  changed_by VARCHAR(255) NOT NULL,
  changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  reason TEXT,
  FOREIGN KEY (employee_id) REFERENCES employees(id),
  FOREIGN KEY (changed_by) REFERENCES users(id)
);

-- Contrats et informations contractuelles
CREATE TABLE employee_contracts (
  id VARCHAR(255) PRIMARY KEY,
  employee_id VARCHAR(255) NOT NULL,
  contract_type VARCHAR(50) NOT NULL, -- full-time, part-time, contractor
  start_date DATE NOT NULL,
  end_date DATE,
  salary DECIMAL(10,2),
  currency VARCHAR(3) DEFAULT 'EUR',
  hours_per_week INTEGER,
  status VARCHAR(50) DEFAULT 'active',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (employee_id) REFERENCES employees(id)
);

-- Compétences et formations
CREATE TABLE employee_skills (
  id VARCHAR(255) PRIMARY KEY,
  employee_id VARCHAR(255) NOT NULL,
  skill_name VARCHAR(255) NOT NULL,
  skill_level VARCHAR(50), -- beginner, intermediate, advanced, expert
  certified BOOLEAN DEFAULT FALSE,
  certification_date DATE,
  expiry_date DATE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (employee_id) REFERENCES employees(id)
);

-- Évaluations et performances
CREATE TABLE employee_evaluations (
  id VARCHAR(255) PRIMARY KEY,
  employee_id VARCHAR(255) NOT NULL,
  evaluator_id VARCHAR(255) NOT NULL,
  evaluation_period_start DATE NOT NULL,
  evaluation_period_end DATE NOT NULL,
  overall_rating DECIMAL(3,2), -- 1.00 to 5.00
  comments TEXT,
  goals_achieved TEXT,
  areas_for_improvement TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (employee_id) REFERENCES employees(id),
  FOREIGN KEY (evaluator_id) REFERENCES employees(id)
);
```

### Phase 2 : Migration des Données

#### 2.1 Script de Migration des Employés
```typescript
// lib/migrations/migrate-employees.ts
export async function migrateEmployeesToCentralTable() {
  try {
    // 1. Extraire tous les employés uniques des rapports existants
    const uniqueEmployees = await query(`
      SELECT DISTINCT 
        employee_id,
        first_name,
        department,
        MIN(created_at) as first_seen,
        COUNT(DISTINCT report_id) as report_count
      FROM attendance_records 
      GROUP BY employee_id, first_name, department
      ORDER BY first_seen
    `);

    // 2. Créer les employés dans la nouvelle table
    for (const emp of uniqueEmployees.rows) {
      const employeeId = uuidv4();
      const employeeNumber = generateEmployeeNumber(emp.first_name, emp.department);
      
      await query(`
        INSERT INTO employees (
          id, employee_number, first_name, last_name, 
          department, workspace_id, created_by, created_at
        ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8)
      `, [
        employeeId,
        employeeNumber,
        emp.first_name,
        '', // last_name à compléter manuellement
        emp.department,
        getDefaultWorkspaceId(), // Workspace par défaut
        getSystemUserId(), // Utilisateur système
        emp.first_seen
      ]);

      // 3. Mettre à jour les références dans les tables de pointages
      await query(`
        UPDATE attendance_records 
        SET employee_id = $1 
        WHERE employee_id = $2
      `, [employeeId, emp.employee_id]);

      await query(`
        UPDATE processed_records 
        SET employee_id = $1 
        WHERE employee_id = $2
      `, [employeeId, emp.employee_id]);
    }

    console.log(`✅ Migrated ${uniqueEmployees.rows.length} employees`);
  } catch (error) {
    console.error('❌ Error migrating employees:', error);
    throw error;
  }
}

function generateEmployeeNumber(firstName: string, department: string): string {
  const deptCode = department.substring(0, 3).toUpperCase();
  const nameCode = firstName.substring(0, 3).toUpperCase();
  const random = Math.floor(Math.random() * 1000).toString().padStart(3, '0');
  return `${deptCode}${nameCode}${random}`;
}
```

#### 2.2 Script de Migration des Données
```typescript
// lib/migrations/migrate-attendance-data.ts
export async function migrateAttendanceData() {
  try {
    // 1. Créer des contrats par défaut pour tous les employés
    const employees = await query(`SELECT id, department FROM employees`);
    
    for (const emp of employees.rows) {
      await query(`
        INSERT INTO employee_contracts (
          id, employee_id, contract_type, start_date, 
          hours_per_week, status
        ) VALUES ($1, $2, $3, $4, $5, $6)
      `, [
        uuidv4(),
        emp.id,
        'full-time',
        new Date().toISOString().split('T')[0],
        40,
        'active'
      ]);
    }

    // 2. Créer l'historique initial
    for (const emp of employees.rows) {
      await query(`
        INSERT INTO employee_history (
          employee_id, field_name, new_value, 
          changed_by, reason
        ) VALUES ($1, $2, $3, $4, $5)
      `, [
        emp.id,
        'department',
        emp.department,
        getSystemUserId(),
        'Initial migration from attendance system'
      ]);
    }

    console.log('✅ Attendance data migration completed');
  } catch (error) {
    console.error('❌ Error migrating attendance data:', error);
    throw error;
  }
}
```

### Phase 3 : Nouvelle Architecture des Composants

#### 3.1 Structure des Nouveaux Composants
```
components/
├── employees/
│   ├── employee-list.tsx           # Liste des employés
│   ├── employee-card.tsx           # Carte employé
│   ├── employee-form.tsx           # Formulaire CRUD employé
│   ├── employee-profile.tsx        # Profil complet
│   ├── employee-history.tsx        # Historique des changements
│   ├── employee-contracts.tsx      # Gestion des contrats
│   ├── employee-skills.tsx         # Compétences
│   ├── employee-evaluations.tsx    # Évaluations
│   └── employee-attendance.tsx     # Pointages (refactorisé)
├── hr/
│   ├── department-management.tsx   # Gestion des départements
│   ├── position-management.tsx     # Gestion des postes
│   ├── skill-management.tsx        # Gestion des compétences
│   ├── evaluation-forms.tsx        # Formulaires d'évaluation
│   └── reports/
│       ├── hr-dashboard.tsx        # Dashboard RH
│       ├── attendance-reports.tsx # Rapports de présence
│       ├── performance-reports.tsx # Rapports de performance
│       └── department-reports.tsx  # Rapports par département
└── shared/
    ├── data-table.tsx              # Table générique
    ├── search-filters.tsx          # Filtres de recherche
    └── export-tools.tsx            # Outils d'export
```

#### 3.2 Nouveaux Types TypeScript
```typescript
// lib/types/employee.ts
export interface Employee {
  id: string;
  employeeNumber: string;
  firstName: string;
  lastName: string;
  email?: string;
  phone?: string;
  department: string;
  position?: string;
  hireDate?: Date;
  status: 'active' | 'inactive' | 'terminated';
  managerId?: string;
  workspaceId: string;
  createdAt: Date;
  updatedAt: Date;
  createdBy: string;
}

export interface EmployeeContract {
  id: string;
  employeeId: string;
  contractType: 'full-time' | 'part-time' | 'contractor';
  startDate: Date;
  endDate?: Date;
  salary?: number;
  currency: string;
  hoursPerWeek?: number;
  status: 'active' | 'expired' | 'terminated';
  createdAt: Date;
}

export interface EmployeeSkill {
  id: string;
  employeeId: string;
  skillName: string;
  skillLevel: 'beginner' | 'intermediate' | 'advanced' | 'expert';
  certified: boolean;
  certificationDate?: Date;
  expiryDate?: Date;
  createdAt: Date;
}

export interface EmployeeEvaluation {
  id: string;
  employeeId: string;
  evaluatorId: string;
  evaluationPeriodStart: Date;
  evaluationPeriodEnd: Date;
  overallRating: number;
  comments?: string;
  goalsAchieved?: string;
  areasForImprovement?: string;
  createdAt: Date;
}

export interface EmployeeHistory {
  id: number;
  employeeId: string;
  fieldName: string;
  oldValue?: string;
  newValue?: string;
  changedBy: string;
  changedAt: Date;
  reason?: string;
}
```

### Phase 4 : Nouvelles Pages et Routes

#### 4.1 Structure des Nouvelles Pages
```
app/
├── employees/
│   ├── page.tsx                    # Liste des employés
│   ├── [id]/
│   │   ├── page.tsx               # Profil employé
│   │   ├── edit/
│   │   │   └── page.tsx           # Édition employé
│   │   ├── contracts/
│   │   │   └── page.tsx           # Contrats
│   │   ├── skills/
│   │   │   └── page.tsx           # Compétences
│   │   ├── evaluations/
│   │   │   └── page.tsx           # Évaluations
│   │   └── attendance/
│   │       └── page.tsx           # Pointages
│   └── new/
│       └── page.tsx               # Nouvel employé
├── hr/
│   ├── dashboard/
│   │   └── page.tsx               # Dashboard RH
│   ├── departments/
│   │   └── page.tsx               # Gestion départements
│   ├── positions/
│   │   └── page.tsx               # Gestion postes
│   ├── skills/
│   │   └── page.tsx               # Gestion compétences
│   └── reports/
│       ├── attendance/
│       │   └── page.tsx           # Rapports présence
│       ├── performance/
│       │   └── page.tsx           # Rapports performance
│       └── department/
│           └── page.tsx           # Rapports département
└── api/
    ├── employees/
    │   ├── route.ts               # CRUD employés
    │   ├── [id]/
    │   │   ├── route.ts           # Employé spécifique
    │   │   ├── contracts/
    │   │   │   └── route.ts       # Contrats employé
    │   │   ├── skills/
    │   │   │   └── route.ts       # Compétences employé
    │   │   └── evaluations/
    │   │       └── route.ts       # Évaluations employé
    │   └── search/
    │       └── route.ts           # Recherche employés
    └── hr/
        ├── departments/
        │   └── route.ts           # Gestion départements
        ├── positions/
        │   └── route.ts           # Gestion postes
        └── skills/
            └── route.ts           # Gestion compétences
```

#### 4.2 Actions Serveur pour les Employés
```typescript
// lib/employee-actions.ts
"use server";

import { auth } from "@clerk/nextjs/server";
import { revalidatePath } from "next/cache";
import { v4 as uuidv4 } from "uuid";

export async function createEmployee(employeeData: Omit<Employee, 'id' | 'createdAt' | 'updatedAt'>) {
  const { userId } = await auth();
  if (!userId) throw new Error("User not authenticated");

  const employeeId = uuidv4();
  const now = new Date();

  await query(`
    INSERT INTO employees (
      id, employee_number, first_name, last_name, email, phone,
      department, position, hire_date, status, manager_id, 
      workspace_id, created_by, created_at, updated_at
    ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15)
  `, [
    employeeId,
    employeeData.employeeNumber,
    employeeData.firstName,
    employeeData.lastName,
    employeeData.email,
    employeeData.phone,
    employeeData.department,
    employeeData.position,
    employeeData.hireDate,
    employeeData.status,
    employeeData.managerId,
    employeeData.workspaceId,
    userId,
    now,
    now
  ]);

  // Créer un contrat par défaut
  await createDefaultContract(employeeId, employeeData.workspaceId);

  revalidatePath("/employees");
  return { success: true, employeeId };
}

export async function updateEmployee(employeeId: string, updates: Partial<Employee>) {
  const { userId } = await auth();
  if (!userId) throw new Error("User not authenticated");

  // Récupérer les valeurs actuelles pour l'historique
  const currentEmployee = await getEmployeeById(employeeId);
  if (!currentEmployee) throw new Error("Employee not found");

  // Mettre à jour l'employé
  const updateFields = [];
  const updateValues = [];
  let paramIndex = 1;

  Object.entries(updates).forEach(([key, value]) => {
    if (value !== undefined && key !== 'id' && key !== 'createdAt') {
      updateFields.push(`${key} = $${paramIndex}`);
      updateValues.push(value);
      paramIndex++;
    }
  });

  if (updateFields.length > 0) {
    updateFields.push(`updated_at = $${paramIndex}`);
    updateValues.push(new Date());
    updateValues.push(employeeId);

    await query(`
      UPDATE employees 
      SET ${updateFields.join(', ')} 
      WHERE id = $${paramIndex + 1}
    `, updateValues);

    // Enregistrer l'historique des changements
    await recordEmployeeHistory(employeeId, currentEmployee, updates, userId);
  }

  revalidatePath("/employees");
  revalidatePath(`/employees/${employeeId}`);
  return { success: true };
}

export async function getEmployees(filters?: {
  department?: string;
  status?: string;
  search?: string;
  workspaceId?: string;
}) {
  const { userId } = await auth();
  if (!userId) throw new Error("User not authenticated");

  let whereClause = "WHERE 1=1";
  const params = [];
  let paramIndex = 1;

  if (filters?.department) {
    whereClause += ` AND department = $${paramIndex}`;
    params.push(filters.department);
    paramIndex++;
  }

  if (filters?.status) {
    whereClause += ` AND status = $${paramIndex}`;
    params.push(filters.status);
    paramIndex++;
  }

  if (filters?.search) {
    whereClause += ` AND (first_name ILIKE $${paramIndex} OR last_name ILIKE $${paramIndex} OR employee_number ILIKE $${paramIndex})`;
    const searchTerm = `%${filters.search}%`;
    params.push(searchTerm, searchTerm, searchTerm);
    paramIndex += 3;
  }

  if (filters?.workspaceId) {
    whereClause += ` AND workspace_id = $${paramIndex}`;
    params.push(filters.workspaceId);
    paramIndex++;
  }

  const result = await query(`
    SELECT e.*, m.first_name as manager_first_name, m.last_name as manager_last_name
    FROM employees e
    LEFT JOIN employees m ON e.manager_id = m.id
    ${whereClause}
    ORDER BY e.first_name, e.last_name
  `, params);

  return result.rows;
}

export async function getEmployeeById(employeeId: string) {
  const { userId } = await auth();
  if (!userId) throw new Error("User not authenticated");

  const result = await query(`
    SELECT e.*, m.first_name as manager_first_name, m.last_name as manager_last_name
    FROM employees e
    LEFT JOIN employees m ON e.manager_id = m.id
    WHERE e.id = $1
  `, [employeeId]);

  return result.rows[0] || null;
}

async function recordEmployeeHistory(
  employeeId: string, 
  oldData: Employee, 
  newData: Partial<Employee>, 
  changedBy: string
) {
  const historyEntries = [];

  Object.entries(newData).forEach(([key, newValue]) => {
    if (key !== 'id' && key !== 'createdAt' && key !== 'updatedAt') {
      const oldValue = oldData[key as keyof Employee];
      if (oldValue !== newValue) {
        historyEntries.push({
          employeeId,
          fieldName: key,
          oldValue: oldValue?.toString(),
          newValue: newValue?.toString(),
          changedBy,
          reason: 'Employee profile update'
        });
      }
    }
  });

  if (historyEntries.length > 0) {
    const values = historyEntries.map((_, index) => {
      const baseIndex = index * 6;
      return `($${baseIndex + 1}, $${baseIndex + 2}, $${baseIndex + 3}, $${baseIndex + 4}, $${baseIndex + 5}, $${baseIndex + 6})`;
    }).join(', ');

    const params = historyEntries.flatMap(entry => [
      entry.employeeId,
      entry.fieldName,
      entry.oldValue,
      entry.newValue,
      entry.changedBy,
      entry.reason
    ]);

    await query(`
      INSERT INTO employee_history (
        employee_id, field_name, old_value, new_value, changed_by, reason
      ) VALUES ${values}
    `, params);
  }
}
```

### Phase 5 : Interface Utilisateur Modernisée

#### 5.1 Composant Liste des Employés
```typescript
// components/employees/employee-list.tsx
"use client";

import { useState, useEffect } from "react";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { Badge } from "@/components/ui/badge";
import { Avatar, AvatarFallback, AvatarImage } from "@/components/ui/avatar";
import { Plus, Search, Filter, Download } from "lucide-react";
import { getEmployees } from "@/lib/employee-actions";
import Link from "next/link";

interface Employee {
  id: string;
  employeeNumber: string;
  firstName: string;
  lastName: string;
  email?: string;
  department: string;
  position?: string;
  status: 'active' | 'inactive' | 'terminated';
  managerFirstName?: string;
  managerLastName?: string;
}

export function EmployeeList() {
  const [employees, setEmployees] = useState<Employee[]>([]);
  const [loading, setLoading] = useState(true);
  const [filters, setFilters] = useState({
    search: '',
    department: '',
    status: ''
  });

  useEffect(() => {
    loadEmployees();
  }, [filters]);

  const loadEmployees = async () => {
    try {
      setLoading(true);
      const data = await getEmployees(filters);
      setEmployees(data);
    } catch (error) {
      console.error('Error loading employees:', error);
    } finally {
      setLoading(false);
    }
  };

  const getStatusBadge = (status: string) => {
    const variants = {
      active: 'default',
      inactive: 'secondary',
      terminated: 'destructive'
    } as const;

    return (
      <Badge variant={variants[status as keyof typeof variants] || 'default'}>
        {status}
      </Badge>
    );
  };

  return (
    <div className="space-y-6">
      <div className="flex justify-between items-center">
        <h1 className="text-3xl font-bold">Employees</h1>
        <div className="flex gap-2">
          <Button variant="outline">
            <Download className="mr-2 h-4 w-4" />
            Export
          </Button>
          <Button asChild>
            <Link href="/employees/new">
              <Plus className="mr-2 h-4 w-4" />
              Add Employee
            </Link>
          </Button>
        </div>
      </div>

      {/* Filtres */}
      <Card>
        <CardHeader>
          <CardTitle className="flex items-center gap-2">
            <Filter className="h-5 w-5" />
            Filters
          </CardTitle>
        </CardHeader>
        <CardContent>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div>
              <label className="text-sm font-medium">Search</label>
              <div className="relative">
                <Search className="absolute left-3 top-3 h-4 w-4 text-muted-foreground" />
                <Input
                  placeholder="Search employees..."
                  value={filters.search}
                  onChange={(e) => setFilters({...filters, search: e.target.value})}
                  className="pl-10"
                />
              </div>
            </div>
            <div>
              <label className="text-sm font-medium">Department</label>
              <Select value={filters.department} onValueChange={(value) => setFilters({...filters, department: value})}>
                <SelectTrigger>
                  <SelectValue placeholder="All departments" />
                </SelectTrigger>
                <SelectContent>
                  <SelectItem value="">All departments</SelectItem>
                  <SelectItem value="OPERATION">Operations</SelectItem>
                  <SelectItem value="ADMIN">Administration</SelectItem>
                  <SelectItem value="HR">Human Resources</SelectItem>
                </SelectContent>
              </Select>
            </div>
            <div>
              <label className="text-sm font-medium">Status</label>
              <Select value={filters.status} onValueChange={(value) => setFilters({...filters, status: value})}>
                <SelectTrigger>
                  <SelectValue placeholder="All statuses" />
                </SelectTrigger>
                <SelectContent>
                  <SelectItem value="">All statuses</SelectItem>
                  <SelectItem value="active">Active</SelectItem>
                  <SelectItem value="inactive">Inactive</SelectItem>
                  <SelectItem value="terminated">Terminated</SelectItem>
                </SelectContent>
              </Select>
            </div>
          </div>
        </CardContent>
      </Card>

      {/* Liste des employés */}
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        {loading ? (
          Array.from({ length: 6 }).map((_, i) => (
            <Card key={i} className="animate-pulse">
              <CardContent className="p-6">
                <div className="h-4 bg-muted rounded w-3/4 mb-2"></div>
                <div className="h-3 bg-muted rounded w-1/2"></div>
              </CardContent>
            </Card>
          ))
        ) : (
          employees.map((employee) => (
            <Card key={employee.id} className="hover:shadow-md transition-shadow">
              <CardContent className="p-6">
                <div className="flex items-start justify-between mb-4">
                  <div className="flex items-center gap-3">
                    <Avatar>
                      <AvatarImage src={`/avatars/${employee.id}.jpg`} />
                      <AvatarFallback>
                        {employee.firstName[0]}{employee.lastName[0]}
                      </AvatarFallback>
                    </Avatar>
                    <div>
                      <h3 className="font-semibold">
                        {employee.firstName} {employee.lastName}
                      </h3>
                      <p className="text-sm text-muted-foreground">
                        {employee.employeeNumber}
                      </p>
                    </div>
                  </div>
                  {getStatusBadge(employee.status)}
                </div>

                <div className="space-y-2 text-sm">
                  <div className="flex justify-between">
                    <span className="text-muted-foreground">Department:</span>
                    <span>{employee.department}</span>
                  </div>
                  {employee.position && (
                    <div className="flex justify-between">
                      <span className="text-muted-foreground">Position:</span>
                      <span>{employee.position}</span>
                    </div>
                  )}
                  {employee.managerFirstName && (
                    <div className="flex justify-between">
                      <span className="text-muted-foreground">Manager:</span>
                      <span>{employee.managerFirstName} {employee.managerLastName}</span>
                    </div>
                  )}
                </div>

                <div className="flex gap-2 mt-4">
                  <Button variant="outline" size="sm" asChild className="flex-1">
                    <Link href={`/employees/${employee.id}`}>
                      View Profile
                    </Link>
                  </Button>
                  <Button variant="outline" size="sm" asChild>
                    <Link href={`/employees/${employee.id}/edit`}>
                      Edit
                    </Link>
                  </Button>
                </div>
              </CardContent>
            </Card>
          ))
        )}
      </div>
    </div>
  );
}
```

#### 5.2 Composant Profil Employé
```typescript
// components/employees/employee-profile.tsx
"use client";

import { useState, useEffect } from "react";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs";
import { Badge } from "@/components/ui/badge";
import { Avatar, AvatarFallback, AvatarImage } from "@/components/ui/avatar";
import { Button } from "@/components/ui/button";
import { Edit, Mail, Phone, Calendar, Building, User } from "lucide-react";
import { getEmployeeById } from "@/lib/employee-actions";
import Link from "next/link";

interface EmployeeProfileProps {
  employeeId: string;
}

export function EmployeeProfile({ employeeId }: EmployeeProfileProps) {
  const [employee, setEmployee] = useState<any>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    loadEmployee();
  }, [employeeId]);

  const loadEmployee = async () => {
    try {
      setLoading(true);
      const data = await getEmployeeById(employeeId);
      setEmployee(data);
    } catch (error) {
      console.error('Error loading employee:', error);
    } finally {
      setLoading(false);
    }
  };

  if (loading) {
    return <div className="animate-pulse">Loading...</div>;
  }

  if (!employee) {
    return <div>Employee not found</div>;
  }

  return (
    <div className="space-y-6">
      {/* En-tête du profil */}
      <Card>
        <CardContent className="p-6">
          <div className="flex items-start justify-between">
            <div className="flex items-center gap-4">
              <Avatar className="h-20 w-20">
                <AvatarImage src={`/avatars/${employee.id}.jpg`} />
                <AvatarFallback className="text-lg">
                  {employee.firstName[0]}{employee.lastName[0]}
                </AvatarFallback>
              </Avatar>
              <div>
                <h1 className="text-2xl font-bold">
                  {employee.firstName} {employee.lastName}
                </h1>
                <p className="text-muted-foreground">{employee.employeeNumber}</p>
                <div className="flex items-center gap-2 mt-2">
                  <Badge variant={employee.status === 'active' ? 'default' : 'secondary'}>
                    {employee.status}
                  </Badge>
                  <span className="text-sm text-muted-foreground">
                    {employee.department}
                  </span>
                </div>
              </div>
            </div>
            <Button asChild>
              <Link href={`/employees/${employeeId}/edit`}>
                <Edit className="mr-2 h-4 w-4" />
                Edit Profile
              </Link>
            </Button>
          </div>

          {/* Informations de contact */}
          <div className="grid grid-cols-1 md:grid-cols-2 gap-4 mt-6">
            {employee.email && (
              <div className="flex items-center gap-2">
                <Mail className="h-4 w-4 text-muted-foreground" />
                <span>{employee.email}</span>
              </div>
            )}
            {employee.phone && (
              <div className="flex items-center gap-2">
                <Phone className="h-4 w-4 text-muted-foreground" />
                <span>{employee.phone}</span>
              </div>
            )}
            {employee.hireDate && (
              <div className="flex items-center gap-2">
                <Calendar className="h-4 w-4 text-muted-foreground" />
                <span>Hired: {new Date(employee.hireDate).toLocaleDateString()}</span>
              </div>
            )}
            <div className="flex items-center gap-2">
              <Building className="h-4 w-4 text-muted-foreground" />
              <span>{employee.department}</span>
            </div>
            {employee.position && (
              <div className="flex items-center gap-2">
                <User className="h-4 w-4 text-muted-foreground" />
                <span>{employee.position}</span>
              </div>
            )}
          </div>
        </CardContent>
      </Card>

      {/* Onglets de contenu */}
      <Tabs defaultValue="overview" className="space-y-4">
        <TabsList>
          <TabsTrigger value="overview">Overview</TabsTrigger>
          <TabsTrigger value="attendance">Attendance</TabsTrigger>
          <TabsTrigger value="contracts">Contracts</TabsTrigger>
          <TabsTrigger value="skills">Skills</TabsTrigger>
          <TabsTrigger value="evaluations">Evaluations</TabsTrigger>
          <TabsTrigger value="history">History</TabsTrigger>
        </TabsList>

        <TabsContent value="overview">
          <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
            <Card>
              <CardHeader>
                <CardTitle>Recent Activity</CardTitle>
              </CardHeader>
              <CardContent>
                <p className="text-muted-foreground">No recent activity</p>
              </CardContent>
            </Card>

            <Card>
              <CardHeader>
                <CardTitle>Quick Stats</CardTitle>
              </CardHeader>
              <CardContent>
                <div className="space-y-2">
                  <div className="flex justify-between">
                    <span>Total Attendance Records:</span>
                    <span className="font-medium">0</span>
                  </div>
                  <div className="flex justify-between">
                    <span>Average Hours per Day:</span>
                    <span className="font-medium">0h</span>
                  </div>
                </div>
              </CardContent>
            </Card>
          </div>
        </TabsContent>

        <TabsContent value="attendance">
          <Card>
            <CardHeader>
              <CardTitle>Attendance Records</CardTitle>
            </CardHeader>
            <CardContent>
              <p className="text-muted-foreground">Attendance data will be displayed here</p>
            </CardContent>
          </Card>
        </TabsContent>

        <TabsContent value="contracts">
          <Card>
            <CardHeader>
              <CardTitle>Employment Contracts</CardTitle>
            </CardHeader>
            <CardContent>
              <p className="text-muted-foreground">Contract information will be displayed here</p>
            </CardContent>
          </Card>
        </TabsContent>

        <TabsContent value="skills">
          <Card>
            <CardHeader>
              <CardTitle>Skills & Certifications</CardTitle>
            </CardHeader>
            <CardContent>
              <p className="text-muted-foreground">Skills and certifications will be displayed here</p>
            </CardContent>
          </Card>
        </TabsContent>

        <TabsContent value="evaluations">
          <Card>
            <CardHeader>
              <CardTitle>Performance Evaluations</CardTitle>
            </CardHeader>
            <CardContent>
              <p className="text-muted-foreground">Performance evaluations will be displayed here</p>
            </CardContent>
          </Card>
        </TabsContent>

        <TabsContent value="history">
          <Card>
            <CardHeader>
              <CardTitle>Change History</CardTitle>
            </CardHeader>
            <CardContent>
              <p className="text-muted-foreground">Change history will be displayed here</p>
            </CardContent>
          </Card>
        </TabsContent>
      </Tabs>
    </div>
  );
}
```

## 🔄 Plan de Migration Détaillé

### Étape 1 : Préparation (Semaine 1-2)
1. **Backup complet** de la base de données actuelle
2. **Création des nouvelles tables** sans affecter l'existant
3. **Tests de migration** sur un environnement de développement
4. **Documentation** des processus de migration

### Étape 2 : Migration des Données (Semaine 3)
1. **Script de migration des employés** uniques
2. **Migration des données de pointages** avec nouvelles références
3. **Validation** de l'intégrité des données
4. **Tests** de cohérence des données

### Étape 3 : Développement des Nouvelles Fonctionnalités (Semaine 4-8)
1. **Composants de gestion des employés**
2. **Pages et routes** pour la gestion RH
3. **Actions serveur** pour les opérations CRUD
4. **Interface utilisateur** modernisée

### Étape 4 : Tests et Validation (Semaine 9-10)
1. **Tests unitaires** pour les nouvelles fonctionnalités
2. **Tests d'intégration** avec l'existant
3. **Tests de performance** avec les nouvelles requêtes
4. **Validation utilisateur** avec des données réelles

### Étape 5 : Déploiement (Semaine 11-12)
1. **Déploiement progressif** par fonctionnalité
2. **Formation des utilisateurs** aux nouvelles fonctionnalités
3. **Monitoring** des performances et des erreurs
4. **Support** et corrections post-déploiement

## 📈 Bénéfices de la Migration

### Pour les Utilisateurs
- **Gestion centralisée** des employés
- **Historique complet** des données
- **Interface moderne** et intuitive
- **Fonctionnalités RH avancées**

### Pour les Administrateurs
- **Données cohérentes** et validées
- **Rapports avancés** et personnalisables
- **Gestion des permissions** granulaire
- **Audit trail** complet

### Pour les Développeurs
- **Architecture modulaire** et maintenable
- **Types TypeScript** stricts
- **API RESTful** bien structurée
- **Tests automatisés** complets

## 🚨 Risques et Mitigation

### Risques Identifiés
1. **Perte de données** lors de la migration
2. **Incompatibilité** avec l'existant
3. **Performance dégradée** avec les nouvelles requêtes
4. **Formation utilisateur** nécessaire

### Stratégies de Mitigation
1. **Backups multiples** et tests de restauration
2. **Migration progressive** par étapes
3. **Optimisation des requêtes** et index
4. **Documentation complète** et formation

## 📊 Métriques de Succès

### Techniques
- **Temps de migration** < 4 heures
- **Perte de données** = 0%
- **Performance** maintenue ou améliorée
- **Couverture de tests** > 80%

### Fonctionnelles
- **Adoption utilisateur** > 90% dans les 30 premiers jours
- **Satisfaction utilisateur** > 4/5
- **Réduction des erreurs** de 50%
- **Temps de formation** < 2 heures par utilisateur

---

**Cette migration transformera le système d'un simple processeur de pointages en une plateforme RH complète, tout en préservant l'existant et en ajoutant des fonctionnalités avancées de gestion des employés.**
