# 💻 Next.js TypeScript Coding Standards - Kerja Praktek

## 🎯 Overview

Dokumen ini berisi panduan coding standards dan best practices untuk proyek STI Frontend yang dibangun dengan Next.js 15, TypeScript, dan Tailwind CSS, khusus untuk modul Kerja Praktek.

---

## 📁 Project Structure

### Directory Organization

```
sti-fe/
├── app/
│   ├── (root)/
│   │   ├── (auth)/                
│   │   ├── (landing)/               
│   │   ├── (subapps)/                  
│   │   │   ├── kerja-praktek/         
│   │   │   │   ├── (dashboard)/       
│   │   │   │   ├── _components/        # Module-specific components
│   │   │   │   ├── daftar-dosen/       
│   │   │   │   ├── daftar-mahasiswa/   
│   │   │   │   ├── gelombang/          
│   │   │   │   ├── logbook-bimbingan/ 
│   │   │   │   ├── monitoring-sidang/  
│   │   │   │   ├── pengajuan-kp/     
│   │   │   │   ├── pengumuman/      
│   │   │   │   ├── periode/          
│   │   │   │   ├── plotting-jadwal/    
│   │   │   │   ├── client-page.tsx     
│   │   │   │   ├── layout.tsx         
│   │   │   │   └── page.tsx        
│   │   │   ├── tugas-akhir/         
│   │   │   ├── bimbingan-karir/      
│   │   │   └── alumni/              
│   │   ├── components/             
│   │   └── hoc/              
│   ├── globals.css                
│   ├── layout.tsx                    
│   └── provider.tsx                
│
├── api/
│   ├── kerja-praktek/                  # KP API services
│   │   ├── dashboard.ts
│   │   ├── dosen.ts
│   │   ├── gelombang.ts
│   │   ├── logbook.ts
│   │   ├── mahasiswa.ts
│   │   ├── monitoring-sidang.ts
│   │   ├── pengajuan.ts
│   │   ├── periode.ts
│   │   ├── plotting-jadwal.ts
│   │   ├── sidang.ts
│   │   ├── log-activity.ts
│   │   └── index.ts
│   ├── authentication/
│   ├── index.ts                        # API configuration
│   └── ...other modules
│
├── components/                         # Shared Global Components
│   ├── ui/                             # shadcn/ui components
│   ├── app-sidebar.tsx
│   ├── dashboard-header.tsx
│   ├── data-table.tsx
│   └── ...other shared components
│
├── types/
│   ├── kerja-praktek/                  # KP TypeScript types
│   │   ├── dashboard.ts
│   │   ├── dosen.ts
│   │   ├── gelombang.ts
│   │   ├── logbook.ts
│   │   ├── mahasiswa.ts
│   │   ├── monitoring-sidang.ts
│   │   ├── pengajuan.ts
│   │   ├── periode.ts
│   │   ├── plotting-jadwal.ts
│   │   ├── sidang.ts
│   │   └── sortconfig.ts
│   ├── api-response.tsx
│   ├── role.tsx
│   └── ...other type definitions
│
├── lib/
│   ├── utils.ts                       # Utility functions
│   ├── toast-response.ts              # Toast notifications
│   ├── constant/
│   │   └── index.ts                   # App constants
│   └── ...other utilities
│
├── hooks/
│   ├── use-api.ts                      # API hook
│   └── use-mobile.tsx                  # Mobile detection
│
├── context/
│   └── profileUseContext.tsx          # Profile context
│
├── public/
│   └── assets/                         # Static assets
│
├── middleware.ts                       # Next.js middleware
├── next.config.ts                      # Next.js configuration
├── tailwind.config.ts                  # Tailwind configuration
├── tsconfig.json                       # TypeScript configuration
└── package.json                        # Dependencies
```

---

## 📝 File Naming Conventions

### General Rules

| File Type              | Convention                  | Example                           |
| ---------------------- | --------------------------- | --------------------------------- |
| **React Components**   | kebab-case                  | `dashboard-header.tsx`            |
| **Pages (App Router)** | kebab-case                  | page.tsx, client-page.tsx     |
| **API Modules**        | kebab-case                  | monitoring-sidang.ts            |
| **Types/Interfaces**   | kebab-case                  | dosen.ts          |
| **Utilities**          | kebab-case                  | `toast-response.ts`               |
| **Hooks**              | kebab-case with `use` prefix| `use-api.ts`                      |
| **Constants**          | kebab-case                  | index.ts               |
| **Private Folders**    | underscore prefix           | `_components/`                    |

### Examples

```typescript
// ✅ Good - Kerja Praktek module
app/(root)/(subapps)/kerja-praktek/page.tsx
app/(root)/(subapps)/kerja-praktek/_components/dashboard/stat-card.tsx
api/kerja-praktek/monitoring-sidang.ts
types/kerja-praktek/pengajuan.ts

// ❌ Bad
app/(root)/(subapps)/kerja-praktek/Page.tsx
app/(root)/(subapps)/kerja-praktek/components/StatCard.tsx
api/kerja-praktek/MonitoringSidang.ts
types/kerja-praktek/Pengajuan.ts
```

