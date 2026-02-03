# 🚀 Architecture SaaS Moderne - Plateforme de Gestion des Employés

## 🎯 Vision de la Plateforme SaaS

### **Concept : Plateforme Multi-Tenant Moderne**
Transformer le système en une **plateforme SaaS professionnelle** où :
- **Propriétaires d'entreprise** peuvent créer et gérer leur espace
- **Managers RH** gèrent les employés et les opérations quotidiennes
- **Employés** accèdent à leurs informations personnelles
- **Interface moderne** type Notion, Linear, ou Stripe Dashboard
- **Multi-tenant** avec isolation complète des données

---

## 🏗️ Nouvelle Structure du Projet

### **1. Architecture des Dossiers**

```
traitement-des-pointages-excel/
├── app/
│   ├── (auth)/                           # Groupe de routes d'authentification
│   │   ├── sign-in/
│   │   │   └── [[...sign-in]]/
│   │   │       └── page.tsx
│   │   ├── sign-up/
│   │   │   └── [[...sign-up]]/
│   │   │       └── page.tsx
│   │   └── layout.tsx                    # Layout auth minimaliste
│   │
│   ├── (marketing)/                      # Routes publiques/marketing
│   │   ├── page.tsx                      # Landing page moderne
│   │   ├── pricing/
│   │   │   └── page.tsx                  # Page de tarification
│   │   ├── features/
│   │   │   └── page.tsx                  # Page des fonctionnalités
│   │   ├── about/
│   │   │   └── page.tsx                  # À propos
│   │   └── layout.tsx                    # Layout marketing avec header/footer
│   │
│   ├── (dashboard)/                      # Dashboard principal protégé
│   │   ├── dashboard/
│   │   │   └── page.tsx                  # Dashboard d'accueil
│   │   ├── onboarding/
│   │   │   └── page.tsx                  # Onboarding nouvel utilisateur
│   │   └── layout.tsx                    # Layout dashboard moderne
│   │
│   ├── (workspace)/                      # Routes workspace (multi-tenant)
│   │   ├── [workspaceId]/
│   │   │   ├── overview/
│   │   │   │   └── page.tsx             # Vue d'ensemble du workspace
│   │   │   ├── employees/
│   │   │   │   ├── page.tsx             # Liste des employés
│   │   │   │   ├── new/
│   │   │   │   │   └── page.tsx         # Ajouter un employé
│   │   │   │   └── [id]/
│   │   │   │       ├── page.tsx         # Profil employé
│   │   │   │       └── edit/
│   │   │   │           └── page.tsx     # Éditer employé
│   │   │   ├── attendance/
│   │   │   │   ├── page.tsx             # Gestion des pointages
│   │   │   │   ├── calendar/
│   │   │   │   │   └── page.tsx         # Vue calendrier
│   │   │   │   └── reports/
│   │   │   │       └── page.tsx         # Rapports de présence
│   │   │   ├── payroll/
│   │   │   │   ├── page.tsx             # Gestion de la paie
│   │   │   │   └── [id]/
│   │   │   │       └── page.tsx         # Détail paie
│   │   │   ├── time-off/
│   │   │   │   ├── page.tsx             # Gestion des congés
│   │   │   │   └── requests/
│   │   │   │       └── page.tsx         # Demandes de congés
│   │   │   ├── performance/
│   │   │   │   ├── page.tsx             # Gestion de performance
│   │   │   │   ├── reviews/
│   │   │   │   │   └── page.tsx         # Évaluations
│   │   │   │   └── goals/
│   │   │   │       └── page.tsx         # Objectifs
│   │   │   ├── documents/
│   │   │   │   ├── page.tsx             # Gestion documentaire
│   │   │   │   └── [id]/
│   │   │   │       └── page.tsx         # Détail document
│   │   │   ├── analytics/
│   │   │   │   └── page.tsx             # Analytics avancées
│   │   │   ├── settings/
│   │   │   │   ├── page.tsx             # Paramètres généraux
│   │   │   │   ├── team/
│   │   │   │   │   └── page.tsx         # Gestion de l'équipe
│   │   │   │   ├── billing/
│   │   │   │   │   └── page.tsx         # Facturation
│   │   │   │   ├── integrations/
│   │   │   │   │   └── page.tsx         # Intégrations
│   │   │   │   └── security/
│   │   │   │       └── page.tsx         # Sécurité
│   │   │   └── layout.tsx               # Layout workspace avec sidebar
│   │   └── layout.tsx                   # Layout racine workspace
│   │
│   ├── (employee)/                       # Espace employé
│   │   ├── employee/
│   │   │   ├── [workspaceId]/
│   │   │   │   ├── login/
│   │   │   │   │   └── page.tsx         # Login employé
│   │   │   │   ├── dashboard/
│   │   │   │   │   └── page.tsx         # Dashboard employé
│   │   │   │   ├── profile/
│   │   │   │   │   └── page.tsx         # Profil employé
│   │   │   │   ├── attendance/
│   │   │   │   │   └── page.tsx         # Pointages employé
│   │   │   │   ├── payslips/
│   │   │   │   │   └── page.tsx         # Fiches de paie
│   │   │   │   ├── time-off/
│   │   │   │   │   └── page.tsx         # Congés employé
│   │   │   │   └── documents/
│   │   │   │       └── page.tsx         # Documents employé
│   │   │   └── layout.tsx               # Layout employé simplifié
│   │   └── layout.tsx
│   │
│   ├── (admin)/                          # Administration plateforme
│   │   ├── admin/
│   │   │   ├── page.tsx                 # Dashboard admin
│   │   │   ├── workspaces/
│   │   │   │   └── page.tsx             # Gestion workspaces
│   │   │   ├── users/
│   │   │   │   └── page.tsx             # Gestion utilisateurs
│   │   │   ├── analytics/
│   │   │   │   └── page.tsx             # Analytics plateforme
│   │   │   └── settings/
│   │   │       └── page.tsx             # Paramètres plateforme
│   │   └── layout.tsx
│   │
│   └── api/                              # API Routes
│       ├── auth/
│       │   └── [...nextauth]/
│       │       └── route.ts
│       ├── workspaces/
│       │   ├── route.ts                  # CRUD workspaces
│       │   └── [id]/
│       │       ├── employees/
│       │       │   └── route.ts
│       │       ├── attendance/
│       │       │   └── route.ts
│       │       ├── analytics/
│       │       │   └── route.ts
│       │       └── settings/
│       │           └── route.ts
│       ├── employee/
│       │   └── [workspaceId]/
│       │       └── auth/
│       │           └── route.ts
│       └── webhooks/
│           ├── stripe/
│           │   └── route.ts
│           └── clerk/
│               └── route.ts
│
├── components/
│   ├── layout/                           # Composants de layout
│   │   ├── app-sidebar.tsx              # Sidebar moderne
│   │   ├── workspace-switcher.tsx       # Switcher de workspace
│   │   ├── user-nav.tsx                 # Navigation utilisateur
│   │   ├── command-menu.tsx             # Menu de commandes (Cmd+K)
│   │   ├── breadcrumb-nav.tsx           # Fil d'Ariane
│   │   └── mobile-nav.tsx               # Navigation mobile
│   │
│   ├── dashboard/                        # Composants dashboard
│   │   ├── stats-cards.tsx              # Cartes de statistiques
│   │   ├── recent-activity.tsx          # Activité récente
│   │   ├── quick-actions.tsx            # Actions rapides
│   │   ├── charts/
│   │   │   ├── attendance-chart.tsx
│   │   │   ├── performance-chart.tsx
│   │   │   └── analytics-chart.tsx
│   │   └── widgets/
│   │       ├── employee-widget.tsx
│   │       ├── attendance-widget.tsx
│   │       └── alert-widget.tsx
│   │
│   ├── employees/                        # Composants employés
│   │   ├── employee-table.tsx           # Table moderne avec tri/filtre
│   │   ├── employee-card.tsx            # Carte employé
│   │   ├── employee-form.tsx            # Formulaire CRUD
│   │   ├── employee-profile-header.tsx  # En-tête profil
│   │   ├── employee-quick-stats.tsx     # Statistiques rapides
│   │   ├── employee-timeline.tsx        # Timeline d'activité
│   │   └── bulk-actions.tsx             # Actions en masse
│   │
│   ├── attendance/                       # Composants pointages
│   │   ├── attendance-calendar.tsx      # Calendrier de présence
│   │   ├── clock-in-out.tsx            # Pointage en temps réel
│   │   ├── attendance-stats.tsx         # Statistiques de présence
│   │   ├── time-tracker.tsx            # Suivi du temps
│   │   └── schedule-builder.tsx         # Constructeur d'horaires
│   │
│   ├── performance/                      # Composants performance
│   │   ├── review-form.tsx              # Formulaire d'évaluation
│   │   ├── goal-tracker.tsx            # Suivi d'objectifs
│   │   ├── performance-graph.tsx        # Graphiques de performance
│   │   └── feedback-widget.tsx          # Widget de feedback
│   │
│   ├── payroll/                          # Composants paie
│   │   ├── payroll-calculator.tsx       # Calculateur de paie
│   │   ├── payslip-generator.tsx        # Générateur de fiches
│   │   └── salary-breakdown.tsx         # Détail du salaire
│   │
│   ├── settings/                         # Composants paramètres
│   │   ├── workspace-settings.tsx       # Paramètres workspace
│   │   ├── team-management.tsx          # Gestion d'équipe
│   │   ├── billing-settings.tsx         # Paramètres facturation
│   │   ├── integration-cards.tsx        # Cartes d'intégration
│   │   └── security-settings.tsx        # Paramètres de sécurité
│   │
│   ├── marketing/                        # Composants marketing
│   │   ├── hero-section.tsx             # Section héro moderne
│   │   ├── feature-grid.tsx             # Grille de fonctionnalités
│   │   ├── pricing-cards.tsx            # Cartes de tarification
│   │   ├── testimonials.tsx             # Témoignages
│   │   ├── cta-section.tsx              # Call-to-action
│   │   └── footer-marketing.tsx         # Footer marketing
│   │
│   ├── onboarding/                       # Composants onboarding
│   │   ├── welcome-wizard.tsx           # Assistant de bienvenue
│   │   ├── workspace-setup.tsx          # Configuration workspace
│   │   ├── team-invitation.tsx          # Invitation d'équipe
│   │   └── getting-started.tsx          # Guide de démarrage
│   │
│   └── ui/                               # Composants UI de base
│       ├── data-table/                   # Table de données avancée
│       │   ├── data-table.tsx
│       │   ├── data-table-pagination.tsx
│       │   ├── data-table-toolbar.tsx
│       │   └── data-table-column-header.tsx
│       ├── command-palette.tsx          # Palette de commandes
│       ├── empty-state.tsx              # État vide élégant
│       ├── loading-skeleton.tsx         # Skeleton loader
│       ├── stat-card.tsx                # Carte de statistique
│       └── ... (autres composants UI)
│
├── lib/
│   ├── auth/                             # Authentification
│   │   ├── clerk-provider.tsx           # Provider Clerk
│   │   ├── employee-auth.ts             # Auth employé
│   │   ├── permissions.ts               # Système de permissions
│   │   └── session.ts                   # Gestion des sessions
│   │
│   ├── api/                              # Clients API
│   │   ├── workspace-client.ts          # Client API workspace
│   │   ├── employee-client.ts           # Client API employé
│   │   ├── attendance-client.ts         # Client API pointages
│   │   └── analytics-client.ts          # Client API analytics
│   │
│   ├── db/                               # Base de données
│   │   ├── postgres/
│   │   │   ├── client.ts                # Client PostgreSQL
│   │   │   ├── migrations/              # Migrations
│   │   │   └── queries/                 # Requêtes SQL
│   │   ├── schema/
│   │   │   ├── workspace.ts             # Schéma workspace
│   │   │   ├── employee.ts              # Schéma employé
│   │   │   ├── attendance.ts            # Schéma pointages
│   │   │   └── subscription.ts          # Schéma abonnements
│   │   └── repositories/                # Pattern Repository
│   │       ├── workspace-repo.ts
│   │       ├── employee-repo.ts
│   │       └── attendance-repo.ts
│   │
│   ├── services/                         # Services métier
│   │   ├── workspace-service.ts         # Service workspace
│   │   ├── employee-service.ts          # Service employé
│   │   ├── attendance-service.ts        # Service pointages
│   │   ├── payroll-service.ts           # Service paie
│   │   ├── notification-service.ts      # Service notifications
│   │   └── analytics-service.ts         # Service analytics
│   │
│   ├── integrations/                     # Intégrations externes
│   │   ├── stripe/                      # Stripe (paiements)
│   │   │   ├── client.ts
│   │   │   └── webhooks.ts
│   │   ├── resend/                      # Resend (emails)
│   │   │   ├── client.ts
│   │   │   └── templates/
│   │   ├── slack/                       # Slack (notifications)
│   │   │   └── client.ts
│   │   └── google/                      # Google Workspace
│   │       └── calendar.ts
│   │
│   ├── hooks/                            # Hooks personnalisés
│   │   ├── use-workspace.ts             # Hook workspace
│   │   ├── use-employee.ts              # Hook employé
│   │   ├── use-attendance.ts            # Hook pointages
│   │   ├── use-permissions.ts           # Hook permissions
│   │   ├── use-command-menu.ts          # Hook menu commandes
│   │   └── use-realtime.ts              # Hook temps réel
│   │
│   ├── utils/                            # Utilitaires
│   │   ├── date.ts                      # Utilitaires de date
│   │   ├── format.ts                    # Formatage
│   │   ├── validation.ts                # Validation
│   │   ├── export.ts                    # Export de données
│   │   └── calculations.ts              # Calculs métier
│   │
│   └── types/                            # Types TypeScript
│       ├── workspace.ts
│       ├── employee.ts
│       ├── attendance.ts
│       ├── subscription.ts
│       └── api.ts
│
├── config/
│   ├── site.ts                           # Configuration du site
│   ├── nav.ts                            # Configuration navigation
│   ├── subscriptions.ts                  # Plans d'abonnement
│   └── features.ts                       # Feature flags
│
├── middleware.ts                         # Middleware Next.js
├── next.config.js                        # Configuration Next.js
├── tailwind.config.js                    # Configuration Tailwind
└── tsconfig.json                         # Configuration TypeScript
```

