# 📋 Analyse de Migration Complète : Gestion des Employés avec Authentification et Permissions par Workspace

## 🎯 Vue d'Ensemble de la Migration Intégrée

### État Actuel
Le système actuel a une **architecture workspace** bien établie avec :
- **Authentification Clerk** pour les utilisateurs système
- **Workspaces isolés** avec rôles (owner, editor, viewer)
- **Permissions granulaire** par workspace
- **Données isolées** par workspace

### Objectif de la Migration
Transformer le système en une **plateforme RH complète** tout en préservant :
- **L'isolation par workspace** (chaque entreprise = workspace)
- **L'authentification des employés** (pas seulement des utilisateurs système)
- **La gestion des permissions** (employés vs utilisateurs système)
- **La sécurité des données** (isolation totale entre workspaces)

## 🏗️ Architecture Intégrée : Employés + Workspaces + Authentification

### 1. Système d'Authentification Hybride

#### 1.1 Types d'Utilisateurs
```typescript
// lib/types/auth.ts
export type UserType = 'system_user' | 'employee';

export interface SystemUser {
  id: string;
  clerkId: string; // ID Clerk
  email: string;
  firstName: string;
  lastName: string;
  role: 'admin' | 'hr_manager' | 'manager' | 'viewer';
  workspaces: WorkspaceMembership[];
  createdAt: Date;
  lastLoginAt: Date;
}

export interface Employee {
  id: string;
  employeeNumber: string;
  firstName: string;
  lastName: string;
  email: string;
  phone?: string;
  department: string;
  position?: string;
  hireDate: Date;
  status: 'active' | 'inactive' | 'terminated';
  managerId?: string;
  workspaceId: string; // Isolation par workspace
  userType: 'employee';
  // Authentification employé
  employeeAuth?: {
    hasAccess: boolean;
    permissions: EmployeePermission[];
    lastLoginAt?: Date;
  };
  createdAt: Date;
  updatedAt: Date;
  createdBy: string; // System user qui a créé l'employé
}

export interface WorkspaceMembership {
  workspaceId: string;
  role: 'owner' | 'editor' | 'viewer';
  permissions: SystemUserPermission[];
}

export interface SystemUserPermission {
  resource: 'employees' | 'reports' | 'attendance' | 'contracts' | 'evaluations';
  actions: ('create' | 'read' | 'update' | 'delete')[];
}

export interface EmployeePermission {
  resource: 'own_profile' | 'own_attendance' | 'own_contracts' | 'team_attendance';
  actions: ('read' | 'update')[];
}
```

