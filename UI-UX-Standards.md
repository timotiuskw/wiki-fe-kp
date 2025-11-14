# 🎨 Standar UI/UX & Pustaka Komponen

**Versi Dokumen:** 1.0  
**Terakhir Diperbarui:** 12 November 2025

---

## 🧭 Filosofi Desain

- **Bersih & Minimalis** — Tanpa elemen dekoratif yang berlebihan, fokus pada penyajian data.  
- **Mudah Dipahami** — Pengguna langsung mengerti fungsi suatu elemen tanpa memerlukan tooltip tambahan.  
- **Konsisten** — Tampilan dan perilaku antarmuka seragam di seluruh aplikasi.  
- **Responsif & Cepat** — Tidak ada pemuatan ulang halaman penuh, hanya pembaruan sebagian melalui mekanisme data dinamis.

---

## 🧰 Teknologi yang Digunakan

### **Frontend**
- **SWR 2.3.3** — Menyediakan interaksi data dinamis dan real-time tanpa perlu memuat ulang halaman.  
- **Tailwind CSS 3.4.1** — Framework berbasis utilitas untuk membuat desain cepat, konsisten, dan mudah disesuaikan.  
- **React 18.3.1** — Library UI berbasis komponen yang efisien dan mudah dikelola.  
- **Shadcn 2.3.0** — Kumpulan komponen siap pakai berbasis Tailwind dengan desain modern dan fleksibel.  
- **lucide-react 0.475.0** — Kumpulan ikon vektor ringan dan konsisten untuk kebutuhan UI.  
- **Web Components** — Elemen UI yang dapat digunakan kembali dengan isolasi gaya dan logika mandiri.

---

## ⚙️ Prinsip Utama

- **Server-Side Rendering (SSR)** — Konten dirender di sisi server untuk meningkatkan performa awal, kompatibilitas SEO, dan pengalaman pengguna yang lebih cepat.  
- **Client-Side Hydration** — Setelah SSR, komponen diaktifkan kembali di sisi klien untuk mendukung interaksi tanpa memuat ulang halaman.  
- **Modular Component Architecture** — Setiap elemen UI dibangun sebagai komponen independen agar mudah digunakan kembali, diuji, dan dirawat.

## Color Palette & Branding

Reference : https://tailwindcss.com/docs/colors

```css
/* Primary Colors */
--primary-50:  #F1F7FE;
--primary-100: #E2EEFC;
--primary-200: #BFDBF8;
--primary-300: #86BEF3;
--primary-400: #469DEA;
--primary-500: #1E80D9;
--primary-600: #1063B9;   /* Main Primary */
--primary-700: #0E4D91;
--primary-800: #10447C;
--primary-900: #133A67;
--primary-950: #0D2544;

/* Secondary Colors */
--secondary-50:  #FEFAEC;
--secondary-100: #FCEEC9;
--secondary-200: #F8D8BF;
--secondary-300: #F4BD45;  /* Main Secondary */
--secondary-400: #F2AB2D;
--secondary-500: #EB8B15;
--secondary-600: #D0670F;
--secondary-700: #AD4710;
--secondary-800: #8D3713;
--secondary-900: #742E13;
--secondary-950: #421606;

/* Tertiary Colors */
--orange-50:  #FFF7ED;
--orange-100: #FFEDD5;
--orange-200: #FED7AA;
--orange-300: #FDBA74;
--orange-400: #FB923C;
--orange-500: #F97316;
--orange-600: #EA580C;
--orange-700: #C2410C;
--orange-800: #9A3412;
--orange-900: #7C2D12;
--orange-950: #431407;
```

**Usage:**
- Body Text: text-base text-gray-700
- Muted Text: text-gray-50
- Line Height: leading-relaxed (opsional)
---

## Typography

```css
/* Font Family */
font-family: Inter;

/* Size Scale */
--text-xs: 12px              /* Small labels, hints */
--text-sm: 14px              /* Regular small text */
--text-base: 16px            /* Default body text */
--text-lg: 18px              /* Section headers */
--text-xl: 20px              /* Page titles */
--text-2xl: 24px             /* Main headings */

/* Font Weights */
--font-normal: 400           /* Body text */
--font-medium: 500           /* Semi-bold labels */
--font-semibold: 600         /* Headers */
--font-bold: 700             /* Strong emphasis */
```

---

## Layout & Spacing

**Container Width:**
```css
/* Mobile (default) */
width: 100%;
padding: 0 1rem;

/* Tablet (768px+) */
max-width: 1024px;
margin: 0 auto;

/* Desktop (1280px+) */
max-width: 1280px;
margin: 0 auto;
```

**Spacing Scale (8px base unit):**
```
Gunakan kelipatan genap : 2px, 4px, 6px, 8px, dst.
```

**Grid System:**
- Mobile: 1 column
- Tablet: 2 columns
- Desktop: 3-4 columns

---

## Components Library

### 1. Side Bar

```html
"use client";

import * as React from "react";
import { NavUser } from "@/components/nav-user";

import {
  Sidebar,
  SidebarContent,
  SidebarFooter,
  SidebarHeader,
  SidebarRail,
} from "@/components/ui/sidebar";
import Image from "next/image";
import { AppSwitcher } from "./app-switcher";

interface AppSidebarProps {
  sidebarContent: React.ReactNode;
}

export const AppSidebar = React.memo(
  ({
    sidebarContent,
    ...props
  }: AppSidebarProps & React.ComponentProps<typeof Sidebar>) => {
    return (
      <Sidebar collapsible="icon" variant="inset" {...props}>
        <SidebarHeader>
          {/* Logo expanded - hidden when collapsed */}
          <Image
            src={"/assets/logo-sti.png"}
            alt="Logo STI"
            className="mb-4 mr-auto ml-2 object-contain group-data-[collapsible=icon]:hidden"
            width={150}
            height={33}
          />
          {/* Logo collapsed - only shown when collapsed */}
          <Image
            src={"/assets/logo-sti-tk.png"}
            alt="Logo STI"
            className="mb-4 mr-auto object-contain hidden group-data-[collapsible=icon]:block"
            width={33}
            height={33}
          />
          <AppSwitcher />
        </SidebarHeader>
        <SidebarContent>{sidebarContent}</SidebarContent>
        <SidebarFooter>
          <NavUser />
        </SidebarFooter>
        <SidebarRail />
      </Sidebar>
    );
  }
);

AppSidebar.displayName = "AppSidebar";

```

### 2. App Switcher