---

## 🎨 Design System Moderne

### **1. Palette de Couleurs**

```typescript
// config/colors.ts
export const colors = {
  // Couleurs primaires (Bleu moderne)
  primary: {
    50: '#eff6ff',
    100: '#dbeafe',
    200: '#bfdbfe',
    300: '#93c5fd',
    400: '#60a5fa',
    500: '#3b82f6',  // Couleur principale
    600: '#2563eb',
    700: '#1d4ed8',
    800: '#1e40af',
    900: '#1e3a8a',
  },
  
  // Couleurs secondaires (Violet)
  secondary: {
    50: '#faf5ff',
    100: '#f3e8ff',
    200: '#e9d5ff',
    300: '#d8b4fe',
    400: '#c084fc',
    500: '#a855f7',
    600: '#9333ea',
    700: '#7e22ce',
    800: '#6b21a8',
    900: '#581c87',
  },
  
  // États
  success: '#10b981',
  warning: '#f59e0b',
  error: '#ef4444',
  info: '#3b82f6',
  
  // Neutres
  gray: {
    50: '#f9fafb',
    100: '#f3f4f6',
    200: '#e5e7eb',
    300: '#d1d5db',
    400: '#9ca3af',
    500: '#6b7280',
    600: '#4b5563',
    700: '#374151',
    800: '#1f2937',
    900: '#111827',
  }
};
```