---

## 🎨 Code Style Guide

### TypeScript

#### 1. Type Definitions

```typescript
// ✅ Good - Interface untuk object shapes
export interface DosenPembimbing {
  id?: number;
  gelar_depan?: string;
  nama?: string;
  gelar_belakang?: string;
}

export interface Mahasiswa {
  id?: number;
  nim?: string;
  nama?: string;
  email?: string;
  ipk?: number;
  transkrip?: string;
  telepon?: string;
  dosen_pembimbing?: DosenPembimbing;
  project_id?: number;
}

export interface MahasiswaRequestBody {
  name: string;
  email: string;
  nim: string;
  ipk?: number;
  transkrip?: string;
  telepon?: string;
}

// ✅ Good - Type untuk unions dan complex types
export type Role = "dosen" | "koordinator" | "mahasiswa";

// types/kerja-praktek/sortconfig.ts
export interface SortConfig {
  nim?: "asc" | "desc";
  name?: "asc" | "desc";
  pembimbing?: 0 | 1;
}

// ✅ Good - Generic type untuk API response
export interface ApiResponse<T> {
  success: boolean;
  data: T | null;
  message?: string;
}
```

#### 2. Function Signatures

```typescript
// ✅ Good - Explicit return types dengan proper error handling
const Mahasiswa = ({
  baseUrl,
  config,
}: {
  baseUrl: string;
  config: () => Headers;
}) => {
  return {
    getAllMahasiswa: (
      page: number,
      limit: number,
      search: string,
      periode_id?: number,
      sort?: SortConfig
    ): Promise<ApiResponse<Mahasiswa[]>> => {
      const headers = config();
      
      const requestConfig = {
        method: "GET",
        headers: headers,
      };

      let url = `${baseUrl}/kp/koor-kp/mahasiswa?limit=${limit}&search=${search}&page=${page}`;

      if (periode_id !== undefined && periode_id !== null && periode_id !== 0) {
        url += `&periode_id=${periode_id}`;
      }

      if (sort) {
        if (sort.nim) url += `&sort_nim=${sort.nim}`;
        if (sort.name) url += `&sort_name=${sort.name}`;
        if (sort.pembimbing !== undefined) url += `&has_pembimbing=${sort.pembimbing}`;
      }

      return fetch(url, requestConfig)
        .then((response) => response.json())
        .catch((error) => {
          throw new Error(`Error get all mahasiswa: ${error.message}`);
        });
    },

    tambahMahasiswa: (
      data: MahasiswaType,
      periode_id: number
    ): Promise<ApiResponse<Mahasiswa>> => {
      const headers = config();
      
      const requestBody: MahasiswaRequestBody = {
        name: data.nama ?? "",
        email: data.email ?? "",
        nim: data.nim ?? "",
        ipk: data.ipk ?? 0,
        transkrip: data.transkrip ?? "",
        telepon: data.telepon ?? ""
      };

      const requestConfig = {
        method: "POST",
        body: JSON.stringify(requestBody),
        headers: headers,
      };

      return fetch(`${baseUrl}/kp/koor-kp/mahasiswa/store?periode_id=${periode_id}`, requestConfig)
        .then((response) => response.json())
        .catch((error) => {
          throw new Error(`Error tambah mahasiswa: ${error.message}`);
        });
    },
  };
};

export default Mahasiswa;
```

#### 3. Component Props

```typescript
// ✅ Good - Interface untuk component props
interface StatCardProps {
  title: string;
  value: string | number;
  icon: React.ReactNode;
  trend?: {
    value: number;
    isPositive: boolean;
  };
  className?: string;
}

export const StatCard: React.FC<StatCardProps> = ({
  title,
  value,
  icon,
  trend,
  className = "",
}) => {
  return (
    <div className={`rounded-lg border bg-card p-6 ${className}`}>
      <div className="flex items-center justify-between">
        <div>
          <p className="text-sm font-medium text-muted-foreground">{title}</p>
          <h3 className="text-2xl font-bold mt-2">{value}</h3>
          {trend && (
            <p className={`text-xs mt-1 ${trend.isPositive ? 'text-green-600' : 'text-red-600'}`}>
              {trend.isPositive ? '↑' : '↓'} {trend.value}%
            </p>
          )}
        </div>
        <div className="text-primary">{icon}</div>
      </div>
    </div>
  );
};
```

---

### React Components

#### 1. Component Structure