```html
"use client";

import * as React from "react";
import {
  Briefcase,
  GraduationCap,
  BookCheck,
  Users,
  ChevronsUpDown,
  ShieldCheck,
} from "lucide-react";
import { usePathname } from "next/navigation";

import {
  SidebarMenu,
  SidebarMenuButton,
  SidebarMenuItem,
} from "@/components/ui/sidebar";
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuLabel,
  DropdownMenuTrigger,
} from "@/components/ui/dropdown-menu";
import { useSidebar } from "@/components/ui/sidebar";
import { useProfile } from "@/context/profileUseContext";
import { Role } from "@/types/role";

interface Team {
  name: string;
  url: string;
  logo: React.ComponentType<{ className?: string }>;
  color: string;
  textcolor: string;
  permission?: string;
}

const getColorClasses = (color: string) => {
  const colorMap = {
    orange: {
      bg: "bg-orange-50",
      border: "border-orange-200",
      text: "text-orange-600",
      icon: "text-orange-500",
    },
    blue: {
      bg: "bg-blue-50",
      border: "border-blue-200",
      text: "text-blue-600",
      icon: "text-blue-500",
    },
    yellow: {
      bg: "bg-yellow-50",
      border: "border-yellow-200",
      text: "text-yellow-600",
      icon: "text-yellow-500",
    },
    green: {
      bg: "bg-green-50",
      border: "border-green-200",
      text: "text-green-600",
      icon: "text-green-500",
    },
    purple: {
      bg: "bg-purple-50",
      border: "border-purple-200",
      text: "text-purple-600",
      icon: "text-purple-500",
    },
  };
  return colorMap[color as keyof typeof colorMap] || colorMap.blue;
};

const teamsData: Team[] = [
  {
    name: "Admin",
    url: "/admin",
    logo: ShieldCheck,
    color: "purple",
    textcolor: "text-purple-500",
    permission: "sti",
  },
  {
    name: "Tugas Akhir",
    url: "/tugas-akhir",
    logo: BookCheck,
    color: "orange",
    textcolor: "text-orange-500",
    permission: "tugas-akhir",
  },
  {
    name: "Kerja Praktek",
    url: "/kerja-praktek",
    logo: Briefcase,
    color: "blue",
    textcolor: "text-blue-500",
    permission: "kerja-praktek",
  },
  {
    name: "Bimbingan Karir",
    url: "/bimbingan-karir",
    logo: GraduationCap,
    color: "yellow",
    textcolor: "text-yellow-500",
    permission: "bimbingan-karir",
  },
  {
    name: "Alumni",
    url: "/alumni",
    logo: Users,
    color: "green",
    textcolor: "text-green-500",
    permission: "alumni",
  },
];

export function AppSwitcher() {
  const { isMobile } = useSidebar();
  const { profile } = useProfile();
  const role: Role = profile?.roles as Role;
  const permission = profile?.permissions;
  const hasPermission = (team: Team) => {
    if (!team.permission) return true;
    if (permission?.includes(team.permission)) return true;
    return false;
  };

  const visibleTeams = teamsData.filter((team) => {
    if (team.permission === "sti" && !permission?.includes("sti")) {
      return false; // Hide admin menu
    }
    return true;
  });

  const pathname = usePathname();

  const activeTeam =
    visibleTeams.find((team) => pathname.startsWith(team.url)) ||
    visibleTeams[0];

  return (
    <SidebarMenu>
      <SidebarMenuItem>
        <DropdownMenu>
          <DropdownMenuTrigger asChild>
            <SidebarMenuButton
              size="lg"
              className="data-[state=open]:bg-gray-400/5 data-[state=open]:text-sidebar-accent-foreground border bg-white "
            >
              {activeTeam ? (
                <>
                  <div
                    className={`flex aspect-square size-8 items-center justify-center rounded-lg ${
                      activeTeam.color === "orange"
                        ? "bg-gradient-tertiary"
                        : activeTeam.color === "blue"
                        ? "bg-gradient-primary"
                        : activeTeam.color === "yellow"
                        ? "bg-gradient-secondary"
                        : "bg-gradient-purple"
                    } text-sidebar-primary-foreground`}
                  >
                    <activeTeam.logo className="size-4" />
                  </div>
                  <div className="grid flex-1 text-left text-sm leading-tight">
                    <span className="truncate font-semibold">
                      {activeTeam.name}
                    </span>
                    <span className="truncate text-xs capitalize">{role}</span>
                  </div>
                </>
              ) : (
                <span>Pilih Layanan</span>
              )}
              <ChevronsUpDown className="ml-auto" />
            </SidebarMenuButton>
          </DropdownMenuTrigger>
          <DropdownMenuContent
            className="w-[--radix-dropdown-menu-trigger-width] min-w-56 rounded-lg shadow-sm"
            align="start"
            side={isMobile ? "bottom" : "right"}
            sideOffset={4}
          >
            <DropdownMenuLabel className="text-xs text-muted-foreground">
              Layanan Aplikasi
            </DropdownMenuLabel>
            {visibleTeams.length > 0 ? (
              visibleTeams.map((team) => {
                const isActive = pathname.startsWith(team.url);
                const colorClasses = getColorClasses(team.color);
                return (
                  <DropdownMenuItem
                    key={team.name}
                    onClick={() => {
                      if (hasPermission(team)) window.location.href = team.url;
                    }}
                    className={`flex items-center gap-2 p-2 w-full rounded-md cursor-pointer ${
                      isActive ? "font-semibold" : "hover:bg-gray-50"
                    }`}
                    disabled={!hasPermission(team)}
                  >
                    <div
                      className={`flex size-6 items-center justify-center rounded-sm border ${colorClasses.bg} ${colorClasses.border}`}
                    >
                      <team.logo
                        className={`size-4 shrink-0 ${colorClasses.icon}`}
                      />
                    </div>
                    {team.name}
                  </DropdownMenuItem>
                );
              })
            ) : (
              <DropdownMenuItem disabled>
                Tidak ada layanan tersedia
              </DropdownMenuItem>
            )}
          </DropdownMenuContent>
        </DropdownMenu>
      </SidebarMenuItem>
    </SidebarMenu>
  );
}

```

### 3. Confirmation Modal

```html
"use client";

import { Button } from "@/components/ui/button";
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
} from "@/components/ui/dialog";
import { Textarea } from "@/components/ui/textarea";

interface ConfirmationModalProps {
  open: boolean;
  setOpen: (open: boolean) => void;
  onConfirm: () => void;
  type?: "accept" | "reject" | "delete" | "default";
  title?: string;
  description?: string;
  confirmText?: string;
  cancelText?: string;
  placeholder?: string;
  reason?: string;
  setReason?: (reason: string) => void;
  children?: React.ReactNode;
}

export function ConfirmationModal({
  open,
  setOpen,
  onConfirm,
  type = "default",
  title,
  description,
  confirmText,
  cancelText = "Batal",
  placeholder,
  reason,
  setReason,
  children,
}: ConfirmationModalProps) {
  const defaultTitles = {
    default: "Konfirmasi",
    accept: "Konfirmasi Penerimaan",
    reject: "Alasan Penolakan",
    delete: "Konfirmasi Penghapusan",
  };

  const defaultDescriptions = {
    default: "Apakah Anda yakin untuk menyimpan perubahan?",
    accept:
      "Apakah Anda yakin ingin menerima pengajuan mahasiswa ini? Tindakan ini tidak dapat diubah setelah dikonfirmasi.",
    reject: "Berikan alasan mengapa pengajuan mahasiswa ini ditolak.",
    delete:
      "Apakah Anda yakin ingin menghapus data ini? Tindakan ini tidak dapat diurungkan.",
  };

  const defaultConfirmTexts = {
    default: "Simpan Perubahan",
    accept: "Ya, Terima",
    reject: "Tolak Pengajuan",
    delete: "Hapus",
  };

  return (
    <Dialog open={open} onOpenChange={setOpen}>
      <DialogContent className="sm:max-w-md">
        <DialogHeader>
          <DialogTitle>{title || defaultTitles[type]}</DialogTitle>
          <DialogDescription>
            {description || defaultDescriptions[type]}
          </DialogDescription>
        </DialogHeader>

        {type === "reject" && setReason && (
          <div className="space-y-4">
            <Textarea
              placeholder={placeholder || "Masukkan alasan penolakan..."}
              value={reason}
              onChange={(e) => setReason(e.target.value)}
              className="min-h-[100px] "
            />
          </div>
        )}

        {children}

        <DialogFooter>
          <Button variant="outline" onClick={() => setOpen(false)}>
            {cancelText}
          </Button>
          <Button
            variant={
              type === "reject" || type === "delete" ? "destructive" : "default"
            }
            onClick={onConfirm}
          >
            {confirmText || defaultConfirmTexts[type]}
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  );
}
```
### 🧩 Props `ConfirmationModal`

- **open** (`boolean`) — Menentukan apakah modal terbuka atau tertutup.  
- **setOpen** (`(open: boolean) => void`) — Fungsi untuk mengubah status modal.  
- **onConfirm** (`() => void`) — Dipanggil saat tombol konfirmasi ditekan.  
- **type** (`"accept" | "reject" | "delete" | "default"`, default: `"default"`) — Jenis modal yang menentukan teks, judul, dan warna tombol.  
- **title** (`string`) — Judul modal kustom.  
- **description** (`string`) — Deskripsi modal kustom.  
- **confirmText** (`string`) — Teks tombol konfirmasi.  
- **cancelText** (`string`, default: `"Batal"`) — Teks tombol pembatalan.  
- **placeholder** (`string`, default: `"Masukkan alasan penolakan..."`) — Placeholder untuk textarea (khusus `type="reject"`).  
- **reason** (`string`) — Nilai alasan penolakan (untuk `type="reject"`).  
- **setReason** (`(reason: string) => void`) — Setter untuk memperbarui alasan penolakan.  
- **children** (`React.ReactNode`) — Elemen tambahan yang bisa disisipkan di dalam modal.

### 4. CustomSolidTabs

```html
import { Tabs, TabsList, TabsTrigger } from "./ui/tabs";

interface TabItem {
  status: string;
  label: string;
  icon?: React.ComponentType<{ className?: string }>;
}

interface TabsProps {
  tabs: TabItem[];
  activeTab?: string;
  onTabChange: (status: string) => void;
}

export function CustomSolidTabs({ tabs, activeTab, onTabChange }: TabsProps) {
  return (
    <Tabs
      defaultValue={activeTab ?? tabs[0]?.status}
      onValueChange={onTabChange}
      className="!h-full"
    >
      <TabsList className="space-x-2">
        {tabs.map((tab) => (
          <TabsTrigger
            key={tab.status}
            onClick={() => onTabChange(tab.status)}
            value={tab.status}
            className="border data-[state=active]:text-white data-[state=active]:shadow-none data-[state=active]:border-primary data-[state=active]:bg-primary bg-white rounded-lg p-1.5 !px-4 hover:text-primary"
          >
            {tab.icon && <tab.icon className="mr-2 h-4 w-4" />}
            {tab.label}
          </TabsTrigger>
        ))}
      </TabsList>
    </Tabs>
  );
}

```