#### 1.2 Tables d'Authentification Étendues
```sql
-- Utilisateurs système (Clerk)
CREATE TABLE system_users (
  id VARCHAR(255) PRIMARY KEY,
  clerk_id VARCHAR(255) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  first_name VARCHAR(255) NOT NULL,
  last_name VARCHAR(255) NOT NULL,
  role VARCHAR(50) NOT NULL DEFAULT 'viewer',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_login_at TIMESTAMP
);

-- Employés avec authentification
CREATE TABLE employees (
  id VARCHAR(255) PRIMARY KEY,
  employee_number VARCHAR(255) NOT NULL,
  first_name VARCHAR(255) NOT NULL,
  last_name VARCHAR(255) NOT NULL,
  email VARCHAR(255) UNIQUE,
  phone VARCHAR(20),
  department VARCHAR(255) NOT NULL,
  position VARCHAR(255),
  hire_date DATE,
  status VARCHAR(50) DEFAULT 'active',
  manager_id VARCHAR(255),
  workspace_id VARCHAR(255) NOT NULL, -- ISOLATION PAR WORKSPACE
  user_type VARCHAR(20) DEFAULT 'employee',
  -- Authentification employé
  has_employee_access BOOLEAN DEFAULT FALSE,
  employee_password_hash VARCHAR(255), -- Optionnel : mot de passe employé
  last_login_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  created_by VARCHAR(255) NOT NULL, -- System user qui a créé l'employé
  
  FOREIGN KEY (manager_id) REFERENCES employees(id),
  FOREIGN KEY (workspace_id) REFERENCES workspaces(id),
  FOREIGN KEY (created_by) REFERENCES system_users(id),
  UNIQUE(employee_number, workspace_id) -- Numéro unique par workspace
);

-- Permissions des utilisateurs système par workspace
CREATE TABLE system_user_permissions (
  id VARCHAR(255) PRIMARY KEY,
  user_id VARCHAR(255) NOT NULL,
  workspace_id VARCHAR(255) NOT NULL,
  resource VARCHAR(50) NOT NULL, -- employees, reports, attendance, contracts, evaluations
  actions TEXT NOT NULL, -- JSON array: ["create", "read", "update", "delete"]
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  FOREIGN KEY (user_id) REFERENCES system_users(id),
  FOREIGN KEY (workspace_id) REFERENCES workspaces(id),
  UNIQUE(user_id, workspace_id, resource)
);

-- Permissions des employés
CREATE TABLE employee_permissions (
  id VARCHAR(255) PRIMARY KEY,
  employee_id VARCHAR(255) NOT NULL,
  resource VARCHAR(50) NOT NULL, -- own_profile, own_attendance, own_contracts, team_attendance
  actions TEXT NOT NULL, -- JSON array: ["read", "update"]
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  FOREIGN KEY (employee_id) REFERENCES employees(id),
  UNIQUE(employee_id, resource)
);
```

### 2. Gestion des Permissions par Workspace

#### 2.1 Système de Permissions Granulaire
```typescript
// lib/permissions/workspace-permissions.ts
export class WorkspacePermissionManager {
  // Vérifier si un utilisateur système peut accéder à un workspace
  static async canAccessWorkspace(userId: string, workspaceId: string): Promise<boolean> {
    const result = await query(`
      SELECT 1 FROM workspace_members 
      WHERE user_id = $1 AND workspace_id = $2
    `, [userId, workspaceId]);
    
    return result.rows.length > 0;
  }

  // Vérifier les permissions sur une ressource dans un workspace
  static async hasPermission(
    userId: string, 
    workspaceId: string, 
    resource: string, 
    action: string
  ): Promise<boolean> {
    // Vérifier d'abord l'accès au workspace
    const hasAccess = await this.canAccessWorkspace(userId, workspaceId);
    if (!hasAccess) return false;

    // Vérifier les permissions spécifiques
    const result = await query(`
      SELECT actions FROM system_user_permissions 
      WHERE user_id = $1 AND workspace_id = $2 AND resource = $3
    `, [userId, workspaceId, resource]);

    if (result.rows.length === 0) return false;

    const actions = JSON.parse(result.rows[0].actions);
    return actions.includes(action);
  }

  // Vérifier si un employé peut accéder à ses propres données
  static async canEmployeeAccessOwnData(
    employeeId: string, 
    resource: string, 
    action: string
  ): Promise<boolean> {
    const result = await query(`
      SELECT actions FROM employee_permissions 
      WHERE employee_id = $1 AND resource = $2
    `, [employeeId, resource]);

    if (result.rows.length === 0) return false;

    const actions = JSON.parse(result.rows[0].actions);
    return actions.includes(action);
  }

  // Vérifier si un employé peut accéder aux données d'équipe
  static async canEmployeeAccessTeamData(
    employeeId: string, 
    targetEmployeeId: string, 
    resource: string
  ): Promise<boolean> {
    // Vérifier si l'employé est manager du target
    const isManager = await query(`
      SELECT 1 FROM employees 
      WHERE id = $1 AND manager_id = $2
    `, [targetEmployeeId, employeeId]);

    if (isManager.rows.length > 0) {
      // Manager peut voir les données de son équipe
      return await this.canEmployeeAccessOwnData(employeeId, 'team_attendance', 'read');
    }

    return false;
  }
}
```