```typescript
// ✅ Good - Clean component structure dengan proper hooks
"use client";

import React, { useState } from "react";
import { Card, CardContent, CardHeader } from "@/components/ui/card";
import { Badge } from "@/components/ui/badge";
import { Button } from "@/components/ui/button";
import type { Pengajuan } from "@/types/kerja-praktek/pengajuan";

interface SubmissionCardProps {
  submission: Pengajuan;
  onAccept?: (id: number) => void;
  onReject?: (id: number, reason: string) => void;
  isLoading?: boolean;
}

export const SubmissionCard: React.FC<SubmissionCardProps> = ({
  submission,
  onAccept,
  onReject,
  isLoading = false,
}) => {
  // State
  const [showRejectDialog, setShowRejectDialog] = useState(false);
  const [rejectReason, setRejectReason] = useState("");

  // Handlers
  const handleAccept = () => {
    if (submission.kerja_praktek_id && onAccept) {
      onAccept(submission.kerja_praktek_id);
    }
  };

  const handleReject = () => {
    if (submission.kerja_praktek_id && onReject && rejectReason.trim()) {
      onReject(submission.kerja_praktek_id, rejectReason);
      setShowRejectDialog(false);
      setRejectReason("");
    }
  };

  // Render helpers
  const getStatusBadge = (status?: string) => {
    const variants = {
      pending: "secondary",
      accepted: "default",
      rejected: "destructive",
    } as const;

    return (
      <Badge variant={variants[status as keyof typeof variants] || "secondary"}>
        {status || "Unknown"}
      </Badge>
    );
  };

  // Render
  return (
    <Card>
      <CardHeader>
        <div className="flex items-center justify-between">
          <div>
            <h3 className="font-semibold">{submission.mahasiswa?.nama}</h3>
            <p className="text-sm text-muted-foreground">
              {submission.mahasiswa?.nim}
            </p>
          </div>
          {getStatusBadge(submission.status)}
        </div>
      </CardHeader>
      <CardContent>
        <div className="space-y-2">
          <div>
            <span className="text-sm font-medium">Judul:</span>
            <p className="text-sm text-muted-foreground">{submission.judul}</p>
          </div>
          <div>
            <span className="text-sm font-medium">Pembimbing:</span>
            <p className="text-sm text-muted-foreground">
              {submission.dosen?.gelar_depan} {submission.dosen?.nama}{" "}
              {submission.dosen?.gelar_belakang}
            </p>
          </div>
          {submission.status === "pending" && (
            <div className="flex gap-2 mt-4">
              <Button 
                onClick={handleAccept} 
                disabled={isLoading}
                size="sm"
              >
                Terima
              </Button>
              <Button
                variant="outline"
                onClick={() => setShowRejectDialog(true)}
                disabled={isLoading}
                size="sm"
              >
                Tolak
              </Button>
            </div>
          )}
        </div>
      </CardContent>
    </Card>
  );
};
```

#### 2. Server vs Client Components

```typescript
// ✅ Good - Server Component (default) untuk data fetching
import React from "react";
import DashboardKPClient from "./client-page";
import { Metadata } from "next";

export const metadata: Metadata = {
  title: "Dashboard - Kerja Praktek",
};

const DashboardKP = () => {
  return <DashboardKPClient />;
};

export default DashboardKP;

// ✅ Good - Client Component untuk interactive features
"use client";

import React, { useEffect } from "react";
import { useRouter } from "next/navigation";
import { useProfile } from "@/context/profileUseContext";
import DashboardHeader from "@/components/dashboard-header";
import DashboardDosen from "./(dashboard)/dosen";
import DashboardMahasiswa from "./(dashboard)/mahasiswa";
import DashboardKoordinator from "./(dashboard)/koordinator";
import type { Role } from "@/types/role";

const DashboardKPClient = () => {
  const { profile } = useProfile();
  const router = useRouter();
  const role: Role = profile?.roles as Role;

  useEffect(() => {
    if (profile && profile.mahasiswa && profile.mahasiswa.is_completed === false) {
      router.replace("/onboarding");
    }
  }, [profile, router]);

  return (
    <div>
      <DashboardHeader  
        breadcrumbItems={[{ name: "Dashboard", url: "/kerja-praktek" }]}
        titleItems={[
          {
            title: `Selamat Datang, ${profile?.name}`,
            subtitle: "Berikut adalah data-data yang dapat Anda akses.",
          },
        ]}
      />
      
      {role === "dosen" ? (
        <DashboardDosen />
      ) : role === "koordinator" ? (
        <DashboardKoordinator />
      ) : (
        <DashboardMahasiswa />
      )}
    </div>
  );
};

export default DashboardKPClient;
```

#### 3. Layout Structure