### **2. Composants UI Modernes**

```typescript
// components/ui/stat-card.tsx
export function StatCard({ 
  title, 
  value, 
  change, 
  trend, 
  icon: Icon 
}: StatCardProps) {
  return (
    <Card className="relative overflow-hidden">
      <CardContent className="p-6">
        <div className="flex items-center justify-between">
          <div className="space-y-1">
            <p className="text-sm font-medium text-muted-foreground">
              {title}
            </p>
            <p className="text-2xl font-bold">{value}</p>
            {change && (
              <div className="flex items-center gap-1 text-xs">
                {trend === 'up' ? (
                  <TrendingUp className="h-3 w-3 text-green-500" />
                ) : (
                  <TrendingDown className="h-3 w-3 text-red-500" />
                )}
                <span className={trend === 'up' ? 'text-green-500' : 'text-red-500'}>
                  {change}
                </span>
                <span className="text-muted-foreground">vs last period</span>
              </div>
            )}
          </div>
          <div className="rounded-full bg-primary/10 p-3">
            <Icon className="h-6 w-6 text-primary" />
          </div>
        </div>
      </CardContent>
    </Card>
  );
}
```

---

## 🚀 Pages Principales Modernisées

### **1. Landing Page (Marketing)**

```typescript
// app/(marketing)/page.tsx
export default function LandingPage() {
  return (
    <div className="flex flex-col min-h-screen">
      {/* Hero Section */}
      <section className="relative overflow-hidden bg-gradient-to-b from-blue-50 to-white py-20 sm:py-32">
        <div className="container px-4">
          <div className="mx-auto max-w-3xl text-center">
            <h1 className="text-4xl font-bold tracking-tight sm:text-6xl bg-gradient-to-r from-blue-600 to-violet-600 bg-clip-text text-transparent">
              La plateforme moderne de gestion des employés
            </h1>
            <p className="mt-6 text-lg leading-8 text-gray-600">
              Simplifiez la gestion de votre équipe avec une solution tout-en-un. 
              Pointages, paie, congés, évaluations - tout au même endroit.
            </p>
            <div className="mt-10 flex items-center justify-center gap-4">
              <Button size="lg" className="rounded-full">
                Commencer gratuitement
              </Button>
              <Button size="lg" variant="outline" className="rounded-full">
                Voir la démo
              </Button>
            </div>
          </div>
        </div>
        
        {/* Dashboard Preview */}
        <div className="mt-16 container px-4">
          <div className="relative mx-auto max-w-5xl">
            <div className="absolute inset-0 bg-gradient-to-r from-blue-500 to-violet-500 blur-3xl opacity-20" />
            <Image
              src="/dashboard-preview.png"
              alt="Dashboard Preview"
              width={1200}
              height={800}
              className="relative rounded-xl shadow-2xl border"
            />
          </div>
        </div>
      </section>

      {/* Features Grid */}
      <section className="py-20 sm:py-32">
        <div className="container px-4">
          <div className="mx-auto max-w-2xl text-center">
            <h2 className="text-3xl font-bold tracking-tight sm:text-4xl">
              Tout ce dont vous avez besoin
            </h2>
            <p className="mt-4 text-lg text-gray-600">
              Une suite complète d'outils pour gérer votre équipe efficacement
            </p>
          </div>
          
          <div className="mt-16 grid grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <FeatureCard
              icon={Users}
              title="Gestion des employés"
              description="Profils complets, documents, historique - tout centralisé"
            />
            <FeatureCard
              icon={Clock}
              title="Pointages intelligents"
              description="Suivi du temps automatique avec rapports détaillés"
            />
            <FeatureCard
              icon={DollarSign}
              title="Paie simplifiée"
              description="Calculs automatiques et fiches de paie générées"
            />
            <FeatureCard
              icon={Calendar}
              title="Gestion des congés"
              description="Demandes, approbations et planification facilitées"
            />
            <FeatureCard
              icon={BarChart}
              title="Analytics avancées"
              description="Insights en temps réel sur votre équipe"
            />
            <FeatureCard
              icon={Shield}
              title="Sécurité renforcée"
              description="Vos données protégées avec les meilleurs standards"
            />
          </div>
        </div>
      </section>

      {/* Social Proof */}
      <section className="bg-gray-50 py-20">
        <div className="container px-4">
          <div className="mx-auto max-w-2xl text-center">
            <h2 className="text-3xl font-bold">
              Ils nous font confiance
            </h2>
          </div>
          <div className="mt-10 grid grid-cols-2 gap-8 md:grid-cols-4">
            {/* Logos des clients */}
          </div>
        </div>
      </section>

      {/* Pricing */}
      <section className="py-20 sm:py-32">
        <div className="container px-4">
          <PricingSection />
        </div>
      </section>

      {/* CTA */}
      <section className="bg-gradient-to-r from-blue-600 to-violet-600 py-20">
        <div className="container px-4 text-center">
          <h2 className="text-3xl font-bold text-white sm:text-4xl">
            Prêt à transformer votre gestion RH ?
          </h2>
          <p className="mt-4 text-lg text-blue-100">
            Rejoignez des centaines d'entreprises qui font confiance à notre plateforme
          </p>
          <Button size="lg" variant="secondary" className="mt-8 rounded-full">
            Commencer maintenant
          </Button>
        </div>
      </section>
    </div>
  );
}
```