**Contoh Penggunaan:**

```
const tabs = [
    { status: "all", label: "Semua", icon: Users },
    { status: "pengajuan", label: "Pengajuan", icon: User },
    { status: "logbook", label: "Logbook", icon: FileText },
    { status: "pengajuan-sidang", label: "Pengajuan Sidang", icon: ListChecks },
    { status: "sidang", label: "Sidang", icon: Calendar },
]

const [activeTab, setActiveTab] = useState("all")

const handleTabChange = (status: string) => {
    setActiveTab(status)
}

<CustomSolidTabs tabs={tabs} activeTab={activeTab} onTabChange={handleTabChange} />
```

### 🧩 Props `CustomSolidTabs`

- **tabs** (`{ status: string; label: string; icon?: React.ComponentType }[]`)  
  Daftar tab yang akan ditampilkan.  
  - `status`: nilai unik untuk setiap tab (digunakan untuk identifikasi).  
  - `label`: teks yang ditampilkan di tab.  
  - `icon` *(opsional)*: komponen ikon React yang ditampilkan di samping label.  

- **activeTab** (`string`, opsional)  
  Menentukan tab yang sedang aktif. Jika tidak diberikan, tab pertama akan digunakan sebagai default.  

- **onTabChange** (`(status: string) => void`)  
  Fungsi callback yang dipanggil setiap kali tab diklik atau diganti.  

### 5. Custom Tabs

```html
import { Badge } from "./ui/badge";

interface TabItem {
  status: string;
  label: string;
  icon?: React.ComponentType<{ className?: string }>;
  count?: number;
}

interface TabsProps {
  tabs: TabItem[];
  activeTab: string;
  onTabChange: (status: string) => void;
}

export function CustomTabs({ tabs, activeTab, onTabChange }: TabsProps) {
  return (
    <div className="w-full border-b">
      <div className="flex overflow-x-auto">
        {tabs.map((tab) => (
          <button
            key={tab.status}
            onClick={() => onTabChange(tab.status)}
            className={`flex items-center px-4 py-2 text-sm font-medium transition-colors relative ${
              activeTab === tab.status
                ? "text-primary border-b-2 border-primary"
                : "text-muted-foreground hover:text-primary"
            }`}
          >
            {tab.icon && <tab.icon className="mr-2 h-4 w-4" />}
            {tab.label}
            {tab.count !== undefined && tab.count > 0 && (
              <Badge
                variant="secondary"
                className="ml-2 size-5 px-2 flex justify-center items-center"
              >
                {tab.count}
              </Badge>
            )}
          </button>
        ))}
      </div>
    </div>
  );
}
```

**Contoh Penggunaan:**

```
const tabs = [
    { status: "all", label: "Semua", icon: Users },
    { status: "pengajuan", label: "Pengajuan", icon: User },
    { status: "logbook", label: "Logbook", icon: FileText },
    { status: "pengajuan-sidang", label: "Pengajuan Sidang", icon: ListChecks },
    { status: "sidang", label: "Sidang", icon: Calendar },
]

const [activeTab, setActiveTab] = useState("all")

const handleTabChange = (status: string) => {
    setActiveTab(status)
}

<CustomTabs tabs={tabs} activeTab={activeTab} onTabChange={handleTabChange} />
```

### 🧩 Props `CustomTabs`

- **tabs** (`{ status: string; label: string; icon?: React.ComponentType }[]`)  
  Daftar tab yang akan ditampilkan.  
  - `status`: nilai unik untuk setiap tab (digunakan untuk identifikasi).  
  - `label`: teks yang ditampilkan di tab.  
  - `icon` *(opsional)*: komponen ikon React yang ditampilkan di samping label.  

- **activeTab** (`string`, opsional)  
  Menentukan tab yang sedang aktif. Jika tidak diberikan, tab pertama akan digunakan sebagai default.  

- **onTabChange** (`(status: string) => void`)  
  Fungsi callback yang dipanggil setiap kali tab diklik atau diganti.  

### 6. Dashboard Header

```html
"use client";

import React from "react";
import { SidebarTrigger } from "./ui/sidebar";
import { Separator } from "./ui/separator";
import {
Breadcrumb,
BreadcrumbItem,
BreadcrumbLink,
BreadcrumbList,
BreadcrumbSeparator,
BreadcrumbPage,
} from "./ui/breadcrumb";

interface DashboardHeader {
breadcrumbItems: { name: string; url: string }[];
titleItems?: { title?: string; subtitle?: string }[];
}

const DashboardHeader = ({ breadcrumbItems, titleItems }: DashboardHeader) => {
return (
    <>
    <header className="flex items-center">
        <SidebarTrigger className="" />
        <Separator orientation="vertical" className="mr-2 h-4" />
        <Breadcrumb>
        <BreadcrumbList>
            {breadcrumbItems.map((item, index) => {
            const isLast = index === breadcrumbItems.length - 1;

            return (
                <React.Fragment key={index}>
                <BreadcrumbItem>
                    {isLast ? (
                    <BreadcrumbPage className="bg-sidebar border p-1 px-2 rounded-lg flex items-center gap-1">
                        {/* {item.icon && <item.icon className="size-4" />} */}
                        {item.name}
                    </BreadcrumbPage>
                    ) : (
                    <BreadcrumbLink href={item.url}>
                        {item.name}
                    </BreadcrumbLink>
                    )}
                </BreadcrumbItem>
                {index < breadcrumbItems.length - 1 && (
                    <BreadcrumbSeparator />
                )}
                </React.Fragment>
            );
            })}
        </BreadcrumbList>
        </Breadcrumb>
    </header>
    <Separator className="w-[calc(100%+2rem)] -mx-4 mt-4" />
    <header className="my-4">
        {titleItems?.map((item, index) => (
        <div key={index}>
            <h2 className="text-xl">{item.title}</h2>
            <p className="text-sm text-muted-foreground">{item.subtitle}</p>
        </div>
        ))}
    </header>
    </>
);
};

export default DashboardHeader;
```

### 🧩 Props `DashboardHeader`

- **breadcrumbItems** (`{ name: string; url: string }[]`)  
  Daftar item breadcrumb yang ditampilkan di bagian atas header.  
  - `name`: Nama atau label breadcrumb yang ditampilkan.  
  - `url`: Tautan tujuan untuk breadcrumb (tidak digunakan pada item terakhir).  

- **titleItems** (`{ title?: string; subtitle?: string }[]`, opsional)  
  Daftar judul dan subjudul yang ditampilkan di bawah breadcrumb.  
  - `title`: Judul utama halaman atau section.  
  - `subtitle`: Deskripsi singkat atau keterangan tambahan di bawah judul.  

---

### 7. Data Table

```html
"use client";

import type { ColumnDef } from "@tanstack/react-table";
import {
  flexRender,
  getCoreRowModel,
  useReactTable,
} from "@tanstack/react-table";

import { cn } from "@/lib/utils";
import { Skeleton } from "@/components/ui/skeleton";
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from "@/components/ui/table";
import PaginationControls from "./pagination-control";

interface DataTableProps<TData> {
  columns: ColumnDef<TData>[];
  data: TData[];
  pagination?: {
    currentPage: number;
    lastPage: number;
    limit: number;
    total: number;
  };
  loading?: boolean;
}

export function DataTable<TData>({
  columns,
  data,
  pagination,
  loading = false,
}: DataTableProps<TData>) {
  const table = useReactTable({
    data,
    columns,
    getCoreRowModel: getCoreRowModel(),
  });

  return (
    <div>
      <div className="rounded-md border overflow-x-auto">
        <Table className="min-w-full">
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
            {loading ? (
              Array.from({ length: pagination?.limit || 0 }).map((_, index) => (
                <TableRow
                  key={index}
                  className={cn("h-12", index % 2 === 0 ? "bg-muted/50" : "")}
                >
                  {columns.map((column, colIndex) => (
                    <TableCell key={colIndex}>
                      <Skeleton
                        className={cn(
                          "h-4 rounded bg-muted",
                          column.id === "actions"
                            ? "w-12"
                            : column.id === "code"
                            ? "w-24"
                            : "w-48"
                        )}
                      />
                    </TableCell>
                  ))}
                </TableRow>
              ))
            ) : table.getRowModel().rows?.length ? (
              table.getRowModel().rows.map((row, index) => (
                <TableRow
                  key={row.id}
                  data-state={row.getIsSelected() && "selected"}
                  className={cn("h-12", index % 2 === 0 ? "bg-muted/50" : "")}
                >
                  {row.getVisibleCells().map((cell) => (
                    <TableCell key={cell.id}>
                      {flexRender(
                        cell.column.columnDef.cell,
                        cell.getContext()
                      )}
                    </TableCell>
                  ))}
                </TableRow>
              ))
            ) : (
              <TableRow>
                <TableCell
                  colSpan={columns.length}
                  className="h-24 text-center"
                >
                  No results.
                </TableCell>
              </TableRow>
            )}
          </TableBody>
        </Table>
      </div>
      {pagination && (
        <PaginationControls
          currentPage={pagination.currentPage}
          lastPage={pagination.lastPage}
          total={pagination.total}
        />
      )}
    </div>
  );
}
```