```typescript
// ✅ Good - Layout dengan role-based navigation
"use client";

import { AppSidebar } from "@/components/app-sidebar";
import { NavMain } from "@/components/nav-main";
import { NavMenu } from "@/components/nav-menu";
import { SidebarProvider } from "@/components/ui/sidebar";
import { useProfile } from "@/context/profileUseContext";
import withAuth from "../../hoc/withAuth";
import type { Role } from "@/types/role";
import {
  Home,
  Users2,
  BookText,
  CalendarCheck,
  ScrollText,
  Megaphone,
  ClipboardList,
  Clock,
  CalendarClock,
  ListChecks,
  UserSquare,
  MonitorCheck,
  GraduationCap,
  SquarePen,
} from "lucide-react";

const sidebarData = {
  dosen: {
    menus: [
      { name: "Dashboard", url: "/kerja-praktek", icon: Home },
      { name: "Mahasiswa Bimbingan", url: "/kerja-praktek/mahasiswa-bimbingan", icon: Users2 },
      { name: "Logbook Mahasiswa", url: "/kerja-praktek/logbook-mahasiswa", icon: BookText },
      { name: "Jadwal Sidang", url: "/kerja-praktek/monitoring-sidang", icon: CalendarCheck },
      { name: "Log Bimbingan", url: "/kerja-praktek/log-aktivitas", icon: ScrollText },
    ],
    navMain: [],
  },
  mahasiswa: {
    menus: [
      { name: "Dashboard", url: "/kerja-praktek", icon: Home },
      { name: "Pengajuan KP", url: "/kerja-praktek/pengajuan-kp", icon: SquarePen },
      { name: "Logbook Bimbingan", url: "/kerja-praktek/logbook-bimbingan", icon: BookText },
      { name: "Pengajuan Sidang", url: "/kerja-praktek/pengajuan-sidang", icon: CalendarCheck },
    ],
    navMain: [],
  },
  koordinator: {
    menus: [
      { name: "Dashboard", url: "/kerja-praktek", icon: Home },
      { name: "Pengumuman", url: "/kerja-praktek/pengumuman", icon: Megaphone },
      { name: "Logbook Mahasiswa", url: "/kerja-praktek/logbook-mahasiswa", icon: ClipboardList },
      { name: "Periode KP", url: "/kerja-praktek/periode", icon: Clock },
      { name: "Gelombang Sidang", url: "/kerja-praktek/gelombang", icon: CalendarClock },
      { name: "Daftar Pending Pengajuan KP", url: "/kerja-praktek/mahasiswa-bimbingan", icon: ListChecks },
      { name: "Log Aktivitas", url: "/kerja-praktek/log-aktivitas", icon: UserSquare },
    ],
    navMain: [
      {
        title: "Sidang KP",
        url: "#",
        icon: MonitorCheck,
        isActive: true,
        items: [
          { title: "Monitoring Sidang", url: "/kerja-praktek/monitoring-sidang" },
          { title: "Plotting Jadwal", url: "/kerja-praktek/plotting-jadwal" },
        ],
      },
      {
        title: "Data KP",
        url: "#",
        icon: GraduationCap,
        isActive: true,
        items: [
          { title: "Dosen Pembimbing", url: "/kerja-praktek/daftar-dosen" },
          { title: "Mahasiswa", url: "/kerja-praktek/daftar-mahasiswa" },
        ],
      },
    ],
  },
};

function Layout({ children }: { children: React.ReactNode }) {
  const { profile } = useProfile();
  const role: Role = profile?.roles as Role;
  const data = sidebarData[role];

  return (
    <SidebarProvider>
      <AppSidebar
        sidebarContent={
          <>
            <NavMenu menu={data?.menus ?? []} />
            <NavMain items={data?.navMain ?? []} />
          </>
        }
      />
      <main className="lg:flex flex-col w-full p-4 my-4 ml-4 mr-4 bg-white border lg:ml-0 rounded-xl">
        <div>{children}</div>
      </main>
    </SidebarProvider>
  );
}

export default withAuth(Layout, "kerja-praktek");
```

---

### API Integration

#### 1. API Service Structure

```typescript
// ✅ Good - Service pattern dengan proper error handling
import type { Pengajuan, PengajuanForm } from "@/types/kerja-praktek/pengajuan";

const Pengajuan = ({
  baseUrl,
  config,
}: {
  baseUrl: string;
  config: () => Headers;
}) => {
  const pengajuan = "/kp/koor-kp/daftar-pending-pengajuan";

  return {
    /**
     * Get all pending submissions with pagination and search
     */
    getAllPengajuan: (
      page?: number,
      limit?: number,
      search?: string
    ): Promise<ApiResponse<Pengajuan[]>> => {
      const headers = config();

      const requestConfig = {
        method: "GET",
        headers: headers,
      };

      const url = `${baseUrl}${pengajuan}?page=${page}&limit=${limit}&search=${search}`;

      return fetch(url, requestConfig)
        .then((response) => response.json())
        .catch((error) => {
          throw new Error(`Error get all pengajuan: ${error.message}`);
        });
    },

    /**
     * Accept a KP submission (Koordinator)
     */
    acceptPengajuanKoor: (id: number): Promise<ApiResponse<Pengajuan>> => {
      const headers = config();

      const requestConfig = {
        method: "PATCH",
        headers: headers,
      };

      const url = `${baseUrl}${pengajuan}/${id}/accept`;

      return fetch(url, requestConfig)
        .then((response) => response.json())
        .catch((error) => {
          throw new Error(`Error accept pengajuan: ${error.message}`);
        });
    },

    /**
     * Reject a KP submission with reason (Koordinator)
     */
    rejectPengajuanKoor: (
      id: number,
      alasan: string
    ): Promise<ApiResponse<Pengajuan>> => {
      // Validate inputs before making API call
      if (!id || id <= 0) {
        throw new Error("Invalid ID provided");
      }

      if (!alasan || typeof alasan !== "string") {
        throw new Error("Alasan must be a non-empty string");
      }

      const trimmedAlasan = alasan.trim();
      if (trimmedAlasan.length === 0) {
        throw new Error("Alasan tidak boleh kosong");
      }

      if (trimmedAlasan.length < 10) {
        throw new Error("Alasan harus minimal 10 karakter");
      }

      const headers = config();
      headers.append("Content-Type", "application/json");

      const requestConfig = {
        method: "PATCH",
        headers: headers,
        body: JSON.stringify({ alasan: trimmedAlasan }),
      };

      return fetch(`${baseUrl}${pengajuan}/${id}/reject`, requestConfig)
        .then((response) => {
          if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
          }
          return response.json();
        })
        .catch((error) => {
          throw new Error(`Error reject pengajuan: ${error.message}`);
        });
    },

    /**
     * Submit KP application (Student)
     */
    postPengajuan: (data: PengajuanForm): Promise<ApiResponse<Pengajuan>> => {
      const headers = config();

      const requestConfig = {
        method: "POST",
        body: JSON.stringify(data),
        headers: headers,
      };

      return fetch(`${baseUrl}/kp/mahasiswa/pengajuan`, requestConfig)
        .then((response) => response.json())
        .catch((error) => {
          throw new Error(`Error post pengajuan: ${error.message}`);
        });
    },
  };
};

export default Pengajuan;
```