### **2. Dashboard Principal**

```typescript
// app/(dashboard)/dashboard/page.tsx
export default async function DashboardPage() {
  const user = await currentUser();
  const workspaces = await getUserWorkspaces(user.id);
  
  return (
    <div className="flex-1 space-y-8 p-8 pt-6">
      {/* Header */}
      <div className="flex items-center justify-between">
        <div>
          <h2 className="text-3xl font-bold tracking-tight">
            Bienvenue, {user.firstName} 👋
          </h2>
          <p className="text-muted-foreground">
            Voici un aperçu de votre activité
          </p>
        </div>
        <div className="flex items-center gap-2">
          <Button variant="outline">
            <Download className="mr-2 h-4 w-4" />
            Exporter
          </Button>
          <Button>
            <Plus className="mr-2 h-4 w-4" />
            Actions rapides
          </Button>
        </div>
      </div>

      {/* Quick Stats */}
      <div className="grid gap-4 md:grid-cols-2 lg:grid-cols-4">
        <StatCard
          title="Total Employés"
          value="142"
          change="+12%"
          trend="up"
          icon={Users}
        />
        <StatCard
          title="Présents Aujourd'hui"
          value="128"
          change="+5%"
          trend="up"
          icon={UserCheck}
        />
        <StatCard
          title="Congés en Attente"
          value="8"
          change="-2%"
          trend="down"
          icon={Calendar}
        />
        <StatCard
          title="Heures ce Mois"
          value="4,832"
          change="+18%"
          trend="up"
          icon={Clock}
        />
      </div>

      {/* Charts and Tables */}
      <div className="grid gap-4 md:grid-cols-2 lg:grid-cols-7">
        <Card className="col-span-4">
          <CardHeader>
            <CardTitle>Présence cette Semaine</CardTitle>
          </CardHeader>
          <CardContent className="pl-2">
            <AttendanceChart />
          </CardContent>
        </Card>
        <Card className="col-span-3">
          <CardHeader>
            <CardTitle>Activité Récente</CardTitle>
            <CardDescription>
              Les dernières actions dans votre workspace
            </CardDescription>
          </CardHeader>
          <CardContent>
            <RecentActivity />
          </CardContent>
        </Card>
      </div>

      {/* Workspaces Quick Access */}
      <div className="grid gap-4 md:grid-cols-2 lg:grid-cols-3">
        {workspaces.map((workspace) => (
          <WorkspaceCard key={workspace.id} workspace={workspace} />
        ))}
      </div>
    </div>
  );
}
```