**Contoh Penggunaan:**

```
interface Dosen {
  id?: number
  npp?: string
}

const Columns = (): ColumnDef<Dosen>[] => {
  return [
    {
      accessorKey: "id",
      header: "ID",
    },
    {
      accessorKey: "npp",
      header: "NPP",
    },
  ]
}

<DataTable
    columns={Columns()}
    data={daftarDosen}
    loading={false}
    pagination={{
        currentPage: page,
        lastPage: totalPages,
        limit: perPage,
        total: totalData,
    }}
/>
```

### 🧩 Props `DataTable`

- **columns** (`ColumnDef<TData>[]`)  
  Daftar definisi kolom untuk tabel. Digunakan oleh `@tanstack/react-table` untuk menentukan header, cell, dan konfigurasi kolom lainnya.  

- **data** (`TData[]`)  
  Data yang akan ditampilkan di dalam tabel. Setiap objek dalam array mewakili satu baris.  

- **pagination** (`object`, opsional)  
  Objek konfigurasi pagination yang berisi:  
  - `currentPage` (`number`) — Halaman saat ini.  
  - `lastPage` (`number`) — Jumlah total halaman.  
  - `limit` (`number`) — Jumlah baris per halaman (digunakan juga untuk skeleton loading).  
  - `total` (`number`) — Total jumlah data keseluruhan.  

- **loading** (`boolean`, default: `false`)  
  Menentukan apakah tabel sedang dalam kondisi memuat data.  
  Jika `true`, tabel akan menampilkan skeleton loading sesuai jumlah `limit`.  


### 8. Empty State

```html
import type React from "react";
import type { LucideIcon } from "lucide-react";

interface EmptyStateProps {
  icon: LucideIcon;
  title: string;
  subtitle: string;
  button?: React.ReactNode;
  className?: string;
  variant?: "default" | "small";
}

export default function EmptyState({
  icon: Icon,
  title,
  subtitle,
  button,
  className,
  variant = "default",
}: EmptyStateProps) {
  const isSmall = variant === "small";

  return (
    <div
      className={`flex flex-col items-center justify-center py-${
        isSmall ? "6" : "12"
      } text-center ${
        className || (isSmall ? "h-auto" : "h-[calc(100vh-200px)]")
      }`}
    >
      <div
        className={`rounded-full bg-muted p-${isSmall ? "2" : "3"} mb-${
          isSmall ? "2" : "4"
        }`}
      >
        <Icon
          className={`h-${isSmall ? "4" : "6"} w-${
            isSmall ? "4" : "6"
          } text-muted-foreground`}
        />
      </div>
      <h3 className={`${isSmall ? "text-base" : "text-lg"} font-medium`}>
        {title}
      </h3>
      <p
        className={`${
          isSmall ? "text-xs" : "text-sm"
        } text-muted-foreground mt-1 max-w-md`}
      >
        {subtitle}
      </p>
      {button && <div className={`mt-${isSmall ? "3" : "4"}`}>{button}</div>}
    </div>
  );
}
```

### 🧩 Props `EmptyState`

- **icon** (`LucideIcon`)  
  Komponen ikon dari `lucide-react` yang akan ditampilkan di bagian atas.  

- **title** (`string`)  
  Judul utama yang ditampilkan di tengah tampilan kosong.  

- **subtitle** (`string`)  
  Deskripsi atau keterangan tambahan di bawah judul.  

- **button** (`React.ReactNode`, opsional)  
  Elemen tombol atau aksi tambahan yang bisa ditampilkan di bawah teks, seperti tombol "Coba Lagi" atau "Tambah Data".  

- **className** (`string`, opsional)  
  Kelas CSS tambahan untuk menyesuaikan gaya container utama.  

- **variant** (`"default" | "small"`, default: `"default"`)  
  Menentukan ukuran tampilan komponen.  
  - `"default"` → ukuran penuh dengan padding besar.  
  - `"small"` → versi ringkas dengan ikon dan teks lebih kecil.  

### 9. Navigation Bar -  Main

```html
"use client";

import { useState } from "react";
import { ChevronRight, type LucideIcon } from "lucide-react";
import {
  Collapsible,
  CollapsibleContent,
  CollapsibleTrigger,
} from "@/components/ui/collapsible";
import {
  SidebarGroup,
  SidebarMenu,
  SidebarMenuButton,
  SidebarMenuItem,
  SidebarMenuSub,
  SidebarMenuSubButton,
  SidebarMenuSubItem,
} from "@/components/ui/sidebar";
import { usePathname } from "next/navigation";
import Link from "next/link";

export function NavMain({
  items,
}: {
  items: {
    title: string;
    url: string;
    icon?: LucideIcon;
    isActive?: boolean;
    items?: {
      title: string;
      url: string;
      icon?: LucideIcon;
    }[];
  }[];
}) {
  const pathname = usePathname();
  const [openIndex, setOpenIndex] = useState<number | null>(null);

  const handleToggle = (index: number) => {
    setOpenIndex((prev) => (prev === index ? null : index));
  };

  return (
    <SidebarGroup className="-mt-5">
      <SidebarMenu>
        {items.map((item, index) => {
          return (
            <Collapsible
              key={item.title}
              asChild
              open={openIndex === index}
              onOpenChange={() => handleToggle(index)}
              className="group/collapsible"
            >
              <SidebarMenuItem>
                <CollapsibleTrigger asChild>
                  <SidebarMenuButton className="p-5" tooltip={item.title}>
                    {item.icon && <item.icon />}
                    <span>{item.title}</span>
                    <ChevronRight className="ml-auto transition-transform duration-200 group-data-[state=open]/collapsible:rotate-90" />
                  </SidebarMenuButton>
                </CollapsibleTrigger>
                <CollapsibleContent className="transition-all duration-300 ease-in-out data-[state=closed]:animate-collapsible-up data-[state=open]:animate-collapsible-down">
                  <SidebarMenuSub className="ml-[1.6rem] p-0">
                    {item.items?.map((subItem) => {
                      const excludedPaths = [
                        "/tugas-akhir",
                        "/alumni",
                        "/kerja-praktek",
                        "/bimbingan-karir",
                      ];

                      const isActive =
                        pathname === subItem.url ||
                        (pathname.startsWith(subItem.url + "/") &&
                          !excludedPaths.includes(subItem.url));

                      return (
                        <SidebarMenuSubItem key={subItem.title}>
                          <SidebarMenuSubButton
                            asChild
                            className={`!rounded-lg p-5 pl-4 ml-4 ${
                              isActive
                                ? "bg-primary-400/10 text-primary [&_icon]:text-primary hover:bg-primary-400/10 hover:text-primary before:absolute before:top-2 before:bottom-2 before:left-0 before:w-1 before:bg-primary before:rounded-r-md"
                                : ""
                            }`}
                          >
                            <Link href={subItem.url}>
                              {subItem.icon && (
                                <subItem.icon
                                  className={`${
                                    isActive ? "!text-primary" : ""
                                  }`}
                                />
                              )}
                              <span>{subItem.title}</span>
                            </Link>
                          </SidebarMenuSubButton>
                        </SidebarMenuSubItem>
                      );
                    })}
                  </SidebarMenuSub>
                </CollapsibleContent>
              </SidebarMenuItem>
            </Collapsible>
          );
        })}
      </SidebarMenu>
    </SidebarGroup>
  );
}
```