#### 2. API Index Configuration

```typescript
// ✅ Good - Centralized API configuration
import Dosen from "./dosen";
import Periode from "./periode";
import Logbook from "./logbook";
import Mahasiswa from "./mahasiswa";
import Gelombang from "./gelombang";
import Pengajuan from "./pengajuan";
import MonitoringSidang from "./monitoring-sidang";
import PlottingJadwal from "./plotting-jadwal";
import Dashboard from "./dashboard";
import Sidang from "./sidang";
import LogActivity from "./log-activity";
import { configureHeaders } from "@/api/index";
import { API_URL } from "@/lib/constant";

export const PeriodeService = Periode({
  baseUrl: API_URL ?? "",
  config: () => configureHeaders(),
});

export const DosenService = Dosen({
  baseUrl: API_URL ?? "",
  config: () => configureHeaders(),
});

export const LogbookService = Logbook({
  baseUrl: API_URL ?? "",
  config: () => configureHeaders(),
});

export const MahasiswaService = Mahasiswa({
  baseUrl: API_URL ?? "",
  config: () => configureHeaders(),
});

export const GelombangService = Gelombang({
  baseUrl: API_URL ?? "",
  config: () => configureHeaders(),
});

export const PengajuanService = Pengajuan({
  baseUrl: API_URL ?? "",
  config: () => configureHeaders(),
});

export const MonitoringSidangService = MonitoringSidang({
  baseUrl: API_URL ?? "",
  config: () => configureHeaders(),
});

export const PlottingJadwalService = PlottingJadwal({
  baseUrl: API_URL ?? "",
  config: () => configureHeaders(),
});

export const DashboardService = Dashboard({
  baseUrl: API_URL ?? "",
  config: () => configureHeaders(),
});

export const SidangService = Sidang({
  baseUrl: API_URL ?? "",
  config: () => configureHeaders(),
});

export const LogActivityService = LogActivity({
  baseUrl: API_URL ?? "",
  config: () => configureHeaders(),
});
```

#### 3. Error Handling Pattern

```typescript
// ✅ Good - Comprehensive error handling
export const downloadPDF = async (id: number): Promise<Blob> => {
  const headers = config();

  const requestConfig = {
    method: "GET",
    headers: headers,
  };

  const url = `${baseUrl}/kp/koor-kp/monitoring-sidang/${id}/download-pdf`;

  return fetch(url, requestConfig)
    .then((response) => {
      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }
      return response.blob();
    })
    .catch((error) => {
      if (error.response) {
        // Server responded with error
        throw {
          message: error.response.data?.meta?.message || "Download failed",
          status: error.response.status,
        };
      } else if (error.request) {
        // No response received
        throw {
          message: "Network error. Please check your connection.",
        };
      } else {
        // Request setup error
        throw {
          message: error.message || "An unexpected error occurred.",
        };
      }
    });
};
```

---

### Styling with Tailwind CSS

#### 1. Component Styling Pattern