### **3. Page Employés (Workspace)**

```typescript
// app/(workspace)/[workspaceId]/employees/page.tsx
export default async function EmployeesPage({ 
  params 
}: { 
  params: { workspaceId: string } 
}) {
  const employees = await getEmployees(params.workspaceId);
  
  return (
    <div className="flex-1 space-y-4 p-8 pt-6">
      {/* Header */}
      <div className="flex items-center justify-between">
        <div>
          <h2 className="text-3xl font-bold tracking-tight">Employés</h2>
          <p className="text-muted-foreground">
            Gérez votre équipe et leurs informations
          </p>
        </div>
        <div className="flex items-center gap-2">
          <Button variant="outline">
            <Upload className="mr-2 h-4 w-4" />
            Importer
          </Button>
          <Button>
            <Plus className="mr-2 h-4 w-4" />
            Ajouter un employé
          </Button>
        </div>
      </div>

      {/* Quick Stats */}
      <div className="grid gap-4 md:grid-cols-2 lg:grid-cols-4">
        <Card>
          <CardContent className="p-6">
            <div className="flex items-center justify-between">
              <div>
                <p className="text-sm font-medium text-muted-foreground">
                  Total
                </p>
                <p className="text-2xl font-bold">{employees.length}</p>
              </div>
              <Users className="h-8 w-8 text-blue-500" />
            </div>
          </CardContent>
        </Card>
        
        <Card>
          <CardContent className="p-6">
            <div className="flex items-center justify-between">
              <div>
                <p className="text-sm font-medium text-muted-foreground">
                  Actifs
                </p>
                <p className="text-2xl font-bold">
                  {employees.filter(e => e.status === 'active').length}
                </p>
              </div>
              <UserCheck className="h-8 w-8 text-green-500" />
            </div>
          </CardContent>
        </Card>
        
        <Card>
          <CardContent className="p-6">
            <div className="flex items-center justify-between">
              <div>
                <p className="text-sm font-medium text-muted-foreground">
                  Départements
                </p>
                <p className="text-2xl font-bold">
                  {new Set(employees.map(e => e.department)).size}
                </p>
              </div>
              <Building className="h-8 w-8 text-purple-500" />
            </div>
          </CardContent>
        </Card>
        
        <Card>
          <CardContent className="p-6">
            <div className="flex items-center justify-between">
              <div>
                <p className="text-sm font-medium text-muted-foreground">
                  Nouveaux ce Mois
                </p>
                <p className="text-2xl font-bold">12</p>
              </div>
              <UserPlus className="h-8 w-8 text-orange-500" />
            </div>
          </CardContent>
        </Card>
      </div>

      {/* Employees Table */}
      <Card>
        <CardHeader>
          <div className="flex items-center justify-between">
            <div>
              <CardTitle>Liste des Employés</CardTitle>
              <CardDescription>
                Gérez et suivez tous vos employés
              </CardDescription>
            </div>
            <div className="flex items-center gap-2">
              <Input
                placeholder="Rechercher..."
                className="w-[250px]"
              />
              <Button variant="outline" size="icon">
                <Filter className="h-4 w-4" />
              </Button>
            </div>
          </div>
        </CardHeader>
        <CardContent>
          <EmployeesDataTable employees={employees} />
        </CardContent>
      </Card>
    </div>
  );
}
```

