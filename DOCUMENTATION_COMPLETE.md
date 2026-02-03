# 📊 Documentation Complète - Traitement des Pointages Excel

## 🎯 Vue d'Ensemble du Projet

**Traitement des Pointages Excel** est une application Next.js moderne conçue pour traiter et analyser les données de pointage des employés à partir de fichiers Excel. L'application offre un système de workspaces collaboratifs, une authentification sécurisée, et des fonctionnalités avancées de traitement de données.

### 🏗️ Architecture Technique

#### Stack Technologique
- **Frontend**: Next.js 15, React 19, TypeScript
- **UI/UX**: Tailwind CSS, Radix UI, Lucide Icons
- **Backend**: Next.js API Routes, Server Actions
- **Base de données**: PostgreSQL (Neon)
- **Authentification**: Clerk
- **Email**: Resend (optionnel)
- **Traitement Excel**: SheetJS (XLSX)

#### Structure du Projet
```
traitement-des-pointages-excel/
├── app/                    # Pages et API routes Next.js
│   ├── admin/             # Interface d'administration
│   ├── api/               # Routes API
│   ├── dashboard/         # Tableau de bord
│   ├── employees/         # Gestion des employés
│   ├── reports/           # Rapports et visualisations
│   ├── sign-in/           # Authentification
│   ├── sign-up/           # Inscription
│   └── workspaces/        # Espaces de travail collaboratifs
├── components/            # Composants React réutilisables
│   ├── ui/                # Composants UI de base (Radix)
│   ├── employee/          # Composants spécifiques employés
│   ├── employees/         # Gestion des employés
│   └── rh/                # Ressources humaines
├── lib/                   # Logique métier et utilitaires
│   ├── actions.ts         # Actions serveur principales
│   ├── workspace-actions.ts # Actions workspaces
│   ├── email-service.ts   # Service d'email
│   ├── postgres-*.ts      # Configuration et accès BDD
│   └── types.ts           # Définitions TypeScript
├── hooks/                 # Hooks React personnalisés
├── scripts/               # Scripts d'installation et test
└── public/               # Assets statiques
```

## 🗄️ Architecture de Base de Données

### Configuration PostgreSQL
Le projet utilise PostgreSQL avec Neon comme fournisseur cloud. La configuration se trouve dans `lib/postgres-config.ts` :

```typescript
// Configuration de connexion
const DATABASE_URL = process.env.DATABASE_URL || 'postgresql://...';

// Pool de connexions avec SSL
const pool = new Pool({
  connectionString: DATABASE_URL,
  ssl: { rejectUnauthorized: false },
  max: 20,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});
```

### Tables Principales

#### 1. Tables de Rapports
```sql
-- Rapports principaux
CREATE TABLE reports (
  id VARCHAR(255) PRIMARY KEY,
  file_name VARCHAR(255) NOT NULL,
  upload_date TIMESTAMP NOT NULL,
  date_range_start VARCHAR(50) NOT NULL,
  date_range_end VARCHAR(50) NOT NULL,
  user_id VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Employés par rapport
CREATE TABLE employees (
  id VARCHAR(255) NOT NULL,
  report_id VARCHAR(255) NOT NULL,
  first_name VARCHAR(255) NOT NULL,
  department VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id, report_id),
  FOREIGN KEY (report_id) REFERENCES reports(id) ON DELETE CASCADE
);

-- Enregistrements de pointage bruts
CREATE TABLE attendance_records (
  id SERIAL PRIMARY KEY,
  report_id VARCHAR(255) NOT NULL,
  employee_id VARCHAR(255) NOT NULL,
  first_name VARCHAR(255) NOT NULL,
  department VARCHAR(255) NOT NULL,
  date VARCHAR(50) NOT NULL,
  time VARCHAR(50) NOT NULL,
  timestamp VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (report_id) REFERENCES reports(id) ON DELETE CASCADE
);

-- Enregistrements traités (arrivée/départ/durée)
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
  others_punch TEXT NOT NULL, -- JSON array
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (report_id) REFERENCES reports(id) ON DELETE CASCADE
);
```