```typescript
// ✅ Good - Organized Tailwind classes dengan shadcn/ui
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { LucideIcon } from "lucide-react";

interface StatCardProps {
  title: string;
  value: string | number;
  icon: LucideIcon;
  description?: string;
  trend?: {
    value: number;
    isPositive: boolean;
  };
}

export const StatCard: React.FC<StatCardProps> = ({
  title,
  value,
  icon: Icon,
  description,
  trend,
}) => {
  return (
    <Card className="transition-shadow hover:shadow-md">
      <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
        <CardTitle className="text-sm font-medium">{title}</CardTitle>
        <Icon className="h-4 w-4 text-muted-foreground" />
      </CardHeader>
      <CardContent>
        <div className="text-2xl font-bold">{value}</div>
        {description && (
          <p className="text-xs text-muted-foreground mt-1">{description}</p>
        )}
        {trend && (
          <div className="flex items-center gap-1 mt-2">
            <span
              className={`text-xs font-medium ${
                trend.isPositive ? "text-green-600" : "text-red-600"
              }`}
            >
              {trend.isPositive ? "↑" : "↓"} {trend.value}%
            </span>
            <span className="text-xs text-muted-foreground">dari periode lalu</span>
          </div>
        )}
      </CardContent>
    </Card>
  );
};
```

#### 2. Responsive Design Pattern

```typescript
// ✅ Good - Mobile-first responsive design
<div className="
  grid gap-4
  grid-cols-1
  md:grid-cols-2
  lg:grid-cols-4
">
  <StatCard title="Total Mahasiswa" value={stats.total} icon={Users} />
  <StatCard title="Selesai Sidang" value={stats.completed} icon={CheckCircle} />
  <StatCard title="Pending" value={stats.pending} icon={Clock} />
  <StatCard title="Progress" value={`${stats.progress}%`} icon={TrendingUp} />
</div>

// Responsive table
<div className="
  overflow-x-auto
  rounded-md border
">
  <Table className="min-w-full">
    <TableHeader>
      <TableRow>
        <TableHead className="w-[100px]">NIM</TableHead>
        <TableHead className="hidden md:table-cell">Nama</TableHead>
        <TableHead className="hidden lg:table-cell">Pembimbing</TableHead>
        <TableHead>Status</TableHead>
        <TableHead className="text-right">Aksi</TableHead>
      </TableRow>
    </TableHeader>
  </Table>
</div>
```

#### 3. Custom Styles in globals.css

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  * {
    @apply border-border outline-ring/50;
  }
  
  body {
    @apply bg-background text-foreground;
    font-family: var(--font-inter);
  }
  
  /* Custom heading sizes */
  .h1 {
    @apply xl:text-4xl text-2xl;
  }
  
  .h2 {
    @apply xl:text-3xl text-xl;
  }
  
  .h3 {
    @apply xl:text-2xl text-lg;
  }
  
  .h4 {
    @apply xl:text-xl text-base;
  }
  
  /* Custom gradients */
  .bg-gradient-primary {
    @apply bg-gradient-to-tr from-primary to-primary-400;
  }
  
  .bg-gradient-success {
    @apply bg-gradient-to-tr from-green-600 to-green-400;
  }
}

@layer utilities {
  /* Hide scrollbar */
  .scrollbar-hidden::-webkit-scrollbar {
    display: none;
  }
  
  .scrollbar-hidden {
    scrollbar-width: none;
  }
  
  /* Smooth transitions */
  .translate-animation {
    @apply transition-transform duration-300 translate-x-1 group-hover:translate-x-2;
  }
}
```

---

## 🔐 Authentication & Authorization

### 1. HOC Pattern (withAuth)

```typescript
// ✅ Good - Higher Order Component untuk authentication
// app/(root)/hoc/withAuth.tsx
"use client";

import { useEffect, useState } from "react";
import { useRouter } from "next/navigation";
import { getCookie } from "cookies-next";
import { SITE_COOKIES } from "@/lib/constant";

type AllowedApp = "kerja-praktek" | "tugas-akhir" | "bimbingan-karir" | "alumni";

const withAuth = <P extends object>(
  WrappedComponent: React.ComponentType<P>,
  allowedApp?: AllowedApp
) => {
  const WithAuthComponent: React.FC<P> = (props) => {
    const router = useRouter();
    const [isAuthorized, setIsAuthorized] = useState(false);

    useEffect(() => {
      const checkAuth = async () => {
        const token = getCookie(SITE_COOKIES.TOKEN);
        const userRole = getCookie(SITE_COOKIES.ROLE);

        // Check if user is authenticated
        if (!token || !userRole) {
          router.replace("/login");
          return;
        }

        // Check if user has access to specific app
        if (allowedApp) {
          const hasAccess = await checkAppAccess(userRole, allowedApp);
          if (!hasAccess) {
            router.replace("/unauthorized");
            return;
          }
        }

        setIsAuthorized(true);
      };

      checkAuth();
    }, [router]);

    if (!isAuthorized) {
      return (
        <div className="flex items-center justify-center min-h-screen">
          <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-primary"></div>
        </div>
      );
    }

    return <WrappedComponent {...props} />;
  };

  WithAuthComponent.displayName = `WithAuth(${
    WrappedComponent.displayName || WrappedComponent.name || "Component"
  })`;

  return WithAuthComponent;
};

export default withAuth;
```
---

## 📊 Data Fetching Patterns

### 1. Using SWR for Client-Side Data Fetching

```typescript
// ✅ Good - Custom hook dengan SWR
// hooks/use-api.ts
import useSWR from "swr";
import { API_URL } from "@/lib/constant";
import { configureHeaders } from "@/api/index";

