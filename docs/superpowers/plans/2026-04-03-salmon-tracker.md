# Salmon Molecular Tracker Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a local Next.js App Router offline application to track molecular genetics workflows for Pacific salmon, managing discrete batch outcomes and generating Excel protocols without generic "in progress" states.

**Architecture:** Next.js App Router for frontend and API actions. Prisma ORM with SQLite for local persistence. Tailwind CSS for pastel styling. Russian localization. No authentication.

**Tech Stack:** Next.js (App Router), React, Prisma, SQLite, Tailwind CSS, ExcelJS, Lucide-React.

---

### Task 1: Project Setup & Database Schema

**Files:**
- Create: `package.json`
- Create: `prisma/schema.prisma`
- Create: `lib/db.ts`
- Create: `.env`

- [ ] **Step 1: Initialize Next.js project and dependencies**

Run: `npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir --import-alias "@/*" --use-npm`
Run: `npm install @prisma/client exceljs date-fns lucide-react clsx tailwind-merge`
Run: `npm install -D prisma ts-node @types/node`

- [ ] **Step 2: Initialize Prisma and create `.env`**

Run: `npx prisma init --datasource-provider sqlite`

Update `.env`:
```env
DATABASE_URL="file:./dev.db"
```

- [ ] **Step 3: Define Prisma Schema**

Modify `prisma/schema.prisma`:
```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
}

model Project {
  id           String        @id @default(uuid())
  name         String
  createdAt    DateTime      @default(now())
  updatedAt    DateTime      @updatedAt
  
  sampleGroups SampleGroup[]
  projectLoci  ProjectLocus[] // Snapshot of loci for this project
}

model LocusReference {
  id          String   @id @default(uuid())
  name        String   @unique
  temp        String
  timeMinutes Int
  createdAt   DateTime @default(now())
}

// Immutable snapshot of locus data when attached to a project
model ProjectLocus {
  id          String   @id @default(uuid())
  projectId   String
  name        String
  temp        String
  timeMinutes Int
  
  project     Project  @relation(fields: [projectId], references: [id], onDelete: Cascade)
  statuses    BatchLocusStatus[]
  protocols   ProtocolLocus[]

  @@unique([projectId, name])
}

model SampleGroup {
  id                  String             @id @default(uuid())
  projectId           String
  name                String
  actualSpecimenCount Int
  
  dnaStatus           String             @default("not_started")
  dnaDate             DateTime?

  createdAt           DateTime           @default(now())
  updatedAt           DateTime           @updatedAt

  project             Project            @relation(fields: [projectId], references: [id], onDelete: Cascade)
  batchLocusStatuses  BatchLocusStatus[]
  protocolGels        ProtocolGel[]
}

model BatchLocusStatus {
  id                    String       @id @default(uuid())
  sampleGroupId         String
  projectLocusId        String
  
  pcrStatus             String       @default("not_started") 
  pcrDate               DateTime?
  
  electrophoresisStatus String       @default("not_started") 
  
  repeatType            String       @default("NONE") 
  
  notes                 String?

  sampleGroup           SampleGroup  @relation(fields: [sampleGroupId], references: [id], onDelete: Cascade)
  projectLocus          ProjectLocus @relation(fields: [projectLocusId], references: [id], onDelete: Cascade)

  @@unique([sampleGroupId, projectLocusId])
}

model Protocol {
  id          String        @id @default(uuid())
  date        DateTime      @default(now())
  gelCount    Int
  createdAt   DateTime      @default(now())
  
  gels        ProtocolGel[]
}

model ProtocolGel {
  id               String          @id @default(uuid())
  protocolId       String
  sampleGroupId    String
  
  specimenRange    String
  runTimeMinutes   Int
  pcrVolume        String          @default("3-3.5 µl")
  markerVolume     String          @default("2.3-2.5 µl")
  
  protocol         Protocol        @relation(fields: [protocolId], references: [id], onDelete: Cascade)
  sampleGroup      SampleGroup     @relation(fields: [sampleGroupId], references: [id], onDelete: Restrict)
  loci             ProtocolLocus[]
}

model ProtocolLocus {
  protocolGelId  String
  projectLocusId String
  
  protocolGel    ProtocolGel  @relation(fields: [protocolGelId], references: [id], onDelete: Cascade)
  projectLocus   ProjectLocus @relation(fields: [projectLocusId], references: [id], onDelete: Restrict)
  
  @@id([protocolGelId, projectLocusId])
}
```

- [ ] **Step 4: Create DB client and generate schema**

Create `src/lib/db.ts`:
```typescript
import { PrismaClient } from '@prisma/client'

const prismaClientSingleton = () => {
  return new PrismaClient()
}

declare global {
  var prismaGlobal: undefined | ReturnType<typeof prismaClientSingleton>
}

export const prisma = globalThis.prismaGlobal ?? prismaClientSingleton()

if (process.env.NODE_ENV !== 'production') globalThis.prismaGlobal = prisma
```