---

## 🎨 Composants Modernes

### **1. Sidebar Moderne**

```typescript
// components/layout/app-sidebar.tsx
"use client";

import { usePathname } from "next/navigation";
import Link from "next/link";
import {
  LayoutDashboard,
  Users,
  Clock,
  DollarSign,
  Calendar,
  BarChart,
  Settings,
  HelpCircle
} from "lucide-react";

import { cn } from "@/lib/utils";
import { Button } from "@/components/ui/button";
import { ScrollArea } from "@/components/ui/scroll-area";
import { WorkspaceSwitcher } from "./workspace-switcher";

const routes = [
  {
    label: "Vue d'ensemble",
    icon: LayoutDashboard,
    href: "/overview",
    color: "text-sky-500"
  },
  {
    label: "Employés",
    icon: Users,
    href: "/employees",
    color: "text-violet-500"
  },
  {
    label: "Pointages",
    icon: Clock,
    href: "/attendance",
    color: "text-pink-700"
  },
  {
    label: "Paie",
    icon: DollarSign,
    href: "/payroll",
    color: "text-orange-700"
  },
  {
    label: "Congés",
    icon: Calendar,
    href: "/time-off",
    color: "text-emerald-500"
  },
  {
    label: "Analytics",
    icon: BarChart,
    href: "/analytics",
    color: "text-green-700"
  }
];

export function AppSidebar({ workspaceId }: { workspaceId: string }) {
  const pathname = usePathname();

  return (
    <div className="space-y-4 py-4 flex flex-col h-full bg-gray-900 text-white">
      {/* Workspace Switcher */}
      <div className="px-3 py-2">
        <WorkspaceSwitcher />
      </div>

      {/* Navigation */}
      <div className="px-3 py-2 flex-1">
        <h2 className="mb-2 px-4 text-xs font-semibold tracking-tight text-gray-400 uppercase">
          Navigation
        </h2>
        <ScrollArea className="h-full">
          <div className="space-y-1">
            {routes.map((route) => {
              const Icon = route.icon;
              const isActive = pathname === `/${workspaceId}${route.href}`;
              
              return (
                <Link
                  key={route.href}
                  href={`/${workspaceId}${route.href}`}
                  className={cn(
                    "flex items-center gap-3 rounded-lg px-3 py-2 text-sm transition-all hover:bg-gray-800",
                    isActive ? "bg-gray-800 text-white" : "text-gray-400"
                  )}
                >
                  <Icon className={cn("h-5 w-5", route.color)} />
                  {route.label}
                </Link>
              );
            })}
          </div>
        </ScrollArea>
      </div>

      {/* Bottom Actions */}
      <div className="px-3 py-2 space-y-1">
        <Link
          href={`/${workspaceId}/settings`}
          className="flex items-center gap-3 rounded-lg px-3 py-2 text-sm text-gray-400 transition-all hover:bg-gray-800"
        >
          <Settings className="h-5 w-5" />
          Paramètres
        </Link>
        <Link
          href="/help"
          className="flex items-center gap-3 rounded-lg px-3 py-2 text-sm text-gray-400 transition-all hover:bg-gray-800"
        >
          <HelpCircle className="h-5 w-5" />
          Aide
        </Link>
      </div>
    </div>
  );
}
```

### **2. Workspace Switcher**