#### 2.2 Actions Serveur avec Vérification des Permissions
```typescript
// lib/employee-actions.ts
"use server";

import { auth } from "@clerk/nextjs/server";
import { WorkspacePermissionManager } from "./permissions/workspace-permissions";

export async function createEmployee(
  employeeData: Omit<Employee, 'id' | 'createdAt' | 'updatedAt'>, 
  workspaceId: string
) {
  const { userId } = await auth();
  if (!userId) throw new Error("User not authenticated");

  // Vérifier les permissions
  const canCreate = await WorkspacePermissionManager.hasPermission(
    userId, 
    workspaceId, 
    'employees', 
    'create'
  );
  
  if (!canCreate) {
    throw new Error("Insufficient permissions to create employees in this workspace");
  }

  // Vérifier l'accès au workspace
  const hasWorkspaceAccess = await WorkspacePermissionManager.canAccessWorkspace(
    userId, 
    workspaceId
  );
  
  if (!hasWorkspaceAccess) {
    throw new Error("Access denied to this workspace");
  }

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
    workspaceId, // ISOLATION PAR WORKSPACE
    userId,
    now,
    now
  ]);

  // Créer les permissions par défaut pour l'employé
  await createDefaultEmployeePermissions(employeeId);

  revalidatePath(`/workspaces/${workspaceId}/employees`);
  return { success: true, employeeId };
}

export async function getEmployees(workspaceId: string, filters?: EmployeeFilters) {
  const { userId } = await auth();
  if (!userId) throw new Error("User not authenticated");

  // Vérifier l'accès au workspace
  const hasWorkspaceAccess = await WorkspacePermissionManager.canAccessWorkspace(
    userId, 
    workspaceId
  );
  
  if (!hasWorkspaceAccess) {
    throw new Error("Access denied to this workspace");
  }

  // Vérifier les permissions de lecture
  const canRead = await WorkspacePermissionManager.hasPermission(
    userId, 
    workspaceId, 
    'employees', 
    'read'
  );
  
  if (!canRead) {
    throw new Error("Insufficient permissions to read employees in this workspace");
  }

  let whereClause = "WHERE workspace_id = $1";
  const params = [workspaceId];
  let paramIndex = 2;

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

  const result = await query(`
    SELECT e.*, m.first_name as manager_first_name, m.last_name as manager_last_name
    FROM employees e
    LEFT JOIN employees m ON e.manager_id = m.id
    ${whereClause}
    ORDER BY e.first_name, e.last_name
  `, params);

  return result.rows;
}

// Fonction pour les employés qui accèdent à leurs propres données
export async function getEmployeeOwnData(employeeId: string) {
  // Cette fonction sera appelée quand un employé se connecte
  // Vérifier que l'employé a accès à ses propres données
  const canAccess = await WorkspacePermissionManager.canEmployeeAccessOwnData(
    employeeId, 
    'own_profile', 
    'read'
  );
  
  if (!canAccess) {
    throw new Error("Employee access denied to own data");
  }

  const result = await query(`
    SELECT e.*, m.first_name as manager_first_name, m.last_name as manager_last_name
    FROM employees e
    LEFT JOIN employees m ON e.manager_id = m.id
    WHERE e.id = $1
  `, [employeeId]);

  return result.rows[0];
}

async function createDefaultEmployeePermissions(employeeId: string) {
  const defaultPermissions = [
    { resource: 'own_profile', actions: ['read', 'update'] },
    { resource: 'own_attendance', actions: ['read'] },
    { resource: 'own_contracts', actions: ['read'] }
  ];

  for (const permission of defaultPermissions) {
    await query(`
      INSERT INTO employee_permissions (id, employee_id, resource, actions)
      VALUES ($1, $2, $3, $4)
    `, [
      uuidv4(),
      employeeId,
      permission.resource,
      JSON.stringify(permission.actions)
    ]);
  }
}
```