Run: `npx prisma generate`
Run: `npx prisma db push`

### Task 2: Seeding Initial Locus Data

**Files:**
- Create: `prisma/seed.ts`
- Modify: `package.json`

- [ ] **Step 1: Write seed script**

Create `prisma/seed.ts`:
```typescript
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

async function main() {
  const lociData = [
    { name: 'Ssa2019', temp: '67°C', timeMinutes: 110 },
    { name: 'Oki23', temp: '57°C', timeMinutes: 120 },
    { name: 'Oke3', temp: '60-62°C', timeMinutes: 150 },
    { name: 'Ogo2G', temp: '57°C', timeMinutes: 120 },
    { name: 'Oke11', temp: '57°C', timeMinutes: 120 },
    { name: 'Oki1b', temp: '57°C', timeMinutes: 120 },
    { name: 'Ots102', temp: '57°C', timeMinutes: 120 },
    { name: 'One101', temp: '57°C', timeMinutes: 120 },
    { name: 'One109', temp: '60.5°C', timeMinutes: 130 },
    { name: 'One103', temp: '56-57°C', timeMinutes: 125 },
  ]

  console.log('Start seeding...')
  for (const l of lociData) {
    const locus = await prisma.locusReference.upsert({
      where: { name: l.name },
      update: {},
      create: l,
    })
    console.log(`Created/updated locus: ${locus.name}`)
  }
  console.log('Seeding finished.')
}

main()
  .then(async () => {
    await prisma.$disconnect()
  })
  .catch(async (e) => {
    console.error(e)
    await prisma.$disconnect()
    process.exit(1)
  })
```

- [ ] **Step 2: Configure seed in package.json**

Modify `package.json` to add the seed script:
```json
{
  "prisma": {
    "seed": "ts-node --compiler-options {\"module\":\"CommonJS\"} prisma/seed.ts"
  }
}
```

Run: `npx prisma db seed`

### Task 3: Base UI Layout & Navigation

**Files:**
- Modify: `src/app/layout.tsx`
- Modify: `src/app/globals.css`
- Create: `src/components/Sidebar.tsx`

- [ ] **Step 1: Define global styles (pastel Tailwind)**

Modify `src/app/globals.css`:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  body {
    @apply bg-slate-50 text-slate-900;
  }
}
```

- [ ] **Step 2: Create Sidebar component**

Create `src/components/Sidebar.tsx`:
```typescript
import Link from 'next/link';
import { Home, Folder, List, FileSpreadsheet, BookOpen } from 'lucide-react';

export default function Sidebar() {
  return (
    <aside className="w-64 bg-white border-r border-slate-200 h-screen flex flex-col">
      <div className="p-6 border-b border-slate-100">
        <h1 className="text-xl font-bold text-slate-800">Salmon Tracker</h1>
      </div>
      <nav className="flex-1 p-4 space-y-2">
        <Link href="/" className="flex items-center gap-3 p-3 text-slate-600 hover:bg-slate-50 hover:text-slate-900 rounded-lg transition-colors">
          <Home className="w-5 h-5" /> Главная
        </Link>
        <Link href="/projects" className="flex items-center gap-3 p-3 text-slate-600 hover:bg-slate-50 hover:text-slate-900 rounded-lg transition-colors">
          <Folder className="w-5 h-5" /> Проекты
        </Link>
        <Link href="/loci" className="flex items-center gap-3 p-3 text-slate-600 hover:bg-slate-50 hover:text-slate-900 rounded-lg transition-colors">
          <List className="w-5 h-5" /> Справочник локусов
        </Link>
        <div className="pt-4 mt-4 border-t border-slate-100">
          <p className="px-3 mb-2 text-xs font-semibold text-slate-400 uppercase tracking-wider">Электрофорез</p>
          <Link href="/protocols/create" className="flex items-center gap-3 p-3 text-slate-600 hover:bg-slate-50 hover:text-slate-900 rounded-lg transition-colors">
            <FileSpreadsheet className="w-5 h-5" /> Создать протокол
          </Link>
          <Link href="/protocols/journal" className="flex items-center gap-3 p-3 text-slate-600 hover:bg-slate-50 hover:text-slate-900 rounded-lg transition-colors">
            <BookOpen className="w-5 h-5" /> Журнал
          </Link>
        </div>
      </nav>
    </aside>
  );
}
```

- [ ] **Step 3: Update Layout**

Modify `src/app/layout.tsx`:
```typescript
import type { Metadata } from 'next';
import { Inter } from 'next/font/google';
import './globals.css';
import Sidebar from '@/components/Sidebar';

const inter = Inter({ subsets: ['cyrillic', 'latin'] });