#### 2. Tables de Workspaces
```sql
-- Espaces de travail
CREATE TABLE workspaces (
  id VARCHAR(255) PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  owner_id VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Membres des workspaces
CREATE TABLE workspace_members (
  id VARCHAR(255) PRIMARY KEY,
  workspace_id VARCHAR(255) NOT NULL,
  user_id VARCHAR(255) NOT NULL,
  role VARCHAR(50) NOT NULL DEFAULT 'viewer',
  added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
  UNIQUE(workspace_id, user_id)
);

-- Invitations aux workspaces
CREATE TABLE workspace_invitations (
  id VARCHAR(255) PRIMARY KEY,
  workspace_id VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL,
  token VARCHAR(255) NOT NULL UNIQUE,
  status VARCHAR(50) NOT NULL DEFAULT 'pending',
  role VARCHAR(50) NOT NULL DEFAULT 'viewer',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP NOT NULL,
  FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE
);

-- Association rapports-workspaces
CREATE TABLE workspace_reports (
  workspace_id VARCHAR(255) NOT NULL,
  report_id VARCHAR(255) NOT NULL,
  added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (workspace_id, report_id),
  FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
  FOREIGN KEY (report_id) REFERENCES reports(id) ON DELETE CASCADE
);
```

### Index de Performance
Le système inclut des index optimisés pour les requêtes fréquentes :
- Index sur `user_id` pour les rapports
- Index sur `workspace_id` pour les membres
- Index sur `token` pour les invitations
- Index sur `date` pour les enregistrements

## 🔧 Logique Métier

### 1. Traitement des Fichiers Excel (`lib/actions.ts`)

#### Parsing Excel
```typescript
function parseExcelData(data: any[][]): AttendanceRecord[] {
  // Recherche de la ligne d'en-tête
  const headerRowIndex = data.findIndex(
    (row) => row.some((cell) => cell === "Employee ID" || cell === "EmployeeID")
  );
  
  // Extraction des colonnes requises
  const idIndex = headers.findIndex(h => h === "Employee ID");
  const nameIndex = headers.findIndex(h => h === "First Name");
  const deptIndex = headers.findIndex(h => h === "Department");
  const dateIndex = headers.findIndex(h => h === "Date");
  const timeIndex = headers.findIndex(h => h === "Time");
}
```

#### Traitement des Pointages
Le système gère plusieurs scénarios complexes :

1. **Pointages simples** : Arrivée et départ le même jour
2. **Quarts de nuit** : Pointage avant 8h (début de quart de nuit)
3. **Quarts de soirée** : Pointage après 18h (fin de quart de soirée)
4. **Pointages multiples** : Plusieurs pointages par jour

```typescript
function processAttendanceRecords(records: AttendanceRecord[]): ProcessedRecord[] {
  // Groupement par employé et date
  const recordsByEmployeeAndDate = new Map<string, AttendanceRecord[]>();
  
  // Traitement spécial pour les quarts de nuit
  if (isArrivalIsEarly && firstRecord?.department === "OPERATION") {
    // Logique de détection du quart de nuit
    const yesterdayRecord = recordsByEmployeeAndDate.get(`${idEmployee}-${dateMinusOne}`);
    if (yesterdayRecord && isYesterdayIsLate) {
      // Traitement du quart de nuit
    }
  }
  
  // Traitement spécial pour les quarts de soirée
  if (isEveningShift && firstRecord?.department === "OPERATION") {
    // Recherche du pointage du lendemain avant 10h
    const nextRecord = recordsByEmployeeAndDate.get(`${idEmployee}-${datePlusOne}`);
    if (nextRecord && firstLowThant8h) {
      lastRecord = firstLowThant8h;
    }
  }
}
```

### 2. Système de Workspaces (`lib/workspace-actions.ts`)

#### Création et Gestion
```typescript
export async function createWorkspace(name: string) {
  const user = await currentUser();
  const workspace = await createWorkspaceCore(name, user.id);
  
  // Envoi d'email de bienvenue
  await sendWorkspaceCreatedEmail(
    user.primaryEmailAddress?.emailAddress || "",
    user.firstName || user.username || "Utilisateur",
    workspace.name
  );
  
  return workspace;
}
```

#### Invitations et Collaboration
```typescript
export async function inviteToWorkspace(
  workspaceId: string,
  email: string,
  role: "editor" | "viewer" = "viewer"
) {
  const invitation = await inviteToWorkspaceCore(workspaceId, email, role);
  
  // Envoi d'email d'invitation
  await sendWorkspaceInvitation(
    invitation,
    workspace.name,
    user.firstName || user.username || "Un collègue"
  );
}
```

### 3. Service d'Email (`lib/email-service.ts`)

#### Configuration Flexible
Le service supporte deux modes :
- **Mode Mock** : Pour le développement (logs console)
- **Mode Resend** : Pour la production (emails réels)

```typescript
async function sendEmail(options: EmailOptions) {
  if (process.env.RESEND_API_KEY) {
    // Utilisation de Resend en production
    const { Resend } = await import('resend');
    const resend = new Resend(process.env.RESEND_API_KEY);
    // ... envoi via Resend
  } else {
    // Mode mock pour le développement
    return sendEmailMock(options);
  }
}
```