### 3. Interface Utilisateur par Workspace

#### 3.1 Navigation par Workspace
```typescript
// components/workspace/workspace-nav.tsx
"use client";

import { useState, useEffect } from "react";
import { useParams } from "next/navigation";
import { Button } from "@/components/ui/button";
import { Badge } from "@/components/ui/badge";
import { 
  Users, 
  FileText, 
  Clock, 
  Briefcase, 
  Settings, 
  BarChart3,
  UserCheck
} from "lucide-react";
import Link from "next/link";

export function WorkspaceNav() {
  const params = useParams();
  const workspaceId = params.id as string;
  const [userPermissions, setUserPermissions] = useState<string[]>([]);

  useEffect(() => {
    loadUserPermissions();
  }, [workspaceId]);

  const loadUserPermissions = async () => {
    try {
      const response = await fetch(`/api/workspaces/${workspaceId}/permissions`);
      const data = await response.json();
      setUserPermissions(data.permissions);
    } catch (error) {
      console.error('Error loading permissions:', error);
    }
  };

  const hasPermission = (resource: string) => {
    return userPermissions.includes(resource);
  };

  const navItems = [
    {
      label: "Dashboard",
      href: `/workspaces/${workspaceId}/dashboard`,
      icon: BarChart3,
      permission: null
    },
    {
      label: "Employees",
      href: `/workspaces/${workspaceId}/employees`,
      icon: Users,
      permission: "employees"
    },
    {
      label: "Attendance",
      href: `/workspaces/${workspaceId}/attendance`,
      icon: Clock,
      permission: "attendance"
    },
    {
      label: "Reports",
      href: `/workspaces/${workspaceId}/reports`,
      icon: FileText,
      permission: "reports"
    },
    {
      label: "Contracts",
      href: `/workspaces/${workspaceId}/contracts`,
      icon: Briefcase,
      permission: "contracts"
    },
    {
      label: "Evaluations",
      href: `/workspaces/${workspaceId}/evaluations`,
      icon: UserCheck,
      permission: "evaluations"
    },
    {
      label: "Settings",
      href: `/workspaces/${workspaceId}/settings`,
      icon: Settings,
      permission: null
    }
  ];

  return (
    <nav className="space-y-2">
      {navItems.map((item) => {
        const Icon = item.icon;
        const isVisible = !item.permission || hasPermission(item.permission);
        
        if (!isVisible) return null;

        return (
          <Button
            key={item.label}
            variant="ghost"
            className="w-full justify-start"
            asChild
          >
            <Link href={item.href}>
              <Icon className="mr-2 h-4 w-4" />
              {item.label}
            </Link>
          </Button>
        );
      })}
    </nav>
  );
}
```

#### 3.2 Page Employés par Workspace
```typescript
// app/workspaces/[id]/employees/page.tsx
import { getEmployees } from "@/lib/employee-actions";
import { EmployeeList } from "@/components/employees/employee-list";
import { WorkspaceNav } from "@/components/workspace/workspace-nav";
import { WorkspaceHeader } from "@/components/workspace/workspace-header";

interface WorkspaceEmployeesPageProps {
  params: {
    id: string;
  };
}

export default async function WorkspaceEmployeesPage({ params }: WorkspaceEmployeesPageProps) {
  const workspaceId = params.id;
  
  // Récupérer les employés du workspace
  const employees = await getEmployees(workspaceId);

  return (
    <div className="flex h-screen">
      {/* Sidebar avec navigation workspace */}
      <div className="w-64 border-r bg-muted/40 p-4">
        <WorkspaceHeader workspaceId={workspaceId} />
        <WorkspaceNav />
      </div>

      {/* Contenu principal */}
      <div className="flex-1 p-6">
        <div className="mb-6">
          <h1 className="text-3xl font-bold">Employees</h1>
          <p className="text-muted-foreground">
            Manage employees in this workspace
          </p>
        </div>

        <EmployeeList 
          employees={employees} 
          workspaceId={workspaceId}
        />
      </div>
    </div>
  );
}
```