export const metadata: Metadata = {
  title: 'Salmon Tracker',
  description: 'Molecular genetics workflow tracker',
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="ru">
      <body className={`${inter.className} flex h-screen overflow-hidden`}>
        <Sidebar />
        <main className="flex-1 overflow-y-auto bg-slate-50">
          {children}
        </main>
      </body>
    </html>
  );
}
```

### Task 4: Server Actions - Locus Reference & Projects

**Files:**
- Create: `src/actions/loci.ts`
- Create: `src/actions/projects.ts`

- [ ] **Step 1: Locus reference actions**

Create `src/actions/loci.ts`:
```typescript
'use server'

import { prisma } from '@/lib/db';
import { revalidatePath } from 'next/cache';

export async function getLocusReferences() {
  return prisma.locusReference.findMany({
    orderBy: { name: 'asc' }
  });
}

export async function createLocusReference(data: { name: string; temp: string; timeMinutes: number }) {
  await prisma.locusReference.create({ data });
  revalidatePath('/loci');
}

export async function updateLocusReference(id: string, data: { name: string; temp: string; timeMinutes: number }) {
  await prisma.locusReference.update({ where: { id }, data });
  revalidatePath('/loci');
}
```

- [ ] **Step 2: Project & Batch creation actions**

Create `src/actions/projects.ts`:
```typescript
'use server'

import { prisma } from '@/lib/db';
import { revalidatePath } from 'next/cache';

export async function getProjects() {
  return prisma.project.findMany({
    orderBy: { createdAt: 'desc' },
    include: {
      _count: {
        select: { sampleGroups: true }
      }
    }
  });
}

export async function createProjectWithSnapshot(name: string, selectedLocusRefIds: string[]) {
  // 1. Fetch current data for selected locus references
  const refs = await prisma.locusReference.findMany({
    where: { id: { in: selectedLocusRefIds } }
  });

  // 2. Create project and attach locus snapshots
  const project = await prisma.project.create({
    data: {
      name,
      projectLoci: {
        create: refs.map(ref => ({
          name: ref.name,
          temp: ref.temp,
          timeMinutes: ref.timeMinutes
        }))
      }
    }
  });

  revalidatePath('/projects');
  return project.id;
}

export async function getProjectDetails(id: string) {
  return prisma.project.findUnique({
    where: { id },
    include: {
      projectLoci: true,
      sampleGroups: {
        include: {
          batchLocusStatuses: true
        }
      }
    }
  });
}
```

### Task 5: Locus Reference Screen

**Files:**
- Create: `src/app/loci/page.tsx`

- [ ] **Step 1: Build Locus list and form**

Create `src/app/loci/page.tsx`:
```typescript
import { getLocusReferences, createLocusReference } from '@/actions/loci';
import { revalidatePath } from 'next/cache';