**Contoh Penggunaan:**
```
const sidebarData = {
  navMain: [
        {
            title: "Sidang KP",
            url: "#",
            icon: MonitorCheck,
            isActive: true,
            items: [
            {
                title: "Monitoring Sidang",
                url: "/kerja-praktek/monitoring-sidang",
            },
            {
                title: "Plotting Jadwal",
                url: "/kerja-praktek/plotting-jadwal",
            },
            ],
        },
        {
            title: "Data KP",
            url: "#",
            icon: GraduationCap,
            isActive: true,
            items: [
            {
                title: "Dosen Pembimbing",
                url: "/kerja-praktek/daftar-dosen",
            },
            {
                title: "Mahasiswa",
                url: "/kerja-praktek/daftar-mahasiswa",
            },
            ],
        },
    ],
}

<NavMain items={sidebarData.navMain ?? []} />
```

### 🧩 Props `NavMain`

- **items** (`Array<object>`)  
  Daftar menu utama yang akan ditampilkan di sidebar.  
  Setiap elemen dalam array `items` memiliki struktur berikut:

  - **title** (`string`) — Nama atau label menu utama yang ditampilkan.  
  - **url** (`string`) — Tautan utama menu (digunakan juga untuk sub-menu).  
  - **icon** (`LucideIcon`, opsional) — Ikon dari `lucide-react` yang ditampilkan di sebelah nama menu.  
  - **isActive** (`boolean`, opsional) — Menandakan apakah menu utama sedang aktif (biasanya dikelola otomatis lewat `pathname`).  
  - **items** (`Array<object>`, opsional) — Daftar sub-menu di dalam menu utama.  

    Struktur setiap sub-item:
    - **title** (`string`) — Nama sub-menu.  
    - **url** (`string`) — Tautan untuk sub-menu.  
    - **icon** (`LucideIcon`, opsional) — Ikon untuk sub-menu.  

- Komponen ini secara otomatis menentukan sub-menu yang aktif berdasarkan `usePathname()` dari Next.js.  
- Menu dapat dikembangkan atau diciutkan dengan klik pada menu utama yang memiliki sub-item.  


### 10. Navigation Bar - Menu

```html
"use client";

import {
  SidebarGroup,
  SidebarMenu,
  SidebarMenuButton,
  SidebarMenuItem,
} from "@/components/ui/sidebar";
import { LucideIcon } from "lucide-react";
import Link from "next/link";
import { usePathname } from "next/navigation";

export function NavMenu({
  menu,
}: {
  menu: {
    name: string;
    url: string;
    icon: LucideIcon;
  }[];
}) {
  const pathname = usePathname();
  return (
    <SidebarGroup>
      <SidebarMenu>
        {menu.map((item) => {
          const excludedPaths = [
            "/tugas-akhir",
            "/alumni",
            "/kerja-praktek",
            "/bimbingan-karir",
          ];
          const isActive =
            pathname === item.url ||
            (pathname.startsWith(item.url + "/") &&
              !excludedPaths.includes(item.url));

          return (
            <SidebarMenuItem key={item.name}>
              <SidebarMenuButton
                asChild
                className={`p-5 relative ${
                  isActive
                    ? "bg-primary-400/10 text-primary hover:bg-primary-400/10 hover:text-primary before:absolute before:top-2 before:bottom-2 before:left-0 before:w-1 before:bg-primary before:rounded-r-md"
                    : ""
                }`}
              >
                <Link href={item.url} className="flex items-center gap-2">
                  <item.icon />
                  <span>{item.name}</span>
                </Link>
              </SidebarMenuButton>
            </SidebarMenuItem>
          );
        })}
      </SidebarMenu>
    </SidebarGroup>
  );
}
```

### 11. Navigation Bar - User

```html
"use client";

import { ChevronsUpDown, LogOut, User } from "lucide-react";
import Link from "next/link";
import { Avatar, AvatarFallback, AvatarImage } from "@/components/ui/avatar";
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuGroup,
  DropdownMenuItem,
  DropdownMenuLabel,
  DropdownMenuSeparator,
  DropdownMenuTrigger,
} from "@/components/ui/dropdown-menu";
import {
  SidebarMenu,
  SidebarMenuButton,
  SidebarMenuItem,
  useSidebar,
} from "@/components/ui/sidebar";
import { useProfile } from "@/context/profileUseContext";
import { deleteCookie } from "cookies-next";
import { SITE_COOKIES } from "@/lib/constant";
import { usePathname, useRouter } from "next/navigation";

export function NavUser() {
  const router = useRouter();
  const pathname = usePathname();

  const basePath = "/" + (pathname.split("/")[1] || "");

  const { isMobile } = useSidebar();
  const { profile } = useProfile();
  const logoutHandler = () => {
    deleteCookie(SITE_COOKIES.TOKEN);
    router.replace("/login");
  };

  return (
    <SidebarMenu>
      <SidebarMenuItem>
        <DropdownMenu>
          <DropdownMenuTrigger asChild>
            <SidebarMenuButton
              size="lg"
              className="data-[state=open]:bg-sidebar-accent data-[state=open]:text-sidebar-accent-foreground bg-white border"
            >
              <Avatar className="h-8 w-8 rounded-lg">
                <AvatarImage src={""} alt={profile?.name} />
                <AvatarFallback className="rounded-lg">
                  {profile?.name.charAt(0)}
                </AvatarFallback>
              </Avatar>
              <div className="grid flex-1 text-left text-sm leading-tight">
                <span className="truncate font-semibold">{profile?.name}</span>
                <span className="truncate text-xs">{profile?.email}</span>
              </div>
              <ChevronsUpDown className="ml-auto size-4" />
            </SidebarMenuButton>
          </DropdownMenuTrigger>
          <DropdownMenuContent
            className="w-[--radix-dropdown-menu-trigger-width] min-w-56 rounded-lg"
            side={isMobile ? "bottom" : "right"}
            align="end"
            sideOffset={4}
          >
            <DropdownMenuLabel className="p-0 font-normal">
              <div className="flex items-center gap-2 px-1 py-1.5 text-left text-sm">
                <Avatar className="h-8 w-8 rounded-lg">
                  <AvatarImage src={""} alt={profile?.name} />
                  <AvatarFallback className="rounded-lg">
                    {profile?.name.charAt(0)}
                  </AvatarFallback>
                </Avatar>
                <div className="grid flex-1 text-left text-sm leading-tight">
                  <span className="truncate font-semibold">
                    {profile?.name}
                  </span>
                  <span className="truncate text-xs">{profile?.email}</span>
                </div>
              </div>
            </DropdownMenuLabel>
            <DropdownMenuSeparator />
            <DropdownMenuGroup>
              <DropdownMenuItem>
                <Link
                  href={`${basePath}/profile`}
                  className="flex items-center gap-2 cursor-pointer w-full"
                >
                  <User size={16} />
                  Akun
                </Link>
              </DropdownMenuItem>
            </DropdownMenuGroup>
            <DropdownMenuSeparator />
            <DropdownMenuItem onClick={logoutHandler}>
              <LogOut />
              Log out
            </DropdownMenuItem>
          </DropdownMenuContent>
        </DropdownMenu>
      </SidebarMenuItem>
    </SidebarMenu>
  );
}
```

### 12. Pagination Control