#### 3.3 Authentification des Employés
```typescript
// lib/auth/employee-auth.ts
export class EmployeeAuthManager {
  // Authentifier un employé (sans Clerk)
  static async authenticateEmployee(
    employeeNumber: string, 
    workspaceId: string, 
    password?: string
  ): Promise<{ success: boolean; employee?: Employee; token?: string }> {
    try {
      // Vérifier que l'employé existe dans ce workspace
      const result = await query(`
        SELECT * FROM employees 
        WHERE employee_number = $1 AND workspace_id = $2 AND has_employee_access = true
      `, [employeeNumber, workspaceId]);

      if (result.rows.length === 0) {
        return { success: false };
      }

      const employee = result.rows[0];

      // Si mot de passe requis, vérifier
      if (password && employee.employee_password_hash) {
        const isValidPassword = await bcrypt.compare(password, employee.employee_password_hash);
        if (!isValidPassword) {
          return { success: false };
        }
      }

      // Générer un token JWT pour l'employé
      const token = jwt.sign(
        { 
          employeeId: employee.id, 
          workspaceId: employee.workspace_id,
          userType: 'employee'
        },
        process.env.JWT_SECRET!,
        { expiresIn: '8h' }
      );

      // Mettre à jour la dernière connexion
      await query(`
        UPDATE employees 
        SET last_login_at = CURRENT_TIMESTAMP 
        WHERE id = $1
      `, [employee.id]);

      return { success: true, employee, token };
    } catch (error) {
      console.error('Employee authentication error:', error);
      return { success: false };
    }
  }

  // Vérifier le token employé
  static async verifyEmployeeToken(token: string): Promise<{ valid: boolean; employee?: Employee }> {
    try {
      const decoded = jwt.verify(token, process.env.JWT_SECRET!) as any;
      
      if (decoded.userType !== 'employee') {
        return { valid: false };
      }

      const result = await query(`
        SELECT * FROM employees 
        WHERE id = $1 AND workspace_id = $2 AND has_employee_access = true
      `, [decoded.employeeId, decoded.workspaceId]);

      if (result.rows.length === 0) {
        return { valid: false };
      }

      return { valid: true, employee: result.rows[0] };
    } catch (error) {
      return { valid: false };
    }
  }
}
```

#### 3.4 Interface de Connexion Employé
```typescript
// components/auth/employee-login.tsx
"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Button } from "@/components/ui/button";
import { Label } from "@/components/ui/label";
import { useToast } from "@/components/ui/use-toast";
import { EmployeeAuthManager } from "@/lib/auth/employee-auth";

interface EmployeeLoginProps {
  workspaceId: string;
  workspaceName: string;
}

export function EmployeeLogin({ workspaceId, workspaceName }: EmployeeLoginProps) {
  const [employeeNumber, setEmployeeNumber] = useState("");
  const [password, setPassword] = useState("");
  const [loading, setLoading] = useState(false);
  const router = useRouter();
  const { toast } = useToast();

  const handleLogin = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);

    try {
      const result = await EmployeeAuthManager.authenticateEmployee(
        employeeNumber, 
        workspaceId, 
        password
      );

      if (result.success && result.token) {
        // Stocker le token employé
        localStorage.setItem('employeeToken', result.token);
        localStorage.setItem('employeeWorkspace', workspaceId);
        
        toast({
          title: "Login successful",
          description: `Welcome back, ${result.employee?.firstName}!`,
        });

        // Rediriger vers le dashboard employé
        router.push(`/workspaces/${workspaceId}/employee/dashboard`);
      } else {
        toast({
          title: "Login failed",
          description: "Invalid employee number or password",
          variant: "destructive",
        });
      }
    } catch (error) {
      toast({
        title: "Login error",
        description: "An error occurred during login",
        variant: "destructive",
      });
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-muted/40">
      <Card className="w-full max-w-md">
        <CardHeader className="text-center">
          <CardTitle>Employee Login</CardTitle>
          <p className="text-muted-foreground">
            Access your workspace: {workspaceName}
          </p>
        </CardHeader>
        <CardContent>
          <form onSubmit={handleLogin} className="space-y-4">
            <div>
              <Label htmlFor="employeeNumber">Employee Number</Label>
              <Input
                id="employeeNumber"
                value={employeeNumber}
                onChange={(e) => setEmployeeNumber(e.target.value)}
                placeholder="Enter your employee number"
                required
              />
            </div>
            <div>
              <Label htmlFor="password">Password (Optional)</Label>
              <Input
                id="password"
                type="password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                placeholder="Enter your password"
              />
            </div>
            <Button type="submit" className="w-full" disabled={loading}>
              {loading ? "Signing in..." : "Sign In"}
            </Button>
          </form>
        </CardContent>
      </Card>
    </div>
  );
}
```