export default async function LociPage() {
  const loci = await getLocusReferences();

  async function addLocus(formData: FormData) {
    'use server'
    const name = formData.get('name') as string;
    const temp = formData.get('temp') as string;
    const timeMinutes = parseInt(formData.get('timeMinutes') as string, 10);
    
    if (name && temp && timeMinutes) {
      await createLocusReference({ name, temp, timeMinutes });
      revalidatePath('/loci');
    }
  }

  return (
    <div className="p-8">
      <h1 className="text-2xl font-bold mb-6">Справочник локусов</h1>
      
      <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-100 mb-8">
        <h2 className="text-lg font-semibold mb-4">Добавить новый локус</h2>
        <form action={addLocus} className="flex gap-4 items-end">
          <div>
            <label className="block text-sm text-slate-600 mb-1">Название</label>
            <input name="name" type="text" required className="border rounded p-2" placeholder="e.g. Ssa2019" />
          </div>
          <div>
            <label className="block text-sm text-slate-600 mb-1">Температура</label>
            <input name="temp" type="text" required className="border rounded p-2" placeholder="e.g. 67°C" />
          </div>
          <div>
            <label className="block text-sm text-slate-600 mb-1">Время (мин)</label>
            <input name="timeMinutes" type="number" required className="border rounded p-2" placeholder="110" />
          </div>
          <button type="submit" className="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700">Добавить</button>
        </form>
      </div>

      <div className="bg-white rounded-xl shadow-sm border border-slate-100 overflow-hidden">
        <table className="w-full text-left border-collapse">
          <thead>
            <tr className="bg-slate-50 border-b border-slate-100">
              <th className="p-4 font-medium text-slate-600">Название</th>
              <th className="p-4 font-medium text-slate-600">Температура</th>
              <th className="p-4 font-medium text-slate-600">Время (мин)</th>
            </tr>
          </thead>
          <tbody>
            {loci.map(locus => (
              <tr key={locus.id} className="border-b border-slate-50 last:border-none hover:bg-slate-50/50">
                <td className="p-4 font-medium">{locus.name}</td>
                <td className="p-4 text-slate-600">{locus.temp}</td>
                <td className="p-4 text-slate-600">{locus.timeMinutes}</td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>
    </div>
  );
}
```

### Task 6: Projects List Screen

**Files:**
- Create: `src/app/projects/page.tsx`
- Create: `src/components/CreateProjectForm.tsx`

- [ ] **Step 1: Create client form component**

Create `src/components/CreateProjectForm.tsx`:
```typescript
'use client'

import { useState } from 'react';
import { createProjectWithSnapshot } from '@/actions/projects';

type LocusRef = { id: string; name: string };

export default function CreateProjectForm({ availableLoci }: { availableLoci: LocusRef[] }) {
  const [name, setName] = useState('');
  const [selectedLoci, setSelectedLoci] = useState<string[]>([]);
  const [isSubmitting, setIsSubmitting] = useState(false);

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    if (!name || selectedLoci.length === 0) return alert('Введите имя и выберите хотя бы один локус');
    
    setIsSubmitting(true);
    try {
      await createProjectWithSnapshot(name, selectedLoci);
      setName('');
      setSelectedLoci([]);
    } finally {
      setIsSubmitting(false);
    }
  }

  const toggleLocus = (id: string) => {
    setSelectedLoci(prev => 
      prev.includes(id) ? prev.filter(lId => lId !== id) : [...prev, id]
    );
  };

  return (
    <form onSubmit={handleSubmit} className="bg-white p-6 rounded-xl shadow-sm border border-slate-100 mb-8">
      <h2 className="text-lg font-semibold mb-4">Новый проект</h2>
      <div className="mb-4">
        <label className="block text-sm text-slate-600 mb-1">Название проекта</label>
        <input 
          value={name} 
          onChange={e => setName(e.target.value)}
          className="border rounded p-2 w-full max-w-md" 
          placeholder="Например, Кета 2024" 
        />
      </div>
      <div className="mb-4">
        <label className="block text-sm text-slate-600 mb-2">Выберите локусы для этого проекта (Снимок справочника)</label>
        <div className="flex flex-wrap gap-2">
          {availableLoci.map(locus => (
            <label key={locus.id} className="flex items-center gap-2 bg-slate-50 border p-2 rounded cursor-pointer hover:bg-slate-100">
              <input 
                type="checkbox" 
                checked={selectedLoci.includes(locus.id)}
                onChange={() => toggleLocus(locus.id)}
              />
              {locus.name}
            </label>
          ))}
        </div>
      </div>
      <button 
        type="submit" 
        disabled={isSubmitting}
        className="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700 disabled:opacity-50"
      >
        Создать проект
      </button>
    </form>
  );
}
```

- [ ] **Step 2: Create Projects Page**

Create `src/app/projects/page.tsx`:
```typescript
import { getProjects } from '@/actions/projects';
import { getLocusReferences } from '@/actions/loci';
import CreateProjectForm from '@/components/CreateProjectForm';
import Link from 'next/link';
import { format } from 'date-fns';
import { ru } from 'date-fns/locale';

export default async function ProjectsPage() {
  const projects = await getProjects();
  const lociRefs = await getLocusReferences();

  return (
    <div className="p-8">
      <h1 className="text-2xl font-bold mb-6">Проекты</h1>
      
      <CreateProjectForm availableLoci={lociRefs} />

      <div className="grid gap-4">
        {projects.map(project => (
          <Link href={`/projects/${project.id}`} key={project.id}>
            <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-100 hover:border-blue-300 transition-colors cursor-pointer flex justify-between items-center">
              <div>
                <h3 className="text-xl font-medium text-slate-800">{project.name}</h3>
                <p className="text-sm text-slate-500 mt-1">
                  Создан: {format(new Date(project.createdAt), 'dd MMM yyyy', { locale: ru })}
                </p>
              </div>
              <div className="text-right">
                <span className="inline-flex items-center justify-center px-3 py-1 bg-blue-50 text-blue-700 rounded-full text-sm font-medium">
                  {project._count.sampleGroups} партий
                </span>
              </div>
            </div>
          </Link>
        ))}
        {projects.length === 0 && (
          <p className="text-slate-500">Нет проектов. Создайте первый проект выше.</p>
        )}
      </div>
    </div>
  );
}
```

### Task 7: Batch Server Actions

**Files:**
- Create: `src/actions/batches.ts`

- [ ] **Step 1: Create Batch Actions**

Create `src/actions/batches.ts`:
```typescript
'use server'

import { prisma } from '@/lib/db';
import { revalidatePath } from 'next/cache';

export async function createBatch(projectId: string, name: string, actualSpecimenCount: number) {
  const project = await prisma.project.findUnique({
    where: { id: projectId },
    include: { projectLoci: true }
  });

  if (!project) throw new Error("Project not found");

  const batch = await prisma.sampleGroup.create({
    data: {
      projectId,
      name,
      actualSpecimenCount,
      batchLocusStatuses: {
        create: project.projectLoci.map(locus => ({
          projectLocusId: locus.id
        }))
      }
    }
  });

  revalidatePath(`/projects/${projectId}`);
  return batch.id;
}

export async function updateBatchDnaStatus(batchId: string, status: string, date: Date | null) {
  await prisma.sampleGroup.update({
    where: { id: batchId },
    data: { dnaStatus: status, dnaDate: date }
  });
  revalidatePath('/projects/[id]', 'page');
  revalidatePath('/batches/[id]', 'page');
}

export async function updateBatchLocusStatus(
  statusId: string, 
  data: { pcrStatus?: string, pcrDate?: Date | null, electrophoresisStatus?: string, repeatType?: string, notes?: string }
) {
  await prisma.batchLocusStatus.update({
    where: { id: statusId },
    data
  });
  revalidatePath('/projects/[id]', 'page');
  revalidatePath('/batches/[id]', 'page');
}
```

### Task 8: Project Page & Batch Creation

**Files:**
- Create: `src/app/projects/[id]/page.tsx`

- [ ] **Step 1: Implement Project Page with Batch list**

Create `src/app/projects/[id]/page.tsx`:
```typescript
import { getProjectDetails } from '@/actions/projects';
import { createBatch } from '@/actions/batches';
import Link from 'next/link';
import { notFound } from 'next/navigation';
import { revalidatePath } from 'next/cache';

export default async function ProjectPage({ params }: { params: { id: string } }) {
  const project = await getProjectDetails(params.id);
  if (!project) notFound();

  async function addBatch(formData: FormData) {
    'use server'
    const name = formData.get('name') as string;
    const count = parseInt(formData.get('count') as string, 10);
    if (name && count) {
      await createBatch(project!.id, name, count);
      revalidatePath(`/projects/${project!.id}`);
    }
  }

  return (
    <div className="p-8">
      <div className="mb-6">
        <Link href="/projects" className="text-blue-600 hover:underline text-sm mb-2 inline-block">← Назад к проектам</Link>
        <h1 className="text-2xl font-bold">{project.name}</h1>
        <p className="text-slate-500 mt-1">Локусы в проекте: {project.projectLoci.map(l => l.name).join(', ')}</p>
      </div>

      <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-100 mb-8">
        <h2 className="text-lg font-semibold mb-4">Добавить партию (Sample Group)</h2>
        <form action={addBatch} className="flex gap-4 items-end">
          <div>
            <label className="block text-sm text-slate-600 mb-1">Название партии</label>
            <input name="name" type="text" required className="border rounded p-2" placeholder="Партия 1" />
          </div>
          <div>
            <label className="block text-sm text-slate-600 mb-1">Кол-во образцов</label>
            <input name="count" type="number" defaultValue="48" required className="border rounded p-2" />
          </div>
          <button type="submit" className="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700">Добавить</button>
        </form>
      </div>

      <div className="grid gap-4">
        {project.sampleGroups.map(batch => (
          <Link href={`/batches/${batch.id}`} key={batch.id}>
            <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-100 hover:border-blue-300 transition-colors">
              <div className="flex justify-between items-center mb-4">
                <h3 className="text-xl font-medium text-slate-800">{batch.name}</h3>
                <span className="text-sm text-slate-500">{batch.actualSpecimenCount} образцов</span>
              </div>
              
              <div className="flex items-center gap-2 text-sm">
                <span className="font-medium text-slate-700">ДНК:</span>
                <span className={`px-2 py-0.5 rounded ${
                  batch.dnaStatus === 'completed' ? 'bg-green-100 text-green-800' : 
                  batch.dnaStatus === 'problem' ? 'bg-red-100 text-red-800' : 'bg-slate-100 text-slate-800'
                }`}>
                  {batch.dnaStatus === 'completed' ? 'Готово' : batch.dnaStatus === 'problem' ? 'Проблема' : 'Не начато'}
                </span>
              </div>
            </div>
          </Link>
        ))}
        {project.sampleGroups.length === 0 && (
          <p className="text-slate-500">В этом проекте пока нет партий.</p>
        )}
      </div>
    </div>
  );
}
```

### Task 9: Excel Export API

**Files:**
- Create: `src/app/api/export/protocol/route.ts`

- [ ] **Step 1: Implement ExcelJS Route Handler**

Create `src/app/api/export/protocol/route.ts`:
```typescript
import { NextRequest, NextResponse } from 'next/server';
import ExcelJS from 'exceljs';
import { format } from 'date-fns';
import { ru } from 'date-fns/locale';

export async function POST(req: NextRequest) {
  try {
    const data = await req.json();
    const { batchName, locusNames, specimenRange, runTimeMinutes, pcrVolume, markerVolume } = data;

    const workbook = new ExcelJS.Workbook();
    const sheet = workbook.addWorksheet('Протокол');

    // Simple Tabular Layout
    sheet.columns = [
      { header: 'Параметр', key: 'param', width: 25 },
      { header: 'Значение', key: 'value', width: 40 },
    ];

    sheet.addRow({ param: 'Дата', value: format(new Date(), 'dd MMM yyyy HH:mm', { locale: ru }) });
    sheet.addRow({ param: 'Партия', value: batchName });
    sheet.addRow({ param: 'Локусы', value: locusNames.join(' + ') });
    sheet.addRow({ param: 'Образцы', value: specimenRange });
    
    const hours = Math.floor(runTimeMinutes / 60);
    const mins = runTimeMinutes % 60;
    sheet.addRow({ param: 'Время фореза', value: `${hours} ч ${mins} мин` });
    
    sheet.addRow({ param: 'ПЦР объем', value: pcrVolume });
    sheet.addRow({ param: 'Маркер объем', value: markerVolume });

    sheet.getRow(1).font = { bold: true };

    const buffer = await workbook.xlsx.writeBuffer();

    return new NextResponse(buffer, {
      headers: {
        'Content-Type': 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet',
        'Content-Disposition': `attachment; filename="protocol_${batchName}.xlsx"`
      }
    });
  } catch (error) {
    console.error(error);
    return new NextResponse('Error generating excel', { status: 500 });
  }
}
```

### Task 10: Protocol Creation Action

**Files:**
- Create: `src/actions/protocols.ts`

- [ ] **Step 1: Implement Protocol Creation Action**

Create `src/actions/protocols.ts`:
```typescript
'use server'

import { prisma } from '@/lib/db';
import { revalidatePath } from 'next/cache';

export async function getEligibleBatchesForProtocol() {
  // Finds sample groups that have at least one locus with PCR completed and Electrophoresis not started
  const batches = await prisma.sampleGroup.findMany({
    where: {
      batchLocusStatuses: {
        some: {
          pcrStatus: 'completed',
          electrophoresisStatus: 'not_started'
        }
      }
    },
    include: {
      batchLocusStatuses: {
        where: {
          pcrStatus: 'completed',
          electrophoresisStatus: 'not_started'
        },
        include: {
          projectLocus: true
        }
      }
    }
  });
  return batches;
}

export async function saveProtocolRecord(gelData: {
  sampleGroupId: string,
  specimenRange: string,
  runTimeMinutes: number,
  pcrVolume: string,
  markerVolume: string,
  locusIds: string[]
}[]) {
  const protocol = await prisma.protocol.create({
    data: {
      gelCount: gelData.length,
      gels: {
        create: gelData.map(g => ({
          sampleGroupId: g.sampleGroupId,
          specimenRange: g.specimenRange,
          runTimeMinutes: g.runTimeMinutes,
          pcrVolume: g.pcrVolume,
          markerVolume: g.markerVolume,
          loci: {
            create: g.locusIds.map(id => ({ projectLocusId: id }))
          }
        }))
      }
    }
  });

  revalidatePath('/protocols/journal');
  return protocol.id;
}
```

### Task 11: Protocol Generator UI

**Files:**
- Create: `src/app/protocols/create/page.tsx`
- Create: `src/components/ProtocolGenerator.tsx`

- [ ] **Step 1: Create ProtocolGenerator Component**

Create `src/components/ProtocolGenerator.tsx`:
```typescript
'use client'

import { useState } from 'react';
import { saveProtocolRecord } from '@/actions/protocols';

type LocusStatus = { id: string, projectLocusId: string, projectLocus: { name: string, timeMinutes: number } };
type Batch = { id: string, name: string, actualSpecimenCount: number, batchLocusStatuses: LocusStatus[] };

export default function ProtocolGenerator({ eligibleBatches }: { eligibleBatches: Batch[] }) {
  const [selectedBatchId, setSelectedBatchId] = useState<string>('');
  const [selectedLocusIds, setSelectedLocusIds] = useState<string[]>([]);
  const [isGenerating, setIsGenerating] = useState(false);

  const selectedBatch = eligibleBatches.find(b => b.id === selectedBatchId);
  const selectedLociData = selectedBatch?.batchLocusStatuses.filter(l => selectedLocusIds.includes(l.projectLocusId)) || [];

  const handleBatchChange = (e: React.ChangeEvent<HTMLSelectElement>) => {
    setSelectedBatchId(e.target.value);
    setSelectedLocusIds([]);
  };

  const toggleLocus = (id: string) => {
    setSelectedLocusIds(prev => prev.includes(id) ? prev.filter(l => l !== id) : [...prev, id]);
  };

  const handleGenerate = async () => {
    if (!selectedBatch || selectedLocusIds.length === 0) return;
    setIsGenerating(true);

    const maxTime = Math.max(...selectedLociData.map(l => l.projectLocus.timeMinutes));
    const specimenRange = `1..${selectedBatch.actualSpecimenCount}`;
    const pcrVolume = "3-3.5 µl";
    const markerVolume = "2.3-2.5 µl";

    try {
      // 1. Generate Excel
      const res = await fetch('/api/export/protocol', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          batchName: selectedBatch.name,
          locusNames: selectedLociData.map(l => l.projectLocus.name),
          specimenRange,
          runTimeMinutes: maxTime,
          pcrVolume,
          markerVolume
        })
      });

      if (!res.ok) throw new Error('Export failed');

      const blob = await res.blob();
      const url = window.URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `protocol_${selectedBatch.name}.xlsx`;
      document.body.appendChild(a);
      a.click();
      a.remove();

      // 2. Save to Journal
      await saveProtocolRecord([{
        sampleGroupId: selectedBatch.id,
        specimenRange,
        runTimeMinutes: maxTime,
        pcrVolume,
        markerVolume,
        locusIds: selectedLocusIds
      }]);

      alert('Протокол сохранен в журнал и скачан.');
      setSelectedBatchId('');
      setSelectedLocusIds([]);
    } catch (e) {
      console.error(e);
      alert('Ошибка при генерации протокола');
    } finally {
      setIsGenerating(false);
    }
  };

  return (
    <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-100 max-w-2xl">
      <div className="mb-6">
        <label className="block text-sm font-medium text-slate-700 mb-2">Выберите партию (Доступны только готовые к форезу)</label>
        <select value={selectedBatchId} onChange={handleBatchChange} className="w-full border rounded-lg p-3 bg-slate-50">
          <option value="">-- Выберите партию --</option>
          {eligibleBatches.map(b => (
            <option key={b.id} value={b.id}>{b.name} ({b.actualSpecimenCount} обр.)</option>
          ))}
        </select>
      </div>

      {selectedBatch && (
        <div className="mb-6 border-t pt-6 border-slate-100">
          <label className="block text-sm font-medium text-slate-700 mb-2">Выберите локусы для мультиплекса</label>
          <div className="flex flex-wrap gap-2">
            {selectedBatch.batchLocusStatuses.map(locus => (
              <label key={locus.projectLocusId} className="flex items-center gap-2 bg-slate-50 border p-3 rounded-lg cursor-pointer hover:bg-slate-100">
                <input 
                  type="checkbox" 
                  checked={selectedLocusIds.includes(locus.projectLocusId)}
                  onChange={() => toggleLocus(locus.projectLocusId)}
                />
                {locus.projectLocus.name}
              </label>
            ))}
          </div>
        </div>
      )}

      {selectedLocusIds.length > 0 && selectedBatch && (
        <div className="mb-6 bg-blue-50 p-4 rounded-lg">
          <h4 className="font-semibold text-blue-900 mb-2">Предпросмотр данных</h4>
          <ul className="text-sm text-blue-800 space-y-1">
            <li>Образцы: 1..{selectedBatch.actualSpecimenCount}</li>
            <li>Время фореза (макс): {Math.max(...selectedLociData.map(l => l.projectLocus.timeMinutes))} мин</li>
          </ul>
        </div>
      )}

      <button 
        onClick={handleGenerate}
        disabled={isGenerating || selectedLocusIds.length === 0}
        className="w-full bg-blue-600 text-white font-medium py-3 rounded-lg hover:bg-blue-700 disabled:opacity-50 disabled:cursor-not-allowed"
      >
        {isGenerating ? 'Генерация...' : 'Скачать Excel и сохранить в Журнал'}
      </button>
    </div>
  );
}
```

- [ ] **Step 2: Create Protocol Page**

Create `src/app/protocols/create/page.tsx`:
```typescript
import { getEligibleBatchesForProtocol } from '@/actions/protocols';
import ProtocolGenerator from '@/components/ProtocolGenerator';