```html
"use client";

import type React from "react";
import { useRouter, useSearchParams } from "next/navigation";
import { Button } from "@/components/ui/button";
import { ChevronLeft, ChevronRight } from "lucide-react";
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select";
import { ReactNode } from "react";

interface PaginationControlsProps {
  currentPage: number;
  lastPage: number;
  total: number;
  limitOptions?: number[];
  defaultLimit?: number;
  onPageChange?: (page: number) => void;
  onLimitChange?: (limit: number) => void;
}

export default function PaginationControls({
  currentPage,
  lastPage,
  total,
  limitOptions = [5, 10, 20, 50],
  defaultLimit = 10,
  onPageChange,
  onLimitChange,
}: PaginationControlsProps) {
  const searchParams = useSearchParams();
  const router = useRouter();
  const limit = Number(searchParams.get("limit")) || defaultLimit;

  const updateSearchParams = (newParams: { [key: string]: string }) => {
    const params = new URLSearchParams(searchParams);
    Object.entries(newParams).forEach(([key, value]) => {
      params.set(key, value);
    });
    router.push(`?${params.toString()}`);
  };

  const handlePageChange = (newPage: number) => {
    if (onPageChange) {
      onPageChange(newPage);
    } else {
      updateSearchParams({ page: newPage.toString() });
    }
  };

  const handleLimitChange = (value: string) => {
    if (onLimitChange) {
      onLimitChange(Number(value));
    } else {
      updateSearchParams({ limit: value, page: "1" });
    }
  };

  // Generate pagination buttons dengan logika yang lebih fleksibel
  const renderPageButtons = () => {
    const buttons: ReactNode[] = [];

    // Jika lastPage <= 5, tampilkan semua halaman
    if (lastPage <= 5) {
      for (let i = 1; i <= lastPage; i++) {
        buttons.push(
          <Button
            key={i}
            variant={i === currentPage ? "default" : "outline"}
            size="icon"
            onClick={() => handlePageChange(i)}
          >
            {i}
          </Button>
        );
      }
    } else {
      // Selalu tampilkan halaman pertama
      buttons.push(
        <Button
          key={1}
          variant={1 === currentPage ? "default" : "outline"}
          size="icon"
          onClick={() => handlePageChange(1)}
        >
          1
        </Button>
      );

      // Logika untuk menentukan halaman mana yang ditampilkan
      if (currentPage <= 3) {
        // Jika currentPage <= 3: 1 2 3 ... lastPage
        for (let i = 2; i <= 3; i++) {
          buttons.push(
            <Button
              key={i}
              variant={i === currentPage ? "default" : "outline"}
              size="icon"
              onClick={() => handlePageChange(i)}
            >
              {i}
            </Button>
          );
        }

        // Tambahkan ellipsis jika ada gap
        if (lastPage > 4) {
          buttons.push(
            <span
              key="ellipsis-end"
              className="text-sm text-muted-foreground px-2"
            >
              ...
            </span>
          );
        }
      } else if (currentPage >= lastPage - 2) {
        // Jika currentPage >= lastPage - 2: 1 ... (lastPage-2) (lastPage-1) lastPage
        if (lastPage > 4) {
          buttons.push(
            <span
              key="ellipsis-start"
              className="text-sm text-muted-foreground px-2"
            >
              ...
            </span>
          );
        }

        for (let i = Math.max(2, lastPage - 2); i <= lastPage - 1; i++) {
          buttons.push(
            <Button
              key={i}
              variant={i === currentPage ? "default" : "outline"}
              size="icon"
              onClick={() => handlePageChange(i)}
            >
              {i}
            </Button>
          );
        }
      } else {
        // Jika currentPage di tengah: 1 ... (currentPage-1) currentPage (currentPage+1) ... lastPage
        buttons.push(
          <span
            key="ellipsis-start"
            className="text-sm text-muted-foreground px-2"
          >
            ...
          </span>
        );

        for (let i = currentPage - 1; i <= currentPage + 1; i++) {
          buttons.push(
            <Button
              key={i}
              variant={i === currentPage ? "default" : "outline"}
              size="icon"
              onClick={() => handlePageChange(i)}
            >
              {i}
            </Button>
          );
        }

        buttons.push(
          <span
            key="ellipsis-end"
            className="text-sm text-muted-foreground px-2"
          >
            ...
          </span>
        );
      }

      // Selalu tampilkan halaman terakhir (jika bukan halaman 1)
      if (lastPage > 1) {
        buttons.push(
          <Button
            key={lastPage}
            variant={lastPage === currentPage ? "default" : "outline"}
            size="icon"
            onClick={() => handlePageChange(lastPage)}
          >
            {lastPage}
          </Button>
        );
      }
    }

    return buttons;
  };

  return (
    <div className="pt-4 bg-white">
      <div className="flex flex-col md:flex-row items-center justify-between gap-4">
        <span className="text-sm text-muted-foreground">
          Page {currentPage} of {lastPage} ({total} total items)
        </span>

        <div className="flex gap-4 items-center">
          <div className="flex items-center gap-1">
            <Button
              variant="outline"
              size="icon"
              onClick={() => handlePageChange(currentPage - 1)}
              disabled={currentPage <= 1}
            >
              <ChevronLeft className="size-4" />
            </Button>
            {renderPageButtons()}
            <Button
              variant="outline"
              size="icon"
              onClick={() => handlePageChange(currentPage + 1)}
              disabled={currentPage >= lastPage}
            >
              <ChevronRight className="size-4" />
            </Button>
          </div>
          <Select value={limit.toString()} onValueChange={handleLimitChange}>
            <SelectTrigger className="w-[145px] h-10 !bg-white">
              <SelectValue placeholder="Select" />
            </SelectTrigger>
            <SelectContent>
              {limitOptions.map((option) => (
                <SelectItem key={option} value={option.toString()}>
                  <span className="text-sm">Show</span> {option} items
                </SelectItem>
              ))}
            </SelectContent>
          </Select>
        </div>
      </div>
    </div>
  );
}
```

### 🧩 Props `PaginationControls`

- **currentPage** (`number`)  
  Nomor halaman yang sedang aktif (halaman saat ini ditampilkan).  

- **lastPage** (`number`)  
  Nomor halaman terakhir (total jumlah halaman yang tersedia).  

- **total** (`number`)  
  Jumlah total data atau item yang tersedia di seluruh halaman.  

- **limitOptions** (`Array<number>`, opsional)  
  Daftar pilihan jumlah item yang dapat ditampilkan per halaman.  
  Jika tidak ditentukan, nilai default-nya adalah `[5, 10, 20, 50]`.  

- **defaultLimit** (`number`, opsional)  
  Jumlah item per halaman yang digunakan secara default jika parameter `limit` belum ada di URL.  
  Nilai default-nya adalah `10`.  

- **onPageChange** (`(page: number) => void`, opsional)  
  Fungsi callback yang dijalankan setiap kali halaman berubah.  
  Jika tidak ditentukan, komponen akan otomatis memperbarui parameter `page` di URL menggunakan `useRouter()`.  

- **onLimitChange** (`(limit: number) => void`, opsional)  
  Fungsi callback yang dijalankan saat jumlah item per halaman berubah.  
  Jika tidak ditentukan, komponen akan otomatis memperbarui parameter `limit` di URL dan mereset halaman ke `1`.  

### 13. Rich Text Editor