### 4. Dashboard Employé
```typescript
// app/workspaces/[id]/employee/dashboard/page.tsx
import { EmployeeDashboard } from "@/components/employee/employee-dashboard";
import { EmployeeAuthGuard } from "@/components/auth/employee-auth-guard";

interface EmployeeDashboardPageProps {
  params: {
    id: string;
  };
}

export default function EmployeeDashboardPage({ params }: EmployeeDashboardPageProps) {
  return (
    <EmployeeAuthGuard workspaceId={params.id}>
      <EmployeeDashboard workspaceId={params.id} />
    </EmployeeAuthGuard>
  );
}
```

```typescript
// components/employee/employee-dashboard.tsx
"use client";

import { useState, useEffect } from "react";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs";
import { Badge } from "@/components/ui/badge";
import { Clock, User, FileText, TrendingUp } from "lucide-react";

interface EmployeeDashboardProps {
  workspaceId: string;
}

export function EmployeeDashboard({ workspaceId }: EmployeeDashboardProps) {
  const [employee, setEmployee] = useState<any>(null);
  const [attendanceData, setAttendanceData] = useState<any[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    loadEmployeeData();
  }, [workspaceId]);

  const loadEmployeeData = async () => {
    try {
      setLoading(true);
      
      // Charger les données de l'employé connecté
      const employeeResponse = await fetch(`/api/workspaces/${workspaceId}/employee/profile`);
      const employeeData = await employeeResponse.json();
      setEmployee(employeeData);

      // Charger les données de présence
      const attendanceResponse = await fetch(`/api/workspaces/${workspaceId}/employee/attendance`);
      const attendanceData = await attendanceResponse.json();
      setAttendanceData(attendanceData);
    } catch (error) {
      console.error('Error loading employee data:', error);
    } finally {
      setLoading(false);
    }
  };

  if (loading) {
    return <div className="animate-pulse">Loading...</div>;
  }

  return (
    <div className="space-y-6">
      {/* En-tête employé */}
      <Card>
        <CardContent className="p-6">
          <div className="flex items-center justify-between">
            <div>
              <h1 className="text-2xl font-bold">
                Welcome, {employee?.firstName} {employee?.lastName}
              </h1>
              <p className="text-muted-foreground">
                {employee?.employeeNumber} • {employee?.department}
              </p>
            </div>
            <Badge variant={employee?.status === 'active' ? 'default' : 'secondary'}>
              {employee?.status}
            </Badge>
          </div>
        </CardContent>
      </Card>

      {/* Statistiques rapides */}
      <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
        <Card>
          <CardContent className="p-4">
            <div className="flex items-center gap-2">
              <Clock className="h-4 w-4 text-muted-foreground" />
              <div>
                <p className="text-sm text-muted-foreground">Hours This Week</p>
                <p className="text-2xl font-bold">32.5h</p>
              </div>
            </div>
          </CardContent>
        </Card>

        <Card>
          <CardContent className="p-4">
            <div className="flex items-center gap-2">
              <TrendingUp className="h-4 w-4 text-muted-foreground" />
              <div>
                <p className="text-sm text-muted-foreground">Attendance Rate</p>
                <p className="text-2xl font-bold">95%</p>
              </div>
            </div>
          </CardContent>
        </Card>

        <Card>
          <CardContent className="p-4">
            <div className="flex items-center gap-2">
              <User className="h-4 w-4 text-muted-foreground" />
              <div>
                <p className="text-sm text-muted-foreground">Days Worked</p>
                <p className="text-2xl font-bold">22</p>
              </div>
            </div>
          </CardContent>
        </Card>

        <Card>
          <CardContent className="p-4">
            <div className="flex items-center gap-2">
              <FileText className="h-4 w-4 text-muted-foreground" />
              <div>
                <p className="text-sm text-muted-foreground">Reports</p>
                <p className="text-2xl font-bold">3</p>
              </div>
            </div>
          </CardContent>
        </Card>
      </div>

      {/* Onglets de contenu */}
      <Tabs defaultValue="attendance" className="space-y-4">
        <TabsList>
          <TabsTrigger value="attendance">My Attendance</TabsTrigger>
          <TabsTrigger value="profile">My Profile</TabsTrigger>
          <TabsTrigger value="contracts">My Contracts</TabsTrigger>
        </TabsList>

        <TabsContent value="attendance">
          <Card>
            <CardHeader>
              <CardTitle>My Attendance Records</CardTitle>
            </CardHeader>
            <CardContent>
              {/* Composant d'affichage des pointages de l'employé */}
              <EmployeeAttendanceView attendanceData={attendanceData} />
            </CardContent>
          </Card>
        </TabsContent>

        <TabsContent value="profile">
          <Card>
            <CardHeader>
              <CardTitle>My Profile</CardTitle>
            </CardHeader>
            <CardContent>
              {/* Composant de profil employé en lecture seule */}
              <EmployeeProfileView employee={employee} />
            </CardContent>
          </Card>
        </TabsContent>

        <TabsContent value="contracts">
          <Card>
            <CardHeader>
              <CardTitle>My Contracts</CardTitle>
            </CardHeader>
            <CardContent>
              {/* Composant d'affichage des contrats de l'employé */}
              <EmployeeContractsView employeeId={employee?.id} />
            </CardContent>
          </Card>
        </TabsContent>
      </Tabs>
    </div>
  );
}
```