export default async function CreateProtocolPage() {
  const batches = await getEligibleBatchesForProtocol();

  return (
    <div className="p-8">
      <h1 className="text-2xl font-bold mb-6">Создать протокол электрофореза</h1>
      {batches.length === 0 ? (
        <div className="bg-yellow-50 text-yellow-800 p-4 rounded-lg border border-yellow-200">
          Нет партий, готовых к электрофорезу (необходим статус ПЦР "completed" и ЭФ "not_started").
        </div>
      ) : (
        <ProtocolGenerator eligibleBatches={batches} />
      )}
    </div>
  );
}
```

### Task 12: Protocol Journal Screen

**Files:**
- Create: `src/app/protocols/journal/page.tsx`

- [ ] **Step 1: Build Journal Page**

Create `src/app/protocols/journal/page.tsx`:
```typescript
import { prisma } from '@/lib/db';
import { format } from 'date-fns';
import { ru } from 'date-fns/locale';

export default async function ProtocolJournalPage() {
  const protocols = await prisma.protocol.findMany({
    orderBy: { date: 'desc' },
    include: {
      gels: {
        include: {
          sampleGroup: true,
          loci: {
            include: { projectLocus: true }
          }
        }
      }
    }
  });

  return (
    <div className="p-8">
      <h1 className="text-2xl font-bold mb-6">Журнал протоколов</h1>
      
      <div className="bg-white rounded-xl shadow-sm border border-slate-100 overflow-hidden">
        <table className="w-full text-left border-collapse">
          <thead>
            <tr className="bg-slate-50 border-b border-slate-100">
              <th className="p-4 font-medium text-slate-600">Дата</th>
              <th className="p-4 font-medium text-slate-600">Партия</th>
              <th className="p-4 font-medium text-slate-600">Локусы</th>
              <th className="p-4 font-medium text-slate-600">Образцы</th>
              <th className="p-4 font-medium text-slate-600">Время</th>
            </tr>
          </thead>
          <tbody>
            {protocols.flatMap(p => 
              p.gels.map(gel => (
                <tr key={gel.id} className="border-b border-slate-50 last:border-none hover:bg-slate-50/50">
                  <td className="p-4 text-slate-600">{format(new Date(p.date), 'dd MMM yyyy HH:mm', { locale: ru })}</td>
                  <td className="p-4 font-medium">{gel.sampleGroup.name}</td>
                  <td className="p-4 text-slate-600">{gel.loci.map(l => l.projectLocus.name).join(' + ')}</td>
                  <td className="p-4 text-slate-600">{gel.specimenRange}</td>
                  <td className="p-4 text-slate-600">
                    {Math.floor(gel.runTimeMinutes / 60)} ч {gel.runTimeMinutes % 60} мин
                  </td>
                </tr>
              ))
            )}
          </tbody>
        </table>
        {protocols.length === 0 && (
          <div className="p-8 text-center text-slate-500">Журнал пуст.</div>
        )}
      </div>
    </div>
  );
}
```

### Task 13: Dashboard Screen

**Files:**
- Modify: `src/app/page.tsx`

- [ ] **Step 1: Implement Dashboard Stats**

Modify `src/app/page.tsx`:
```typescript
import { prisma } from '@/lib/db';
import Link from 'next/link';