export const fetcher = async (url: string) => {
  const headers = configureHeaders();
  const response = await fetch(url, { headers });
  
  if (!response.ok) {
    throw new Error(`Failed to fetch: ${response.statusText}`);
  }
  
  return response.json();
};

export const useApiData = <T>(endpoint: string) => {
  const { data, error, isLoading, mutate } = useSWR<T>(
    `${API_URL}${endpoint}`,
    fetcher,
    {
      revalidateOnFocus: false,
      revalidateOnReconnect: false,
    }
  );

  return {
    data,
    error,
    isLoading,
    mutate,
  };
};

// Usage example
export const useDashboardData = () => {
  return useApiData<DashboardData>("/kp/koor-kp");
};
```

### 2. Server-Side Data Fetching

```typescript
// ✅ Good - Server component dengan direct API call
import { MahasiswaService } from "@/api/kerja-praktek";
import MahasiswaTable from "./_components/table";

interface PageProps {
  searchParams: {
    page?: string;
    search?: string;
    periode?: string;
  };
}

export default async function DaftarMahasiswaPage({ searchParams }: PageProps) {
  const page = Number(searchParams.page) || 1;
  const search = searchParams.search || "";
  const periode = Number(searchParams.periode) || 0;

  try {
    const response = await MahasiswaService.getAllMahasiswa(
      page,
      10,
      search,
      periode
    );

    return (
      <div className="space-y-4">
        <MahasiswaTable 
          data={response.data} 
          totalPages={response.meta.totalPages}
        />
      </div>
    );
  } catch (error) {
    return (
      <div className="text-center text-red-600">
        Error loading data: {error.message}
      </div>
    );
  }
}
```

---

## 🎨 UI Components Pattern

### 1. shadcn/ui Integration

```typescript
// ✅ Good - Using shadcn/ui components consistently
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
} from "@/components/ui/dialog";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import * as z from "zod";

const formSchema = z.object({
  nama_gelombang: z.string().min(1, "Nama gelombang harus diisi"),
  tgl_awal: z.string().min(1, "Tanggal awal harus diisi"),
  tgl_akhir: z.string().min(1, "Tanggal akhir harus diisi"),
});

type FormValues = z.infer<typeof formSchema>;

export const AddGelombangDialog = ({ onSubmit, isOpen, onOpenChange }) => {
  const form = useForm<FormValues>({
    resolver: zodResolver(formSchema),
    defaultValues: {
      nama_gelombang: "",
      tgl_awal: "",
      tgl_akhir: "",
    },
  });

  const handleSubmit = (values: FormValues) => {
    onSubmit(values);
    form.reset();
  };

  return (
    <Dialog open={isOpen} onOpenChange={onOpenChange}>
      <DialogTrigger asChild>
        <Button>Tambah Gelombang</Button>
      </DialogTrigger>
      <DialogContent className="sm:max-w-[425px]">
        <DialogHeader>
          <DialogTitle>Tambah Gelombang Sidang</DialogTitle>
          <DialogDescription>
            Isi form di bawah untuk menambah gelombang sidang baru
          </DialogDescription>
        </DialogHeader>
        <form onSubmit={form.handleSubmit(handleSubmit)}>
          <div className="grid gap-4 py-4">
            <div className="grid gap-2">
              <Label htmlFor="nama_gelombang">Nama Gelombang</Label>
              <Input
                id="nama_gelombang"
                {...form.register("nama_gelombang")}
              />
              {form.formState.errors.nama_gelombang && (
                <p className="text-sm text-red-600">
                  {form.formState.errors.nama_gelombang.message}
                </p>
              )}
            </div>
            <div className="grid gap-2">
              <Label htmlFor="tgl_awal">Tanggal Awal</Label>
              <Input
                id="tgl_awal"
                type="date"
                {...form.register("tgl_awal")}
              />
            </div>
            <div className="grid gap-2">
              <Label htmlFor="tgl_akhir">Tanggal Akhir</Label>
              <Input
                id="tgl_akhir"
                type="date"
                {...form.register("tgl_akhir")}
              />
            </div>
          </div>
          <DialogFooter>
            <Button type="button" variant="outline" onClick={() => onOpenChange(false)}>
              Batal
            </Button>
            <Button type="submit">Simpan</Button>
          </DialogFooter>
        </form>
      </DialogContent>
    </Dialog>
  );
};
```

### 2. Data Table Pattern

```typescript
// ✅ Good - Reusable data table dengan TanStack Table
"use client";

import {
  ColumnDef,
  flexRender,
  getCoreRowModel,
  useReactTable,
} from "@tanstack/react-table";
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from "@/components/ui/table";
import type { Pengajuan } from "@/types/kerja-praktek/pengajuan";

interface SubmissionListProps {
  data: Pengajuan[];
  columns: ColumnDef<Pengajuan>[];
}