```html
"use client";

import { useEditor, EditorContent } from "@tiptap/react";
import StarterKit from "@tiptap/starter-kit";
import Underline from "@tiptap/extension-underline";
import Link from "@tiptap/extension-link";
import Document from "@tiptap/extension-document";
import Paragraph from "@tiptap/extension-paragraph";
import Text from "@tiptap/extension-text";
import { Toggle } from "@/components/ui/toggle";
import {
  Bold,
  Italic,
  UnderlineIcon,
  List,
  ListOrdered,
  LinkIcon,
  Heading1,
  Heading2,
  Heading3,
  Undo,
  Redo,
  Code,
} from "lucide-react";
import { useState } from "react";
import { Input } from "./ui/input";
import { Button } from "./ui/button";
import { Separator } from "./ui/separator";

interface RichTextEditorProps {
  content: string;
  onChange: (content: string) => void;
  className?: string;
}

const RichTextEditor = ({
  content,
  onChange,
  className,
}: RichTextEditorProps) => {
  const [linkUrl, setLinkUrl] = useState("");
  const [showLinkInput, setShowLinkInput] = useState(false);

  const editor = useEditor({
    extensions: [
      Document,
      Paragraph.configure({
        HTMLAttributes: {
          class: "mb-2",
        },
      }),
      Text,
      StarterKit.configure({
        document: false, // Using custom document extension
        paragraph: false, // Using custom paragraph extension
      }),
      Underline,
      Link.configure({
        openOnClick: false,
        HTMLAttributes: {
          class: "text-primary underline",
        },
      }),
    ],
    content,
    onUpdate: ({ editor }) => {
      onChange(editor.getHTML());
    },
  });

  if (!editor) {
    return null;
  }

  const addLink = () => {
    if (linkUrl) {
      editor
        .chain()
        .focus()
        .extendMarkRange("link")
        .setLink({ href: linkUrl })
        .run();
      setLinkUrl("");
      setShowLinkInput(false);
    }
  };

  return (
    <div className={`w-full border rounded-lg ${className || ""}`}>
      <div className="border-b p-2 flex flex-wrap gap-1 items-center">
        <Toggle
          size="sm"
          pressed={editor.isActive("bold")}
          onPressedChange={() => editor.chain().focus().toggleBold().run()}
          aria-label="Bold"
        >
          <Bold className="h-4 w-4" />
        </Toggle>
        <Toggle
          size="sm"
          pressed={editor.isActive("italic")}
          onPressedChange={() => editor.chain().focus().toggleItalic().run()}
          aria-label="Italic"
        >
          <Italic className="h-4 w-4" />
        </Toggle>
        <Toggle
          size="sm"
          pressed={editor.isActive("underline")}
          onPressedChange={() => editor.chain().focus().toggleUnderline().run()}
          aria-label="Underline"
        >
          <UnderlineIcon className="h-4 w-4" />
        </Toggle>
        <Toggle
          size="sm"
          pressed={editor.isActive("code")}
          onPressedChange={() => editor.chain().focus().toggleCode().run()}
          aria-label="Code"
        >
          <Code className="h-4 w-4" />
        </Toggle>

        <Separator orientation="vertical" className="mx-1 h-6" />

        <Toggle
          size="sm"
          pressed={editor.isActive("heading", { level: 1 })}
          onPressedChange={() =>
            editor.chain().focus().toggleHeading({ level: 1 }).run()
          }
          aria-label="Heading 1"
        >
          <Heading1 className="h-4 w-4" />
        </Toggle>
        <Toggle
          size="sm"
          pressed={editor.isActive("heading", { level: 2 })}
          onPressedChange={() =>
            editor.chain().focus().toggleHeading({ level: 2 }).run()
          }
          aria-label="Heading 2"
        >
          <Heading2 className="h-4 w-4" />
        </Toggle>
        <Toggle
          size="sm"
          pressed={editor.isActive("heading", { level: 3 })}
          onPressedChange={() =>
            editor.chain().focus().toggleHeading({ level: 3 }).run()
          }
          aria-label="Heading 3"
        >
          <Heading3 className="h-4 w-4" />
        </Toggle>

        <Separator orientation="vertical" className="mx-1 h-6" />

        <Toggle
          size="sm"
          pressed={editor.isActive("bulletList")}
          onPressedChange={() =>
            editor.chain().focus().toggleBulletList().run()
          }
          aria-label="Bullet List"
        >
          <List className="h-4 w-4" />
        </Toggle>
        <Toggle
          size="sm"
          pressed={editor.isActive("orderedList")}
          onPressedChange={() =>
            editor.chain().focus().toggleOrderedList().run()
          }
          aria-label="Ordered List"
        >
          <ListOrdered className="h-4 w-4" />
        </Toggle>

        <Separator orientation="vertical" className="mx-1 h-6" />

        <Toggle
          size="sm"
          pressed={editor.isActive("link")}
          onPressedChange={() => {
            if (editor.isActive("link")) {
              editor.chain().focus().unsetLink().run();
            } else {
              setShowLinkInput(!showLinkInput);
            }
          }}
          aria-label="Link"
        >
          <LinkIcon className="h-4 w-4" />
        </Toggle>

        <Separator orientation="vertical" className="mx-1 h-6" />

        <Button
          variant="ghost"
          size="sm"
          onClick={() => editor.chain().focus().undo().run()}
          disabled={!editor.can().undo()}
        >
          <Undo className="h-4 w-4" />
        </Button>
        <Button
          variant="ghost"
          size="sm"
          onClick={() => editor.chain().focus().redo().run()}
          disabled={!editor.can().redo()}
        >
          <Redo className="h-4 w-4" />
        </Button>
      </div>

      {showLinkInput && (
        <div className="p-2 flex gap-2 items-center border-b">
          <Input
            type="url"
            placeholder="https://example.com"
            value={linkUrl}
            onChange={(e) => setLinkUrl(e.target.value)}
            className="h-8"
          />
          <Button size="sm" className="h-8" onClick={addLink}>
            Tambah
          </Button>
          <Button
            size="sm"
            variant="ghost"
            onClick={() => setShowLinkInput(false)}
          >
            Batal
          </Button>
        </div>
      )}

      <EditorContent
        editor={editor}
        className="min-h-[150px] max-h-[200px] p-0 overflow-y-auto focus:outline-none ring-0 text-sm resize-y"
      />
    </div>
  );
};

export default RichTextEditor;
```

### 🧩 Props `RichTextEditor`

- **content** (`string`)  
  Isi awal dari editor dalam format HTML.  
  Nilai ini juga akan diperbarui secara otomatis setiap kali pengguna mengetik atau memformat teks.

- **onChange** (`(content: string) => void`)  
  Fungsi callback yang dipanggil setiap kali isi editor berubah.  
  Mengembalikan string HTML dari konten editor, sehingga bisa disimpan ke database atau state.

- **className** (`string`, opsional)  
  Kelas tambahan untuk styling container utama editor.  
  Dapat digunakan untuk menyesuaikan ukuran, margin, atau tampilan editor sesuai kebutuhan.

### 14. Search Control

```html
  "use client";

  import { useState, useEffect, useRef } from "react";
  import { useSearchParams, useRouter } from "next/navigation";
  import { Input } from "@/components/ui/input";
  import { Search, X } from "lucide-react";

  interface SearchControlProps {
    placeholder?: string;
    className?: string;
    value?: string;
    onChange?: (value: string) => void;
  }

  export default function SearchControl({
    placeholder = "Cari...",
    className,
    value,
    onChange,
  }: SearchControlProps) {
    const searchParams = useSearchParams();
    const router = useRouter();
    const [searchTerm, setSearchTerm] = useState(
      value || searchParams.get("search") || ""
    );
    const prevSearchTerm = useRef(searchTerm);
    const isInitialized = useRef(false);

    useEffect(() => {
      if (value !== undefined) {
        setSearchTerm(value);
      }
    }, [value]);

    useEffect(() => {

      // Skip pada render pertama
      if (!isInitialized.current) {
        isInitialized.current = true;
        prevSearchTerm.current = searchTerm;
        return;
      }

      const handler = setTimeout(() => {
        const params = new URLSearchParams(searchParams);
        
        const hasSearchChanged = prevSearchTerm.current !== searchTerm;

        if (searchTerm) {
          params.set("search", searchTerm);
          if (hasSearchChanged) {
            params.set("page", "1");
          }
        } else {
          params.delete("search");
          if (hasSearchChanged) {
            params.set("page", "1");
          }
        }

        if (hasSearchChanged) {
          prevSearchTerm.current = searchTerm;
          router.push(`?${params.toString()}`);
        }
      }, 500);

      return () => clearTimeout(handler);
    }, [searchTerm, searchParams, router]);

    const handleClear = () => {
      setSearchTerm("");
      onChange?.("");
    };

    const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
      const newValue = e.target.value;
      setSearchTerm(newValue);
      onChange?.(newValue);
    };

    return (
      <div className={`relative ${className}`}>
        <Search className="absolute left-3 top-1/2 transform -translate-y-1/2 size-4 text-muted-foreground" />
        <Input
          placeholder={placeholder}
          value={searchTerm}
          onChange={handleChange}
          className="w-full pl-10 pr-10"
        />
        {searchTerm && (
          <button
            onClick={handleClear}
            className="absolute right-3 top-1/2 transform -translate-y-1/2 text-muted-foreground hover:text-foreground transition-colors"
            type="button"
          >
            <X className="size-4" />
          </button>
        )}
      </div>
    );
  }
```

### 🧩 Props `SearchControl`

- **placeholder** (`string`, opsional)  
  Teks petunjuk yang muncul di dalam input ketika kosong.  
  Default: `"Cari..."`.

- **className** (`string`, opsional)  
  Kelas tambahan untuk menyesuaikan tampilan wrapper komponen.  
  Dapat digunakan untuk mengatur lebar, margin, atau layout.

- **value** (`string`, opsional)  
  Nilai pencarian yang dikontrol secara eksternal.  
  Jika diisi, komponen akan bertindak sebagai *controlled component*.

- **onChange** (`(value: string) => void`, opsional)  
  Fungsi callback yang dipanggil setiap kali teks pencarian berubah.  
  Mengirimkan string terbaru dari input.

### 15. Search Input

```html
import { Search } from "lucide-react";
import { Input } from "@/components/ui/input";

interface SearchInputProps {
  placeholder: string;
  value: string;
  onChange: (value: string) => void;
  className?: string;
}

export function SearchInput({
  placeholder,
  value,
  onChange,
  className = "flex-1",
}: SearchInputProps) {
  return (
    <div className={`relative ${className}`}>
      <Search className="absolute left-3 top-1/2 transform -translate-y-1/2 size-4 text-muted-foreground" />
      <Input
        placeholder={placeholder}
        value={value}
        onChange={(e) => onChange(e.target.value)}
        className="w-full pl-10"
      />
    </div>
  );
}
```

### 🔍 Props `SearchInput`

- **placeholder** (`string`)  
  Teks petunjuk yang muncul di dalam input sebelum pengguna mengetik.  

- **value** (`string`)  
  Nilai teks saat ini yang ditampilkan di input.  

- **onChange** (`(value: string) => void`)  
  Fungsi callback yang dipanggil setiap kali teks input berubah.  

- **className** (`string`, opsional)  
  Kelas tambahan untuk menyesuaikan gaya atau lebar container utama komponen.  
  Default: `"flex-1"`  


### 16. Sidebar Menu Content