## 🔐 Sécurité et Isolation des Données

### 1. Middleware de Sécurité
```typescript
// middleware.ts
import { NextRequest, NextResponse } from "next/server";
import { auth } from "@clerk/nextjs/server";
import { EmployeeAuthManager } from "@/lib/auth/employee-auth";

export async function middleware(request: NextRequest) {
  const pathname = request.nextUrl.pathname;
  
  // Routes protégées par workspace
  if (pathname.startsWith('/workspaces/')) {
    const workspaceId = pathname.split('/')[2];
    
    // Vérifier si c'est une route employé
    if (pathname.includes('/employee/')) {
      const token = request.cookies.get('employeeToken')?.value;
      
      if (!token) {
        return NextResponse.redirect(new URL(`/workspaces/${workspaceId}/employee/login`, request.url));
      }

      const verification = await EmployeeAuthManager.verifyEmployeeToken(token);
      if (!verification.valid || verification.employee?.workspace_id !== workspaceId) {
        return NextResponse.redirect(new URL(`/workspaces/${workspaceId}/employee/login`, request.url));
      }
    } else {
      // Route utilisateur système
      const { userId } = await auth();
      if (!userId) {
        return NextResponse.redirect(new URL('/sign-in', request.url));
      }

      // Vérifier l'accès au workspace
      const hasAccess = await WorkspacePermissionManager.canAccessWorkspace(userId, workspaceId);
      if (!hasAccess) {
        return NextResponse.redirect(new URL('/workspaces', request.url));
      }
    }
  }

  return NextResponse.next();
}

export const config = {
  matcher: [
    '/workspaces/:path*',
    '/api/workspaces/:path*'
  ]
};
```