export default async function DashboardPage() {
  const projectCount = await prisma.project.count();
  const batchCount = await prisma.sampleGroup.count();

  // "Ready for calculations": DNA completed, All loci PCR completed, All loci Electrophoresis completed, No problems/repeats
  // Due to SQLite limitations with complex relation queries, we fetch and filter in memory for small datasets.
  const allBatches = await prisma.sampleGroup.findMany({
    include: { batchLocusStatuses: true, project: true }
  });

  const readyBatches = allBatches.filter(b => 
    b.dnaStatus === 'completed' &&
    b.batchLocusStatuses.length > 0 &&
    b.batchLocusStatuses.every(l => 
      l.pcrStatus === 'completed' && 
      l.electrophoresisStatus === 'completed' && 
      l.repeatType === 'NONE'
    )
  );

  const problematicBatches = allBatches.filter(b => 
    b.dnaStatus === 'problem' ||
    b.batchLocusStatuses.some(l => 
      l.pcrStatus === 'problem' || 
      l.electrophoresisStatus === 'problem' || 
      l.repeatType.includes('NEEDED')
    )
  );

  return (
    <div className="p-8">
      <h1 className="text-2xl font-bold mb-6">Дашборд</h1>
      
      <div className="grid grid-cols-2 gap-6 mb-8">
        <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-100 flex flex-col justify-center items-center">
          <span className="text-4xl font-bold text-blue-600">{projectCount}</span>
          <span className="text-slate-500 font-medium mt-2 uppercase tracking-wide text-sm">Проектов</span>
        </div>
        <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-100 flex flex-col justify-center items-center">
          <span className="text-4xl font-bold text-emerald-600">{batchCount}</span>
          <span className="text-slate-500 font-medium mt-2 uppercase tracking-wide text-sm">Партий всего</span>
        </div>
      </div>

      <div className="grid grid-cols-2 gap-6">
        <div className="bg-white rounded-xl shadow-sm border border-emerald-200 overflow-hidden">
          <div className="bg-emerald-50 px-6 py-4 border-b border-emerald-100">
            <h2 className="font-semibold text-emerald-800">Готовы к расчетам ({readyBatches.length})</h2>
          </div>
          <div className="p-4">
            {readyBatches.length === 0 ? <p className="text-slate-500 text-sm">Нет готовых партий.</p> : (
              <ul className="space-y-2">
                {readyBatches.map(b => (
                  <li key={b.id}>
                    <Link href={`/batches/${b.id}`} className="text-emerald-700 hover:underline">
                      {b.project.name} - {b.name}
                    </Link>
                  </li>
                ))}
              </ul>
            )}
          </div>
        </div>

        <div className="bg-white rounded-xl shadow-sm border border-red-200 overflow-hidden">
          <div className="bg-red-50 px-6 py-4 border-b border-red-100">
            <h2 className="font-semibold text-red-800">Проблемные / Требуют повтора ({problematicBatches.length})</h2>
          </div>
          <div className="p-4">
            {problematicBatches.length === 0 ? <p className="text-slate-500 text-sm">Проблем не найдено.</p> : (
              <ul className="space-y-2">
                {problematicBatches.map(b => (
                  <li key={b.id}>
                    <Link href={`/batches/${b.id}`} className="text-red-700 hover:underline">
                      {b.project.name} - {b.name}
                    </Link>
                  </li>
                ))}
              </ul>
            )}
          </div>
        </div>
      </div>
    </div>
  );
}
```