```html
"use client";

import { useState, useEffect, useCallback, useMemo } from "react";
import { ChevronRight, type LucideIcon } from "lucide-react";
import {
  Collapsible,
  CollapsibleContent,
  CollapsibleTrigger,
} from "@/components/ui/collapsible";
import {
  SidebarGroup,
  SidebarMenu,
  SidebarMenuButton,
  SidebarMenuItem,
  SidebarMenuSub,
  SidebarMenuSubButton,
  SidebarMenuSubItem,
} from "@/components/ui/sidebar";
import { usePathname } from "next/navigation";
import Link from "next/link";
import React from "react";

// Local storage key for saving collapsed state
const SIDEBAR_COLLAPSED_STATE_KEY = "sidebar-collapsed-state";

// Helper functions for localStorage with error handling
const saveToLocalStorage = (key: string, value: unknown) => {
  try {
    if (typeof window !== "undefined") {
      localStorage.setItem(key, JSON.stringify(value));
    }
  } catch (error) {
    console.error("Error saving to localStorage:", error);
  }
};

const loadFromLocalStorage = <T,>(key: string, defaultValue: T): T => {
  try {
    if (typeof window !== "undefined") {
      const savedValue = localStorage.getItem(key);
      return savedValue ? JSON.parse(savedValue) : defaultValue;
    }
    return defaultValue;
  } catch (error) {
    console.error("Error loading from localStorage:", error);
    return defaultValue;
  }
};

interface SidebarItem {
  name: string;
  url: string;
  icon?: LucideIcon;
  subItems?: {
    name: string;
    url: string;
    icon?: LucideIcon;
  }[];
}

interface SidebarMenuContentProps {
  items: SidebarItem[];
}

export const SidebarMenuContent = React.memo(
  ({ items }: SidebarMenuContentProps) => {
    const pathname = usePathname();

    // Load initial state from localStorage on client-side only
    const [openIndices, setOpenIndices] = useState<Set<number>>(
      () => new Set()
    );
    const [isClient, setIsClient] = useState(false);

    // Track explicitly closed menus
    const [userClosedMenus, setUserClosedMenus] = useState<Set<number>>(
      () => new Set()
    );

    // Set isClient to true once component mounts
    useEffect(() => {
      setIsClient(true);
      const savedIndices = loadFromLocalStorage<number[]>(
        SIDEBAR_COLLAPSED_STATE_KEY,
        []
      );
      setOpenIndices(new Set(savedIndices));
    }, []);

    // Save to localStorage whenever state changes, but only on client side
    useEffect(() => {
      if (isClient) {
        const indicesArray = Array.from(openIndices);
        saveToLocalStorage(SIDEBAR_COLLAPSED_STATE_KEY, indicesArray);
      }
    }, [openIndices, isClient]);

    const handleToggle = useCallback((index: number) => {
      setOpenIndices((prev) => {
        const newSet = new Set(prev);
        if (newSet.has(index)) {
          newSet.delete(index);
          // Track that user explicitly closed this menu
          setUserClosedMenus((prev) => {
            const newClosed = new Set(prev);
            newClosed.add(index);
            return newClosed;
          });
        } else {
          newSet.add(index);
          // User opened this menu, remove from closed tracking
          setUserClosedMenus((prev) => {
            const newClosed = new Set(prev);
            newClosed.delete(index);
            return newClosed;
          });
        }
        return newSet;
      });
    }, []);

    // Auto expand parent menu when a sub-item is active - only runs on pathname change
    useEffect(() => {
      if (!isClient) return;

      const newOpenIndices = new Set<number>(openIndices);
      let hasChanges = false;

      items.forEach((item, index) => {
        if (item.subItems && item.subItems.length > 0) {
          // Check if any sub-items match the current path
          const hasActiveSubItem = item.subItems.some(
            (subItem) =>
              pathname === subItem.url || pathname.startsWith(subItem.url + "/")
          );

          // If a sub-item is active and user hasn't explicitly closed this menu, open it
          if (
            hasActiveSubItem &&
            !newOpenIndices.has(index) &&
            !userClosedMenus.has(index)
          ) {
            newOpenIndices.add(index);
            hasChanges = true;
          }
        }
      });

      if (hasChanges) {
        setOpenIndices(newOpenIndices);
      }
    }, [pathname, items, isClient, userClosedMenus, openIndices]); // Remove openIndices dependency

    const excludedPaths = useMemo(
      () => [
        "/admin",
        "/tugas-akhir",
        "/alumni",
        "/kerja-praktek",
        "/bimbingan-karir",
        // "/profile",
      ],
      []
    );

    return (
      <SidebarGroup>
        <SidebarMenu>
          {items.map((item, index) => {
            const isActive =
              pathname === item.url ||
              (pathname.startsWith(item.url + "/") &&
                !excludedPaths.includes(item.url));

            // Jika tidak ada subItems, render sebagai menu biasa
            if (!item.subItems || item.subItems.length === 0) {
              return (
                <SidebarMenuItem key={item.name}>
                  <SidebarMenuButton
                    asChild
                    className={`p-5 relative ${
                      isActive
                        ? "bg-primary-400/10 text-primary hover:bg-primary-400/10 hover:text-primary before:absolute before:top-2 before:bottom-2 before:left-0 before:w-1 before:bg-primary before:rounded-r-md"
                        : ""
                    }`}
                  >
                    <Link href={item.url} className="flex items-center gap-2">
                      {item.icon && <item.icon />}
                      <span>{item.name}</span>
                    </Link>
                  </SidebarMenuButton>
                </SidebarMenuItem>
              );
            }

            // Jika ada subItems, render sebagai collapsible
            return (
              <Collapsible
                key={item.name}
                asChild
                open={isClient && openIndices.has(index)}
                onOpenChange={() => handleToggle(index)}
                className="group/collapsible"
              >
                <SidebarMenuItem>
                  <CollapsibleTrigger asChild>
                    <SidebarMenuButton className="p-5" tooltip={item.name}>
                      {item.icon && <item.icon />}
                      <span>{item.name}</span>
                      <ChevronRight className="ml-auto transition-transform duration-200 group-data-[state=open]/collapsible:rotate-90" />
                    </SidebarMenuButton>
                  </CollapsibleTrigger>
                  <CollapsibleContent className="transition-all duration-300 ease-in-out data-[state=closed]:animate-collapsible-up data-[state=open]:animate-collapsible-down">
                    <SidebarMenuSub className="ml-[1.6rem] p-0">
                      {item.subItems.map((subItem) => {
                        const isSubActive =
                          pathname === subItem.url ||
                          (pathname.startsWith(subItem.url + "/") &&
                            !excludedPaths.includes(subItem.url));

                        return (
                          <SidebarMenuSubItem key={subItem.name}>
                            <SidebarMenuSubButton
                              asChild
                              className={`!rounded-lg p-5 pl-4 ml-4 ${
                                isSubActive
                                  ? "bg-primary-400/10 text-primary [&_icon]:text-primary hover:bg-primary-400/10 hover:text-primary before:absolute before:top-2 before:bottom-2 before:left-0 before:w-1 before:bg-primary before:rounded-r-md"
                                  : ""
                              }`}
                            >
                              <Link href={subItem.url}>
                                {subItem.icon && (
                                  <subItem.icon
                                    className={`${
                                      isSubActive ? "!text-primary" : ""
                                    }`}
                                  />
                                )}
                                <span>{subItem.name}</span>
                              </Link>
                            </SidebarMenuSubButton>
                          </SidebarMenuSubItem>
                        );
                      })}
                    </SidebarMenuSub>
                  </CollapsibleContent>
                </SidebarMenuItem>
              </Collapsible>
            );
          })}
        </SidebarMenu>
      </SidebarGroup>
    );
  }
);

SidebarMenuContent.displayName = "SidebarMenuContent";
```

### 📚 Props `SidebarMenuContent`

- **items** (`SidebarItem[]`)  
  Daftar menu yang akan ditampilkan di sidebar.  
  Setiap elemen dalam array `items` memiliki struktur berikut:

  - **name** (`string`)  
    Nama atau label menu utama yang ditampilkan di sidebar.  

  - **url** (`string`)  
    Tautan tujuan ketika menu diklik.  

  - **icon** (`LucideIcon`, opsional)  
    Ikon dari `lucide-react` yang ditampilkan di sebelah nama menu.  

  - **subItems** (`Array<object>`, opsional)  
    Daftar sub-menu di dalam menu utama.  
    Jika tidak disertakan, menu akan ditampilkan sebagai item tunggal tanpa kemampuan untuk dikembangkan.  

    Struktur setiap `subItem`:
    - **name** (`string`) — Nama sub-menu.  
    - **url** (`string`) — Tautan untuk sub-menu.  
    - **icon** (`LucideIcon`, opsional) — Ikon untuk sub-menu.  