export const SubmissionList: React.FC<SubmissionListProps> = ({
  data,
  columns,
}) => {
  const table = useReactTable({
    data,
    columns,
    getCoreRowModel: getCoreRowModel(),
  });

  return (
    <div className="rounded-md border">
      <Table>
        <TableHeader>
          {table.getHeaderGroups().map((headerGroup) => (
            <TableRow key={headerGroup.id}>
              {headerGroup.headers.map((header) => (
                <TableHead key={header.id}>
                  {header.isPlaceholder
                    ? null
                    : flexRender(
                        header.column.columnDef.header,
                        header.getContext()
                      )}
                </TableHead>
              ))}
            </TableRow>
          ))}
        </TableHeader>
        <TableBody>
          {table.getRowModel().rows?.length ? (
            table.getRowModel().rows.map((row) => (
              <TableRow
                key={row.id}
                data-state={row.getIsSelected() && "selected"}
              >
                {row.getVisibleCells().map((cell) => (
                  <TableCell key={cell.id}>
                    {flexRender(cell.column.columnDef.cell, cell.getContext())}
                  </TableCell>
                ))}
              </TableRow>
            ))
          ) : (
            <TableRow>
              <TableCell colSpan={columns.length} className="h-24 text-center">
                Tidak ada data.
              </TableCell>
            </TableRow>
          )}
        </TableBody>
      </Table>
    </div>
  );
};
```
---

## 🚀 Performance Best Practices

### 1. Component Optimization

```typescript
// ✅ Good - Memoization untuk expensive operations
import { useMemo, useCallback } from "react";

export const MahasiswaList = ({ data, onSelect }) => {
  // Memoize filtered data
  const filteredData = useMemo(() => {
    return data.filter(item => item.status === "active");
  }, [data]);

  // Memoize callback
  const handleSelect = useCallback((id: number) => {
    onSelect(id);
  }, [onSelect]);

  return (
    <div>
      {filteredData.map(item => (
        <div key={item.id} onClick={() => handleSelect(item.id)}>
          {item.nama}
        </div>
      ))}
    </div>
  );
};
```

### 2. Dynamic Imports

```typescript
// ✅ Good - Code splitting untuk heavy components
import dynamic from "next/dynamic";

const MonitoringSidangTable = dynamic(
  () => import("./_components/monitoring-sidang/columns"),
  {
    loading: () => <TableSkeleton />,
    ssr: false,
  }
);
```

### 3. Image Optimization

```typescript
// ✅ Good - Using next/image
import Image from "next/image";

export const UserAvatar = ({ src, alt }) => {
  return (
    <Image
      src={src || "/default-avatar.png"}
      alt={alt}
      width={40}
      height={40}
      className="rounded-full"
      priority={false}
    />
  );
};
```
---

## ✅ Code Review Checklist

### Kerja Praktek Module Specific

- [ ] **Type Safety**
  - [ ] All API responses have proper TypeScript types
  - [ ] Component props are properly typed
  - [ ] No `any` types used without justification

- [ ] **Error Handling**
  - [ ] API calls have try-catch blocks
  - [ ] User-friendly error messages displayed
  - [ ] Loading states implemented
  - [ ] Network errors handled gracefully

- [ ] **Authentication & Authorization**
  - [ ] `withAuth` HOC applied to protected pages
  - [ ] Role-based access control implemented
  - [ ] Token validation in place
  - [ ] Unauthorized access redirects properly

- [ ] **Data Management**
  - [ ] SWR used for client-side data fetching
  - [ ] Data mutations trigger revalidation
  - [ ] Optimistic updates where appropriate
  - [ ] Stale data handling implemented

- [ ] **UI/UX**
  - [ ] shadcn/ui components used consistently
  - [ ] Responsive design (mobile, tablet, desktop)
  - [ ] Loading skeletons for async operations
  - [ ] Empty states handled
  - [ ] Success/error toasts displayed

- [ ] **Performance**
  - [ ] Components memoized where needed
  - [ ] Heavy operations optimized
  - [ ] Images optimized with next/image
  - [ ] Code splitting applied to large components

- [ ] **Code Quality**
  - [ ] Follows naming conventions
  - [ ] Proper file structure
  - [ ] Comments for complex logic
  - [ ] No console.log in production
  - [ ] Formatted with Prettier

- [ ] **Accessibility**
  - [ ] Semantic HTML used
  - [ ] ARIA labels where needed
  - [ ] Keyboard navigation supported
  - [ ] Color contrast meets standards

---

## 📚 Additional Resources

### Key Technologies

- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **UI Components**: shadcn/ui
- **State Management**:  SWR
- **Form Handling**: React Hook Form + Zod
- **HTTP Client**: Fetch API
- **Icons**: Lucide React

### Useful Links

- [Next.js Documentation](https://nextjs.org/docs)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [shadcn/ui Documentation](https://ui.shadcn.com/)
- [SWR Documentation](https://swr.vercel.app/)
- [React Hook Form](https://react-hook-form.com/)

---

## 🔄 Version History

- **v1.0.0** (November 2025) - Initial coding standards for Kerja Praktek module

---

**Note**: This document is living and should be updated as the project evolves and new patterns emerge.