#### Templates HTML Responsive
```typescript
const emailHtml = `
  <!DOCTYPE html>
  <html>
    <head>
      <meta charset="utf-8">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <title>Invitation à rejoindre un espace de travail</title>
      <style>
        body { font-family: Arial, sans-serif; line-height: 1.6; color: #333; }
        .container { max-width: 600px; margin: 0 auto; padding: 20px; }
        .button { 
          display: inline-block; 
          background: #007bff; 
          color: white; 
          padding: 12px 24px; 
          text-decoration: none; 
          border-radius: 6px; 
        }
      </style>
    </head>
    <body>
      <div class="container">
        <h1>Invitation à rejoindre un espace de travail</h1>
        <p><strong>${inviterName}</strong> vous invite à rejoindre l'espace de travail <strong>"${workspaceName}"</strong>.</p>
        <a href="${inviteUrl}" class="button">Accepter l'invitation</a>
      </div>
    </body>
  </html>
`;
```

## 🎨 Interface Utilisateur

### 1. Composants Principaux

#### Upload Component (`components/upload.tsx`)
```typescript
export function Upload() {
  const [file, setFile] = useState<File | null>(null);
  const [selectedWorkspaceId, setSelectedWorkspaceId] = useState<string | null>(null);
  
  const handleSubmit = async (e: React.FormEvent) => {
    // Validation du fichier
    if (!file.name.endsWith(".xlsx")) {
      toast({ title: "Invalid file format", variant: "destructive" });
      return;
    }
    
    // Upload avec workspace
    const formData = new FormData();
    formData.append("file", file);
    
    let result;
    if (selectedWorkspaceId) {
      result = await uploadFileToWorkspace(formData, selectedWorkspaceId);
    } else {
      result = await uploadFile(formData);
    }
  };
}
```

#### Workspace Selector (`components/workspace-selector.tsx`)
```typescript
export function WorkspaceSelector({ selectedWorkspaceId, onWorkspaceChange }) {
  const [workspaces, setWorkspaces] = useState<Workspace[]>([]);
  const [isCreating, setIsCreating] = useState(false);
  
  const handleCreateWorkspace = async () => {
    const workspace = await createWorkspace(newWorkspaceName);
    setWorkspaces([...workspaces, workspace]);
    onWorkspaceChange(workspace.id);
  };
}
```

### 2. Pages Principales

#### Dashboard (`app/dashboard/page.tsx`)
```typescript
export default async function DashboardPage() {
  const reports = await getReports();
  const allRecords = reports.flatMap((report) => report.processedRecords);
  
  return (
    <div className="container py-10">
      <DashboardHeader />
      <DashboardStats records={allRecords} />
      <DashboardCharts records={allRecords} />
    </div>
  );
}
```

#### Workspaces (`app/workspaces/page.tsx`)
```typescript
export default function WorkspacesPage() {
  const [workspaces, setWorkspaces] = useState<Workspace[]>([]);
  const [newWorkspaceName, setNewWorkspaceName] = useState("");
  
  const handleCreateWorkspace = async () => {
    const workspace = await createWorkspace(newWorkspaceName);
    setWorkspaces([...workspaces, workspace]);
  };
}
```

## 🔌 API Routes

### 1. Workspaces API (`app/api/workspaces/route.ts`)
```typescript
export async function GET() {
  const user = await currentUser();
  if (!user) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  
  const workspaces = await getUserWorkspaces();
  return NextResponse.json(workspaces);
}

export async function POST(request: NextRequest) {
  const user = await currentUser();
  if (!user) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  
  const { name } = await request.json();
  const workspace = await createWorkspace(name);
  return NextResponse.json(workspace);
}
```

### 2. Invitations API (`app/api/workspaces/[id]/invite/route.ts`)
```typescript
export async function POST(request: NextRequest, { params }: { params: { id: string } }) {
  const { userId } = await auth();
  if (!userId) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  
  const { email } = await request.json();
  const invitation = await inviteToWorkspace(params.id, email);
  return NextResponse.json(invitation);
}
```

## 🔐 Authentification et Sécurité

### Configuration Clerk
```typescript
// app/layout.tsx
export default function RootLayout({ children }) {
  return (
    <ClerkProvider>
      <html lang="en" suppressHydrationWarning>
        <body className={inter.className}>
          <ThemeProvider attribute="class" defaultTheme="system" enableSystem>
            <div className="relative flex min-h-screen flex-col justify-center items-center">
              <Header />
              <div className="flex-1">{children}</div>
              <Footer />
            </div>
            <Toaster />
          </ThemeProvider>
        </body>
      </html>
    </ClerkProvider>
  );
}
```

### Contrôle d'Accès
```typescript
// Vérification d'authentification dans les actions
export async function uploadFile(formData: FormData, workspaceId?: string) {
  const { userId } = await auth();
  if (!userId) {
    return { success: false, error: "User not authenticated" };
  }
  // ... traitement du fichier
}

// Vérification d'accès aux rapports
export async function getReport(id: string) {
  const { userId } = await auth();
  if (!userId) throw new Error("User not authenticated");
  
  // Vérification de propriété ou d'accès via workspace
  let report = await getReportFromDb(id, userId);
  if (!report) {
    const hasAccess = await canUserAccessReport(id);
    if (hasAccess) {
      report = await getReportFromDbByWorkspace(id, userId);
    }
  }
  return report;
}
```

## 📊 Fonctionnalités Avancées

### 1. Calcul des Durées de Travail
Le système gère plusieurs types de quarts de travail :

```typescript
// lib/shift-utils.ts
export function calculateDuration(
  arrivalTime: string,
  departureTime: string,
  isEveningShift: boolean
): string {
  if (arrivalTime === "-" || departureTime === "-") {
    return "Incomplete";
  }
  
  // Calcul de la durée en tenant compte des quarts de nuit
  const arrival = new Date(`1970-01-01 ${arrivalTime}`);
  let departure = new Date(`1970-01-01 ${departureTime}`);
  
  if (isEveningShift) {
    // Ajouter 24h pour les quarts de soirée
    departure = new Date(departure.getTime() + 24 * 60 * 60 * 1000);
  }
  
  const diffMs = departure.getTime() - arrival.getTime();
  const hours = Math.floor(diffMs / (1000 * 60 * 60));
  const minutes = Math.floor((diffMs % (1000 * 60 * 60)) / (1000 * 60));
  
  return `${hours}h ${minutes}m`;
}
```

### 2. Gestion des Erreurs
```typescript
// Gestion d'erreurs gracieuse dans les actions
export async function uploadFile(formData: FormData, workspaceId?: string) {
  try {
    // ... traitement du fichier
  } catch (error) {
    console.error("Error processing file:", error);
    
    let errorMessage = "An unknown error occurred";
    if (error instanceof Error) {
      if (error.message.includes("database")) {
        errorMessage = "Database error: Unable to save the report.";
      } else if (error.message.includes("XLSX")) {
        errorMessage = "File format error: Please ensure you're uploading a valid XLSX file.";
      } else if (error.message.includes("memory")) {
        errorMessage = "Memory error: The file might be too large.";
      }
    }
    
    return { success: false, error: errorMessage };
  }
}
```

### 3. Optimisations de Performance
```typescript
// Index de base de données pour les requêtes fréquentes
const indexes = [
  `CREATE INDEX IF NOT EXISTS idx_reports_user_id ON ${TABLES.REPORTS}(user_id);`,
  `CREATE INDEX IF NOT EXISTS idx_reports_upload_date ON ${TABLES.REPORTS}(upload_date DESC);`,
  `CREATE INDEX IF NOT EXISTS idx_attendance_employee_id ON ${TABLES.ATTENDANCE_RECORDS}(employee_id);`,
  `CREATE INDEX IF NOT EXISTS idx_workspace_members_user_id ON ${TABLES.WORKSPACE_MEMBERS}(user_id);`,
];

// Requêtes optimisées avec jointures
export async function getAllAccessibleReports(userId: string) {
  const result = await query(`
    SELECT DISTINCT r.*, 'owner' as access_type FROM ${TABLES.REPORTS} r
    WHERE r.user_id = $1
    
    UNION
    
    SELECT DISTINCT r.*, 'workspace' as access_type FROM ${TABLES.REPORTS} r
    INNER JOIN workspace_reports wr ON r.id = wr.report_id
    INNER JOIN workspace_members wm ON wr.workspace_id = wm.workspace_id
    WHERE wm.user_id = $1 AND r.user_id != $1
    
    ORDER BY upload_date DESC
  `, [userId]);
}
```

## 🚀 Déploiement et Configuration

### Variables d'Environnement Requises
```env
# Base de données PostgreSQL
DATABASE_URL=postgresql://user:password@host:port/database

# Authentification Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...

# Application
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Email (optionnel)
RESEND_API_KEY=re_...
RESEND_FROM_EMAIL=App <noreply@yourdomain.com>
```

### Scripts d'Installation
```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "setup-resend": "node scripts/setup-resend.js",
    "test-resend": "node scripts/test-resend.js"
  }
}
```

### Configuration Resend (Optionnel)
```bash
# Installation automatique
npm run setup-resend

# Test de la configuration
npm run test-resend
```

## 📈 Monitoring et Logs

### Logs Détaillés
```typescript
// Logs de succès
console.log(`✅ Report ${reportId} saved successfully in workspace ${workspaceName}`);
console.log(`✅ Invitation email sent to ${invitation.email} for workspace ${workspaceName}`);

// Logs d'erreur
console.error('❌ Error processing file:', error);
console.error('❌ Failed to send invitation email:', error);

// Logs de debug
console.log(`Processing file: ${file.name}, size: ${file.size} bytes`);
console.log(`${attendanceRecords.length} attendance records parsed`);
```

### Métriques Importantes
- Taux de succès des uploads
- Temps de traitement des fichiers
- Taux de délivrance des emails
- Utilisation des workspaces
- Performance des requêtes de base de données

## 🔄 Flux Utilisateur

### 1. Nouvel Utilisateur
1. **Inscription** → Authentification Clerk
2. **Premier upload** → Création automatique d'un workspace par défaut
3. **Email de bienvenue** → Confirmation de création d'espace
4. **Upload du rapport** → Sauvegarde dans le workspace

### 2. Utilisateur Existant
1. **Sélection du workspace** → Liste des espaces disponibles
2. **Création optionnelle** → Nouveau workspace via dialog
3. **Upload ciblé** → Rapport ajouté à l'espace sélectionné

### 3. Collaboration
1. **Invitation par email** → Template HTML professionnel
2. **Lien d'activation** → Redirection vers page d'invitations
3. **Acceptation/Refus** → Interface de gestion des invitations

## 🛠️ Développement

### Structure des Composants
```
components/
├── ui/                    # Composants UI de base (Radix)
│   ├── button.tsx
│   ├── card.tsx
│   ├── dialog.tsx
│   └── ...
├── upload.tsx             # Composant d'upload principal
├── workspace-selector.tsx # Sélecteur de workspace
├── dashboard-*.tsx        # Composants du dashboard
├── report-*.tsx           # Composants de rapports
└── employee/              # Composants spécifiques employés
```

### Hooks Personnalisés
```typescript
// hooks/use-mobile.tsx
export function useMobile() {
  const [isMobile, setIsMobile] = useState(false);
  // ... logique de détection mobile
}

// hooks/use-toast.ts
export function useToast() {
  // ... logique de notifications
}
```

### Types TypeScript
```typescript
// lib/types.ts
export interface Employee {
  id: string;
  firstName: string;
  department: string;
}

export interface AttendanceRecord {
  employeeId: string;
  firstName: string;
  department: string;
  date: string;
  time: string;
  timestamp: string;
}

export interface ProcessedRecord {
  employeeId: string;
  firstName: string;
  department: string;
  date: string;
  arrivalTime: string;
  departureTime: string;
  duration: string;
  punchCount: number;
  othersPunch: string[];
}
```

## 🎯 Prochaines Fonctionnalités

### Court Terme
- **Notifications temps réel** : WebSockets pour les updates
- **Templates de rapports** : Modèles prédéfinis
- **Statistiques avancées** : Analytics et graphiques

### Long Terme
- **API publique** : Intégration avec systèmes externes
- **Mobile app** : Application React Native
- **Intelligence artificielle** : Détection automatique d'anomalies
- **Intégrations** : Slack, Teams, Google Workspace

## 📚 Documentation Supplémentaire

### Guides Spécialisés
- **[Guide Workspaces](WORKSPACE_INTEGRATION.md)** : Intégration complète des espaces de travail
- **[Installation Resend](QUICK_START_RESEND.md)** : Configuration des emails
- **[Résumé Technique](IMPLEMENTATION_SUMMARY.md)** : Détails d'implémentation
- **[Migration MongoDB](MONGODB_MIGRATION.md)** : Migration depuis MongoDB
- **[Migration PostgreSQL](POSTGRESQL_MIGRATION.md)** : Migration vers PostgreSQL

### Scripts Utiles
```bash
# Développement
npm run dev

# Build de production
npm run build

# Configuration email
npm run setup-resend
npm run test-resend

# Linting
npm run lint
```

---

**Cette documentation couvre l'ensemble du projet, de l'architecture technique aux fonctionnalités utilisateur, en passant par la configuration et le déploiement. Le système est conçu pour être robuste, scalable et facilement maintenable.**