```typescript
// components/layout/workspace-switcher.tsx
"use client";

import { useState } from "react";
import { Check, ChevronsUpDown, Plus } from "lucide-react";

import { cn } from "@/lib/utils";
import { Button } from "@/components/ui/button";
import {
  Command,
  CommandEmpty,
  CommandGroup,
  CommandInput,
  CommandItem,
  CommandList,
  CommandSeparator,
} from "@/components/ui/command";
import {
  Popover,
  PopoverContent,
  PopoverTrigger,
} from "@/components/ui/popover";
import { useWorkspaces } from "@/lib/hooks/use-workspace";

export function WorkspaceSwitcher() {
  const [open, setOpen] = useState(false);
  const { workspaces, currentWorkspace, switchWorkspace } = useWorkspaces();

  return (
    <Popover open={open} onOpenChange={setOpen}>
      <PopoverTrigger asChild>
        <Button
          variant="ghost"
          size="sm"
          role="combobox"
          aria-expanded={open}
          aria-label="Sélectionner un workspace"
          className="w-full justify-between bg-gray-800 hover:bg-gray-700"
        >
          {currentWorkspace?.name || "Sélectionner un workspace"}
          <ChevronsUpDown className="ml-auto h-4 w-4 shrink-0 opacity-50" />
        </Button>
      </PopoverTrigger>
      <PopoverContent className="w-[250px] p-0">
        <Command>
          <CommandList>
            <CommandInput placeholder="Rechercher..." />
            <CommandEmpty>Aucun workspace trouvé.</CommandEmpty>
            <CommandGroup heading="Workspaces">
              {workspaces.map((workspace) => (
                <CommandItem
                  key={workspace.id}
                  onSelect={() => {
                    switchWorkspace(workspace.id);
                    setOpen(false);
                  }}
                  className="text-sm"
                >
                  {workspace.name}
                  <Check
                    className={cn(
                      "ml-auto h-4 w-4",
                      currentWorkspace?.id === workspace.id
                        ? "opacity-100"
                        : "opacity-0"
                    )}
                  />
                </CommandItem>
              ))}
            </CommandGroup>
          </CommandList>
          <CommandSeparator />
          <CommandList>
            <CommandGroup>
              <CommandItem
                onSelect={() => {
                  setOpen(false);
                  // Ouvrir modal de création
                }}
              >
                <Plus className="mr-2 h-4 w-4" />
                Créer un workspace
              </CommandItem>
            </CommandGroup>
          </CommandList>
        </Command>
      </PopoverContent>
    </Popover>
  );
}
```

### **3. Command Menu (Cmd+K)**

```typescript
// components/layout/command-menu.tsx
"use client";

import { useEffect, useState } from "react";
import { useRouter } from "next/navigation";
import {
  Calculator,
  Calendar,
  Clock,
  CreditCard,
  Settings,
  Smile,
  User,
  Users,
} from "lucide-react";

import {
  CommandDialog,
  CommandEmpty,
  CommandGroup,
  CommandInput,
  CommandItem,
  CommandList,
  CommandSeparator,
  CommandShortcut,
} from "@/components/ui/command";

export function CommandMenu() {
  const router = useRouter();
  const [open, setOpen] = useState(false);

  useEffect(() => {
    const down = (e: KeyboardEvent) => {
      if (e.key === "k" && (e.metaKey || e.ctrlKey)) {
        e.preventDefault();
        setOpen((open) => !open);
      }
    };

    document.addEventListener("keydown", down);
    return () => document.removeEventListener("keydown", down);
  }, []);

  const runCommand = (command: () => void) => {
    setOpen(false);
    command();
  };

  return (
    <>
      <Button
        variant="outline"
        className="text-sm text-muted-foreground w-[250px] justify-start"
        onClick={() => setOpen(true)}
      >
        <span className="hidden lg:inline-flex">Rechercher...</span>
        <span className="inline-flex lg:hidden">Rechercher...</span>
        <kbd className="pointer-events-none ml-auto inline-flex h-5 select-none items-center gap-1 rounded border bg-muted px-1.5 font-mono text-[10px] font-medium text-muted-foreground opacity-100">
          <span className="text-xs">⌘</span>K
        </kbd>
      </Button>
      <CommandDialog open={open} onOpenChange={setOpen}>
        <CommandInput placeholder="Rechercher..." />
        <CommandList>
          <CommandEmpty>Aucun résultat trouvé.</CommandEmpty>
          <CommandGroup heading="Actions">
            <CommandItem
              onSelect={() => runCommand(() => router.push("/employees/new"))}
            >
              <Users className="mr-2 h-4 w-4" />
              <span>Nouvel employé</span>
            </CommandItem>
            <CommandItem
              onSelect={() => runCommand(() => router.push("/attendance/upload"))}
            >
              <Clock className="mr-2 h-4 w-4" />
              <span>Importer des pointages</span>
            </CommandItem>
            <CommandItem
              onSelect={() => runCommand(() => router.push("/time-off/new"))}
            >
              <Calendar className="mr-2 h-4 w-4" />
              <span>Demande de congé</span>
            </CommandItem>
          </CommandGroup>
          <CommandSeparator />
          <CommandGroup heading="Navigation">
            <CommandItem
              onSelect={() => runCommand(() => router.push("/dashboard"))}
            >
              <User className="mr-2 h-4 w-4" />
              <span>Dashboard</span>
              <CommandShortcut>⌘D</CommandShortcut>
            </CommandItem>
            <CommandItem
              onSelect={() => runCommand(() => router.push("/employees"))}
            >
              <Users className="mr-2 h-4 w-4" />
              <span>Employés</span>
              <CommandShortcut>⌘E</CommandShortcut>
            </CommandItem>
            <CommandItem
              onSelect={() => runCommand(() => router.push("/settings"))}
            >
              <Settings className="mr-2 h-4 w-4" />
              <span>Paramètres</span>
              <CommandShortcut>⌘S</CommandShortcut>
            </CommandItem>
          </CommandGroup>
        </CommandList>
      </CommandDialog>
    </>
  );
}
```

---

## 🔐 Système d'Authentification Unifié

### **1. Provider d'Authentification**