### 2. API Routes Sécurisées
```typescript
// app/api/workspaces/[id]/employees/route.ts
import { NextRequest, NextResponse } from "next/server";
import { auth } from "@clerk/nextjs/server";
import { WorkspacePermissionManager } from "@/lib/permissions/workspace-permissions";

export async function GET(
  request: NextRequest,
  { params }: { params: { id: string } }
) {
  try {
    const { userId } = await auth();
    if (!userId) {
      return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
    }

    const workspaceId = params.id;

    // Vérifier l'accès au workspace
    const hasAccess = await WorkspacePermissionManager.canAccessWorkspace(userId, workspaceId);
    if (!hasAccess) {
      return NextResponse.json({ error: "Access denied to workspace" }, { status: 403 });
    }

    // Vérifier les permissions de lecture
    const canRead = await WorkspacePermissionManager.hasPermission(
      userId, 
      workspaceId, 
      'employees', 
      'read'
    );
    
    if (!canRead) {
      return NextResponse.json({ error: "Insufficient permissions" }, { status: 403 });
    }

    // Récupérer les employés du workspace
    const employees = await getEmployees(workspaceId);
    
    return NextResponse.json(employees);
  } catch (error) {
    console.error("Error fetching employees:", error);
    return NextResponse.json(
      { error: "Internal server error" },
      { status: 500 }
    );
  }
}
```

## 📊 Plan de Migration Intégré

### Phase 1 : Extension de l'Architecture (2 semaines)
1. **Nouvelles tables** d'authentification et permissions
2. **Système de permissions** granulaire par workspace
3. **Authentification hybride** (Clerk + employés)
4. **Middleware de sécurité** pour l'isolation

### Phase 2 : Migration des Données (1 semaine)
1. **Script de migration** des employés existants
2. **Création des permissions** par défaut
3. **Isolation des données** par workspace
4. **Validation** de l'intégrité

### Phase 3 : Interface Employé (3 semaines)
1. **Système de connexion** pour les employés
2. **Dashboard employé** avec permissions limitées
3. **Interface de gestion** pour les utilisateurs système
4. **Navigation par workspace** avec permissions

### Phase 4 : Tests et Sécurité (2 semaines)
1. **Tests de sécurité** et isolation des données
2. **Tests de permissions** et authentification
3. **Tests de performance** avec isolation
4. **Validation utilisateur** avec données réelles

### Phase 5 : Déploiement (2 semaines)
1. **Déploiement progressif** par workspace
2. **Formation** des utilisateurs système et employés
3. **Monitoring** de la sécurité et des performances
4. **Support** et corrections

## 🎯 Bénéfices de l'Architecture Intégrée

### Sécurité Renforcée
- **Isolation totale** des données par workspace
- **Authentification hybride** (système + employés)
- **Permissions granulaire** par ressource et action
- **Audit trail** complet des accès

### Expérience Utilisateur
- **Interface adaptée** selon le type d'utilisateur
- **Navigation intuitive** par workspace
- **Accès sécurisé** aux données personnelles pour les employés
- **Gestion centralisée** pour les utilisateurs système

### Scalabilité
- **Architecture modulaire** et extensible
- **Isolation des données** pour la sécurité
- **Performance optimisée** avec index par workspace
- **Gestion des permissions** flexible

---

**Cette architecture intégrée transforme le système en une plateforme RH complète avec authentification hybride, gestion des permissions par workspace, et isolation totale des données, tout en préservant la sécurité et la scalabilité.**