```typescript
// lib/auth/auth-provider.tsx
"use client";

import { createContext, useContext, useEffect, useState } from "react";
import { useAuth as useClerkAuth } from "@clerk/nextjs";

interface AuthContextType {
  user: User | null;
  userType: 'system' | 'employee' | null;
  workspace: Workspace | null;
  isLoading: boolean;
  signOut: () => Promise<void>;
}

const AuthContext = createContext<AuthContextType>({
  user: null,
  userType: null,
  workspace: null,
  isLoading: true,
  signOut: async () => {},
});

export function AuthProvider({ children }: { children: React.ReactNode }) {
  const clerkAuth = useClerkAuth();
  const [authState, setAuthState] = useState<AuthContextType>({
    user: null,
    userType: null,
    workspace: null,
    isLoading: true,
    signOut: async () => {},
  });

  useEffect(() => {
    // Déterminer le type d'utilisateur et charger les données
    async function loadAuthState() {
      if (clerkAuth.isLoaded) {
        if (clerkAuth.userId) {
          // Utilisateur système (Clerk)
          const user = await fetchSystemUser(clerkAuth.userId);
          setAuthState({
            user,
            userType: 'system',
            workspace: null,
            isLoading: false,
            signOut: clerkAuth.signOut,
          });
        } else {
          // Vérifier si c'est un employé connecté
          const employeeToken = localStorage.getItem('employeeToken');
          if (employeeToken) {
            const employee = await fetchEmployeeFromToken(employeeToken);
            if (employee) {
              setAuthState({
                user: employee,
                userType: 'employee',
                workspace: employee.workspace,
                isLoading: false,
                signOut: async () => {
                  localStorage.removeItem('employeeToken');
                  window.location.href = '/';
                },
              });
              return;
            }
          }
          
          setAuthState({
            user: null,
            userType: null,
            workspace: null,
            isLoading: false,
            signOut: async () => {},
          });
        }
      }
    }

    loadAuthState();
  }, [clerkAuth.isLoaded, clerkAuth.userId]);

  return (
    <AuthContext.Provider value={authState}>
      {children}
    </AuthContext.Provider>
  );
}

export const useAuth = () => useContext(AuthContext);
```

---

## 📊 Configuration des Abonnements

```typescript
// config/subscriptions.ts
export const subscriptionPlans = [
  {
    id: 'free',
    name: 'Gratuit',
    description: 'Pour découvrir la plateforme',
    price: 0,
    currency: 'EUR',
    interval: 'month',
    features: [
      'Jusqu\'à 5 employés',
      'Pointages basiques',
      'Rapports mensuels',
      'Support par email'
    ],
    limits: {
      employees: 5,
      storage: '1GB',
      reports: 'basic'
    }
  },
  {
    id: 'starter',
    name: 'Starter',
    description: 'Pour les petites équipes',
    price: 49,
    currency: 'EUR',
    interval: 'month',
    features: [
      'Jusqu\'à 25 employés',
      'Pointages avancés',
      'Gestion des congés',
      'Rapports illimités',
      'Support prioritaire'
    ],
    limits: {
      employees: 25,
      storage: '10GB',
      reports: 'advanced'
    },
    popular: false
  },
  {
    id: 'pro',
    name: 'Professionnel',
    description: 'Pour les entreprises en croissance',
    price: 99,
    currency: 'EUR',
    interval: 'month',
    features: [
      'Jusqu\'à 100 employés',
      'Toutes les fonctionnalités Starter',
      'Gestion de la paie',
      'Évaluations de performance',
      'API Access',
      'Intégrations avancées',
      'Support 24/7'
    ],
    limits: {
      employees: 100,
      storage: '50GB',
      reports: 'advanced',
      api: true
    },
    popular: true
  },
  {
    id: 'enterprise',
    name: 'Enterprise',
    description: 'Pour les grandes organisations',
    price: null, // Prix sur devis
    currency: 'EUR',
    interval: 'month',
    features: [
      'Employés illimités',
      'Toutes les fonctionnalités Pro',
      'Workspace Manager dédié',
      'Formation personnalisée',
      'SLA garanti',
      'Infrastructure dédiée',
      'Conformité avancée'
    ],
    limits: {
      employees: Infinity,
      storage: 'unlimited',
      reports: 'advanced',
      api: true,
      dedicated: true
    },
    popular: false
  }
];
```

---

## 🎯 Résumé de l'Architecture SaaS

### **Avantages de la Nouvelle Architecture**

✅ **Interface Moderne**
- Design inspiré des meilleurs SaaS (Notion, Linear, Stripe)
- Composants réutilisables et cohérents
- Dark mode intégré

✅ **Multi-Tenant**
- Isolation complète des données par workspace
- Facturation par workspace
- Gestion des permissions granulaire

✅ **Authentification Unifiée**
- Propriétaires d'entreprise via Clerk
- Employés avec authentification directe
- Context API unifié

✅ **Scalabilité**
- Architecture modulaire
- Services découplés
- Pattern Repository

✅ **Expérience Utilisateur**
- Navigation intuitive
- Command Menu (Cmd+K)
- Actions rapides
- États de chargement élégants

✅ **Monétisation**
- Plans d'abonnement Stripe
- Facturation automatique
- Gestion des limites

Cette architecture transforme le système en une **véritable plateforme SaaS professionnelle** avec une interface moderne et une expérience utilisateur exceptionnelle.
