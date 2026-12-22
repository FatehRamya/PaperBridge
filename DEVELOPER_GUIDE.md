```markdown
# 📚 PaperBridge — Developer & AI Guide

> **Complete technical reference** for understanding, maintaining, and extending PaperBridge.
>
> Audience: **Any developer or AI** working on this project.

---

## 📑 Table of Contents

1. [What is PaperBridge?](#1-what-is-paperbridge)
2. [Tech Stack](#2-tech-stack)
3. [Quick Start](#3-quick-start)
4. [Project Structure](#4-project-structure)
5. [Data Model](#5-data-model)
6. [State Management](#6-state-management)
7. [Feature Deep Dives](#7-feature-deep-dives)
8. [Data Flow](#8-data-flow)
9. [Common Tasks](#9-common-tasks)
10. [Gotchas & Pitfalls](#10-gotchas--pitfalls)
11. [Testing Checklist](#11-testing-checklist)
12. [Build & Deploy](#12-build--deploy)
13. [Glossary](#13-glossary)

---

## 1. What is PaperBridge?

**PaperBridge** is a privacy-first, offline mind-mapping web application.

### Core Principles

| Principle | Implementation |
|-----------|----------------|
| **Privacy by design** | No backend, no tracking, no cloud |
| **Offline-first** | 100% functional without internet |
| **Feature-first** | Code organized by feature, not by type |
| **Single source of truth** | Zustand stores own all state |
| **RTL-native** | Arabic is first-class, not an afterthought |
| **Local-only data** | IndexedDB + localStorage |

### Capabilities

- ✅ Works offline (no server needed)
- ✅ Arabic (RTL) + English (LTR)
- ✅ Android APK packaging
- ✅ Multi-map management
- ✅ Rich text editing + images
- ✅ Export: PNG, PDF, JSON, Markdown
- ✅ Import: JSON, Markdown, XMind
- ✅ 11 built-in templates + custom
- ✅ Search, focus mode, presentation
- ✅ 90+ Lucide icons + 140+ emoji

---

## 2. Tech Stack

### Core Dependencies

| Library | Version | Purpose |
|---------|---------|---------|
| React | 18.3 | UI framework |
| TypeScript | 5.6 | Type safety |
| Vite | 5.4 | Build tool |
| Zustand | 5.0 | State management |
| @xyflow/react | 12.3 | Mind map canvas |
| @tiptap/react | 2.7 | Rich text editor |
| Dexie | 4.0 | IndexedDB wrapper |
| i18next | 23.15 | Internationalization |
| react-i18next | 15.0 | React i18n bindings |
| lucide-react | 0.451 | Vector icons |
| html-to-image | 1.11 | PNG export |
| jspdf | 2.5 | PDF export |
| jszip | 3.10 | XMind parsing |
| dagre | 0.8 | Auto-layout |
| clsx | 2.1 | Class name helper |
| @capacitor/* | 6.1 | APK packaging |
| @fontsource-variable/cairo | 5.0 | Arabic font |
| @fontsource-variable/inter | 5.0 | Latin font |

### Dev Dependencies

- `@types/*` — TypeScript definitions
- `@vitejs/plugin-react` — JSX transform
- `typescript` — Compiler
- `vite` — Dev server + build
- `sharp` — SVG → PNG icon generation

### Not Used (intentional)

- ❌ Redux — overkill
- ❌ React Router — single-page app
- ❌ TailwindCSS — CSS variables + custom CSS
- ❌ Material UI — custom design system

---

## 3. Quick Start

### Prerequisites

- Node.js 20+
- npm 10+
- Git (optional)

### Installation

```bash
git clone https://github.com/FatehRamya/paperbridge.git
cd paperbridge
npm install
```

### Development

```bash
npm run dev
# → http://localhost:5173
```

### Production Build

```bash
npm run build
# Output: ./dist/
```

### Available Scripts

| Command | Action |
|---------|--------|
| `npm run dev` | Start Vite dev server |
| `npm run build` | TypeScript check + Vite build |
| `npm run preview` | Serve dist/ locally |
| `npx vite build` | Build without TS check |
| `npx tsc --noEmit` | Type check only |
| `node scripts/generate-icons.mjs` | Regenerate icons from SVG |
| `npm run cap:sync` | Copy dist → android |
| `npm run cap:add-android` | Create android/ folder |
| `npm run cap:open-android` | Open Android Studio |

---

## 4. Project Structure

### Complete Tree

```
paperbridge/
├── public/
│   ├── favicon.svg              # Main icon (vector)
│   └── icons/                   # Generated PNGs (7 sizes)
│
├── scripts/
│   └── generate-icons.mjs       # SVG → PNG generator
│
├── src/
│   ├── main.tsx                 # React entry
│   ├── App.tsx                  # Root component
│   ├── App.css
│   │
│   ├── app/                     # Application-level config
│   │   ├── config/
│   │   │   └── appConfig.ts     # Global config
│   │   └── providers/
│   │       ├── ThemeProvider.tsx
│   │       └── RootProviders.tsx
│   │
│   ├── locales/                 # i18n
│   │   ├── index.ts
│   │   ├── ar/
│   │   │   ├── common.json
│   │   │   ├── mindmap.json
│   │   │   ├── editor.json
│   │   │   └── templates.json
│   │   └── en/
│   │       └── (same 4 files)
│   │
│   ├── styles/
│   │   ├── tokens.css           # Design tokens
│   │   ├── globals.css
│   │   └── themes/
│   │       ├── light.css
│   │       └── dark.css
│   │
│   ├── shared/
│   │   ├── components/
│   │   │   ├── ThemeToggle.tsx
│   │   │   ├── ThemeToggle.css
│   │   │   ├── LanguageToggle.tsx
│   │   │   └── LanguageToggle.css
│   │   ├── hooks/
│   │   │   └── useIsMobile.ts
│   │   └── utils/
│   │       └── cn.ts
│   │
│   └── features/
│       ├── mindmap/
│       │   ├── MindMapPage.tsx
│       │   ├── MindMapPage.css
│       │   ├── flowInstance.ts
│       │   ├── components/
│       │   │   ├── MindMapCanvas.tsx
│       │   │   ├── MindMapCanvas.css
│       │   │   ├── MindMapNode.tsx
│       │   │   ├── MindMapNode.css
│       │   │   ├── Toolbar.tsx
│       │   │   ├── ToolbarContent.tsx
│       │   │   ├── Toolbar.css
│       │   │   ├── MobileToolbar.tsx
│       │   │   ├── MobileToolbar.css
│       │   │   ├── ContextMenu.tsx
│       │   │   ├── ContextMenu.css
│       │   │   ├── IconPicker.tsx
│       │   │   └── IconPicker.css
│       │   ├── hooks/
│       │   │   ├── useKeyboard.ts
│       │   │   ├── useAutoSave.ts
│       │   │   └── useFocusMode.ts
│       │   ├── store/
│       │   │   ├── mindmapStore.ts
│       │   │   └── types.ts
│       │   └── utils/
│       │       ├── layout.ts
│       │       ├── visibility.ts
│       │       └── iconLibrary.ts
│       │
│       ├── editor/
│       │   ├── RichTextEditor.tsx
│       │   ├── EditorToolbar.tsx
│       │   ├── editor.css
│       │   ├── imageUtils.ts
│       │   └── extensions/
│       │       ├── index.ts
│       │       └── imageExtension.ts
│       │
│       ├── templates/
│       │   ├── templates.ts
│       │   ├── TemplateGallery.tsx
│       │   └── TemplateGallery.css
│       │
│       ├── export-import/
│       │   ├── ExportImportMenu.tsx
│       │   ├── ExportImportMenu.css
│       │   ├── utils.ts
│       │   ├── exporters/
│       │   │   ├── jsonExporter.ts
│       │   │   ├── imageExporter.ts
│       │   │   ├── markdownExporter.ts
│       │   │   └── pdfExporter.ts
│       │   └── importers/
│       │       ├── jsonImporter.ts
│       │       ├── markdownImporter.ts
│       │       └── xmindImporter.ts
│       │
│       ├── storage/
│       │   ├── db.ts
│       │   └── repository.ts
│       │
│       ├── maps/
│       │   ├── useMaps.ts
│       │   ├── MapsDrawer.tsx
│       │   └── MapsDrawer.css
│       │
│       ├── search/
│       │   ├── SearchBar.tsx
│       │   └── SearchBar.css
│       │
│       └── presentation/
│           ├── presentationStore.ts
│           ├── PresentationControls.tsx
│           └── PresentationControls.css
│
├── index.html
├── package.json
├── vite.config.ts
├── tsconfig.json
├── capacitor.config.ts
├── README.md
└── DEVELOPER_GUIDE.md
```

### Path Aliases

Configured in `vite.config.ts` and `tsconfig.json`:

| Alias | Path |
|-------|------|
| `@/*` | `src/*` |
| `@features/*` | `src/features/*` |
| `@shared/*` | `src/shared/*` |
| `@app/*` | `src/app/*` |

**Usage:**
```typescript
import { cn } from '@shared/utils/cn';
import { useMindMapStore } from '@features/mindmap/store/mindmapStore';
```

---

## 5. Data Model

### Core Types (`features/mindmap/store/types.ts`)

```typescript
export type NodeStyle = 'default' | 'root' | 'idea' | 'task' | 'question' | 'note';

export interface MindMapNodeData {
  label: string;              // Plain text (used for search + exports)
  html?: string;              // Rich HTML (from TipTap)
  icon?: string;              // Lucide icon name OR emoji
  style: NodeStyle;           // Determines color
  color?: string;             // Cached hex color
  collapsed?: boolean;        // If true, children hidden
  _childCount?: number;       // Computed at render time
}

export type MindMapNode = Node<MindMapNodeData>;  // from @xyflow/react
export type MindMapEdge = Edge;                    // from @xyflow/react

export const NODE_STYLE_COLORS: Record<NodeStyle, {
  bg: string;
  border: string;
  text: string;
}> = {
  default:  { bg: '#6366f1', border: '#4f46e5', text: '#ffffff' },
  root:     { bg: '#8b5cf6', border: '#7c3aed', text: '#ffffff' },
  idea:     { bg: '#10b981', border: '#059669', text: '#ffffff' },
  task:     { bg: '#f59e0b', border: '#d97706', text: '#ffffff' },
  question: { bg: '#3b82f6', border: '#2563eb', text: '#ffffff' },
  note:     { bg: '#64748b', border: '#475569', text: '#ffffff' },
};
```

### Stored Data (`features/storage/db.ts`)

```typescript
export interface StoredMindMap {
  id: string;              // e.g., "map_1702345678_abc"
  title: string;
  nodes: MindMapNode[];
  edges: MindMapEdge[];
  createdAt: number;       // Unix ms
  updatedAt: number;       // Unix ms
}

export interface StoredTemplate {
  id: string;
  name: string;
  description: string;
  icon: string;            // Emoji
  color: string;           // Hex
  nodes: MindMapNode[];
  edges: MindMapEdge[];
  createdAt: number;
}

export interface KeyValue {
  key: string;
  value: string;
}
```

### IndexedDB Schema (Dexie)

**Database name:** `mindflow-db` *(do not change — data preserved)*

| Version | Tables |
|---------|--------|
| 1 | `mindmaps`: `id` (PK), `updatedAt`, `title` |
| 1 | `kv`: `key` (PK) |
| 2 | `templates`: `id` (PK), `createdAt` |

**Migration rule:** Add new version blocks. Never remove old ones.

```typescript
this.version(1).stores({
  mindmaps: 'id, updatedAt, title',
  kv: 'key',
});
this.version(2).stores({
  templates: 'id, createdAt',
});
```

### LocalStorage Keys

| Key | Values | Used by |
|-----|--------|---------|
| `mindflow:theme` | `light` \| `dark` \| `system` | `ThemeProvider` |
| `mindflow:lang` | `ar` \| `en` | `i18next` |

**Do not rename.** Users would lose preferences.

### Special IDs

- **`root`** — Main topic. Cannot be deleted. Always exists.
- **`node_<timestamp>_<random>`** — Regular node IDs.
- **`map_<timestamp>_<random>`** — Map IDs.
- **`tpl_<timestamp>_<random>`** — Template IDs.

---

## 6. State Management

### Stores

| Store | File | Manages |
|-------|------|---------|
| `useMindMapStore` | `features/mindmap/store/mindmapStore.ts` | Current map: nodes, edges, history, selection |
| `useMapsStore` | `features/maps/useMaps.ts` | All maps list, current map CRUD |
| `useFocusMode` | `features/mindmap/hooks/useFocusMode.ts` | Focus mode boolean |
| `useSearchStore` | `features/mindmap/hooks/useKeyboard.ts` | Search bar visibility |
| `usePresentationStore` | `features/presentation/presentationStore.ts` | Presentation mode + BFS order |

### Context (only one)

`ThemeProvider` uses React Context because:
- Reacts to `window.matchMedia` changes
- Read by few components
- Rarely changes

Everything else uses Zustand.

### Zustand Usage

```typescript
// ✅ Subscribe to specific slice
const nodes = useMindMapStore((s) => s.nodes);
const addNode = useMindMapStore((s) => s.addNode);

// ✅ Outside React
const state = useMindMapStore.getState();
state.addNode('root');

// ❌ Bad — re-renders on every change
const store = useMindMapStore();
```

### History System (Undo/Redo)

**Snapshot-based** (not command-based):

```typescript
interface HistoryEntry {
  nodes: MindMapNode[];
  edges: MindMapEdge[];
}

// Store keeps:
past: HistoryEntry[];    // Max 50
future: HistoryEntry[];  // For redo

const MAX_HISTORY = 50;

const snap = (s) => ({ nodes: s.nodes, edges: s.edges });

const withHistory = (s: MindMapState) => ({
  past: [...s.past.slice(-(MAX_HISTORY - 1)), snap(s)],
  future: [] as HistoryEntry[],
});
```

**Rules:**
- Mutating actions call `withHistory()` before mutation
- Read-only changes (drag via `onNodesChange`) don't — drag handler calls `snapshot()` separately
- Map switch **clears** history
- Template apply **preserves** history (undoable)

### mindmapStore Actions

| Action | Description |
|--------|-------------|
| `snapshot()` | Save current state for undo |
| `undo()` / `redo()` | Time travel |
| `onNodesChange(changes)` | React Flow → store (position changes) |
| `onEdgesChange(changes)` | React Flow → store |
| `onConnect(connection)` | New edge created |
| `addNode(parentId, style)` | Add child node |
| `updateNodeLabel(id, label)` | Change plain label |
| `updateNodeHtml(id, html, label)` | Change rich content |
| `updateNodeStyle(id, style)` | Change node type |
| `updateNodeIcon(id, icon)` | Change icon |
| `toggleCollapse(id)` | Collapse/expand children |
| `deleteNode(id)` | Delete node + edges |
| `setSelectedNode(id)` | Update selection |
| `reset()` | Clear map to root only |

---

## 7. Feature Deep Dives

### 7.1 Mind Map Canvas

**File:** `features/mindmap/components/MindMapCanvas.tsx`

```typescript
<ReactFlow
  nodes={renderNodes}              // Filtered by visibility
  edges={visibility.edges}
  nodeTypes={{ mindNode: MindMapNode }}
  onNodesChange={onNodesChange}
  onEdgesChange={onEdgesChange}
  onConnect={onConnect}
  onNodeDragStart={() => snapshot()}
  onNodeContextMenu={(e, node) => {
    e.preventDefault();
    setCtx({ nodeId: node.id, x: e.clientX, y: e.clientY });
  }}
  onInit={setFlowInstance as any}
  fitView
  fitViewOptions={{ padding: 0.3 }}
  minZoom={0.2}
  maxZoom={2}
>
  <Background variant="dots" />
  <Controls position="bottom-left" />
  <MiniMap position="bottom-right" />
</ReactFlow>
```

### 7.2 Collapse/Expand

**File:** `features/mindmap/utils/visibility.ts`

**Algorithm:**
```
1. Find all nodes with data.collapsed = true
2. BFS from those nodes, marking all descendants as "hidden"
3. Return filtered nodes + edges
4. Also return childCounts map (for badge display)
```

**Important:** Data is NOT mutated. Filtering happens at render time.

```typescript
const visibility = useMemo(
  () => computeVisibility(nodes, edges),
  [nodes, edges]
);

const renderNodes = visibility.nodes.map((n) => ({
  ...n,
  data: {
    ...n.data,
    _childCount: visibility.childCounts.get(n.id) ?? 0,
  },
}));
```

### 7.3 Auto Layout

**File:** `features/mindmap/utils/layout.ts`

| Type | Algorithm | Uses |
|------|-----------|------|
| `LR` | Dagre, `rankdir: 'LR'` | Left-to-right tree |
| `TB` | Dagre, `rankdir: 'TB'` | Top-to-bottom tree |
| `circular` | Custom BFS + concentric circles | Radial |

**Dagre example:**
```typescript
const g = new dagre.graphlib.Graph();
g.setGraph({ rankdir: 'LR', nodesep: 50, ranksep: 120 });
g.setDefaultEdgeLabel(() => ({}));

for (const node of nodes) {
  g.setNode(node.id, { width: w, height: h });
}
for (const edge of edges) {
  g.setEdge(edge.source, edge.target);
}

dagre.layout(g);

return nodes.map((node) => {
  const pos = g.node(node.id);
  return { ...node, position: { x: pos.x - w / 2, y: pos.y - h / 2 } };
});
```

**Circular algorithm:**
```
1. Find root (node without incoming edges)
2. BFS levels from root
3. Place level N nodes on circle: radius = N * 320
4. Distribute children around parent's angle
```

### 7.4 Node Component

**File:** `features/mindmap/components/MindMapNode.tsx`

**States:**
- **Normal** — Renders `html` + optional icon
- **Selected** — White outline
- **Editing** — Embedded `<RichTextEditor>`
- **Collapsed** — Shows "N children" badge

**Handles:**
```typescript
<Handle type="target" position={Position.Left} />
<Handle type="source" position={Position.Right} />
```

**Save flow:**
```typescript
const save = () => {
  const tmp = document.createElement('div');
  tmp.innerHTML = draftHtml;
  const text = (tmp.textContent ?? '').trim() || data.label;
  updateNodeHtml(id, draftHtml, text);  // Save both
  setEditing(false);
};
```

**Why both?** HTML for display, plain text for search/exports.

### 7.5 Keyboard Shortcuts

**File:** `features/mindmap/hooks/useKeyboard.ts`

```typescript
const handler = (e: KeyboardEvent) => {
  const target = e.target as HTMLElement;
  const isInput =
    target.tagName === 'INPUT' ||
    target.tagName === 'TEXTAREA' ||
    target.isContentEditable;

  // Undo/Redo work inside inputs
  if ((e.ctrlKey || e.metaKey) && e.key === 'z') {
    e.preventDefault();
    if (e.shiftKey) redo(); else undo();
    return;
  }
  if ((e.ctrlKey || e.metaKey) && e.key === 'y') {
    e.preventDefault();
    redo();
    return;
  }

  // Search works inside inputs
  if ((e.ctrlKey || e.metaKey) && e.key === 'f') {
    e.preventDefault();
    useSearchStore.getState().toggle();
    return;
  }

  if (isInput) return;  // Skip below if typing

  if (e.key === 'Tab') {
    e.preventDefault();
    addNode(selectedNodeId ?? 'root', 'default');
  }
  if (e.key === 'Enter' && !e.shiftKey) {
    e.preventDefault();
    const parent = edges.find((ed) => ed.target === selectedNodeId);
    addNode(parent?.source ?? null, 'default');
  }
  if (e.key === 'Delete' || e.key === 'Backspace') {
    if (selectedNodeId && selectedNodeId !== 'root') {
      e.preventDefault();
      deleteNode(selectedNodeId);
    }
  }
  if (e.key.toLowerCase() === 'f' && !e.ctrlKey && !e.metaKey) {
    e.preventDefault();
    useFocusMode.getState().toggle();
  }
};
```

**Shortcut table:**

| Key | Action | Skipped if input |
|-----|--------|:----------------:|
| `Tab` | Add child | Yes |
| `Enter` | Add sibling | Yes |
| `Delete`/`Backspace` | Delete node | Yes |
| `F` | Focus mode | Yes |
| `Ctrl+Z` | Undo | No |
| `Ctrl+Y` | Redo | No |
| `Ctrl+F` | Search | No |

### 7.6 Auto-Save

**File:** `features/mindmap/hooks/useAutoSave.ts`

```typescript
const ready = useRef(false);

// 1. Load on mount
useEffect(() => {
  (async () => {
    const saved = await mindMapRepo.loadCurrent();
    if (saved) {
      useMindMapStore.setState({
        nodes: saved.nodes,
        edges: saved.edges,
        selectedNodeId: null,
        past: [],
        future: [],
      });
    }
    ready.current = true;
  })();
}, []);

// 2. Save on change (debounced)
useEffect(() => {
  if (!ready.current) return;
  if (timer.current) clearTimeout(timer.current);
  timer.current = setTimeout(() => {
    mindMapRepo.saveCurrent(nodes, edges).catch(console.error);
  }, 800);
  return () => clearTimeout(timer.current);
}, [nodes, edges]);
```

**Why 800ms?** Balance between user experience and write frequency.

**Why `ready` flag?** Prevents overwriting loaded data with initial state on first render.

### 7.7 Rich Text Editor

**File:** `features/editor/RichTextEditor.tsx`

**Extensions:**
```typescript
export const editorExtensions = [
  StarterKit.configure({ heading: { levels: [1, 2, 3] } }),
  Underline,
  Link.configure({ openOnClick: false }),
  TextStyle,
  Color,
  Highlight.configure({ multicolor: true }),
  Placeholder.configure({ placeholder: '...' }),
  ImageExtension,  // base64 allowed
];
```

**Special handlers:**

```typescript
// Ctrl+Enter = save, Esc = cancel
handleKeyDown: (_, event) => {
  if (event.key === 'Escape') { onCancel(); return true; }
  if (event.key === 'Enter' && (event.ctrlKey || event.metaKey)) {
    onSave();
    return true;
  }
  return false;
}

// Paste image
handlePaste: (_, event) => {
  for (const item of Array.from(event.clipboardData?.items ?? [])) {
    if (item.type.startsWith('image/')) {
      event.preventDefault();
      const file = item.getAsFile();
      if (file) {
        fileToCompressedDataUrl(file).then((dataUrl) => {
          editorRef.current?.chain().focus().setImage({ src: dataUrl }).run();
        });
      }
      return true;
    }
  }
  return false;
}

// Drop image
handleDrop: (_, event) => {
  const files = Array.from(event.dataTransfer?.files ?? []);
  const image = files.find((f) => f.type.startsWith('image/'));
  if (image) {
    event.preventDefault();
    // ... compress + insert
    return true;
  }
  return false;
}
```

**Image compression (`imageUtils.ts`):**

```typescript
const MAX_WIDTH = 800;
const JPEG_QUALITY = 0.85;

export async function fileToCompressedDataUrl(file: File): Promise<string> {
  if (!file.type.startsWith('image/')) throw new Error('Not an image');
  if (file.size > 6 * 1024 * 1024) throw new Error('Too large');
  
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onload = () => {
      const img = new Image();
      img.onload = () => {
        const canvas = document.createElement('canvas');
        let { width, height } = img;
        if (width > MAX_WIDTH) {
          height = (height * MAX_WIDTH) / width;
          width = MAX_WIDTH;
        }
        canvas.width = width;
        canvas.height = height;
        ctx.drawImage(img, 0, 0, width, height);
        resolve(canvas.toDataURL('image/jpeg', JPEG_QUALITY));
      };
      img.src = reader.result as string;
    };
    reader.readAsDataURL(file);
  });
}
```

### 7.8 Storage

**File:** `features/storage/db.ts`

```typescript
class MindFlowDB extends Dexie {
  mindmaps!: Table<StoredMindMap, string>;
  kv!: Table<KeyValue, string>;
  templates!: Table<StoredTemplate, string>;

  constructor() {
    super('mindflow-db');
    this.version(1).stores({
      mindmaps: 'id, updatedAt, title',
      kv: 'key',
    });
    this.version(2).stores({
      templates: 'id, createdAt',
    });
  }
}

export const db = new MindFlowDB();
```

**File:** `features/storage/repository.ts`

```typescript
export const mindMapRepo = {
  async saveCurrent(nodes, edges, title?): Promise<StoredMindMap>
  async loadCurrent(): Promise<StoredMindMap | null>
  async listAll(): Promise<StoredMindMap[]>
  async getById(id): Promise<StoredMindMap | null>
  async create(title, nodes?, edges?): Promise<StoredMindMap>
  async rename(id, title): Promise<void>
  async setCurrent(id): Promise<void>
  async delete(id): Promise<void>
};

export const templateRepo = {
  async save(name, description, icon, color, nodes, edges): Promise<StoredTemplate>
  async list(): Promise<StoredTemplate[]>
  async delete(id): Promise<void>
};
```

**Current map tracking:**

```typescript
// kv table stores: { key: 'current-mindmap-id', value: '<id>' }
await db.kv.put({ key: 'current-mindmap-id', value: mapId });
```

**Delete behavior:** If current map deleted, switches to next most-recently updated map.

### 7.9 Multi-Map Management

**File:** `features/maps/useMaps.ts`

```typescript
interface MapsState {
  maps: StoredMindMap[];
  currentId: string | null;
  loading: boolean;

  refresh(): Promise<void>;
  createMap(title): Promise<StoredMindMap>;
  switchTo(id): Promise<void>;
  rename(id, title): Promise<void>;
  remove(id): Promise<void>;
  duplicate(id): Promise<void>;
}
```

**Critical: `switchTo` clears history:**

```typescript
switchTo: async (id) => {
  const map = await mindMapRepo.getById(id);
  await mindMapRepo.setCurrent(id);
  useMindMapStore.setState({
    nodes: map.nodes,
    edges: map.edges,
    selectedNodeId: null,
    past: [],      // ⚠️ MUST clear
    future: [],    // ⚠️ MUST clear
  });
  await get().refresh();
}
```

**Why?** Otherwise Ctrl+Z would restore nodes from the previous map.

### 7.10 Export/Import

**Exporters:**

| Format | Method |
|--------|--------|
| JSON | Serialize `nodes + edges` |
| PNG | `html-to-image` on `.react-flow` |
| PDF | PNG → jsPDF → save |
| Markdown | BFS walk → `# ## ###` |

**PNG filter:**
```typescript
filter: (node) => {
  const c = node.className as string;
  return !c.includes('react-flow__controls')
      && !c.includes('react-flow__minimap')
      && !c.includes('react-flow__attribution')
      && !c.includes('react-flow__panel');
}
```

**Importers:**

| Format | Parser |
|--------|--------|
| JSON | `JSON.parse` + validate |
| Markdown | `#` depth = level, stack-based parent |
| XMind | ZIP → `content.json` (Zen) or `content.xml` (Legacy) |

**XMind format:**
- **Zen** (v2018+): `content.json` inside ZIP
- **Legacy** (v7-): `content.xml` inside ZIP

Tries JSON first, falls back to XML.

### 7.11 Templates

**File:** `features/templates/templates.ts`

```typescript
export interface Template {
  id: string;
  icon: string;          // Emoji
  color: string;         // Hex
  build: () => { nodes: MindMapNode[]; edges: MindMapEdge[] };
}

export const templates: Template[] = [
  {
    id: 'blank',
    icon: '✨',
    color: '#6366f1',
    build: () => ({
      nodes: [node('root', ROOT(), 0, 0, 'root')],
      edges: [],
    }),
  },
  // ... 10 more
];
```

**i18n integration:**

```typescript
const T = (key: string, opts?: any): string =>
  String(i18n.t(`templates:nodes.${key}`, opts));

const NAME = (id: string): string =>
  String(i18n.t(`templates:items.${id}.name`));
```

**Why `String()`?** `i18n.t()` return type can be object — force string.

**Template application:**

```typescript
const applyBuiltIn = (id: string) => {
  const tpl = builtInTemplates.find((x) => x.id === id);
  const { nodes, edges } = tpl.build();  // ← i18n.t() runs now
  useMindMapStore.setState({ nodes, edges, selectedNodeId: null });
};
```

**Implication:** Template language = current i18n language at build time.

### 7.12 Search

**File:** `features/search/SearchBar.tsx`

**Matching logic:**
```typescript
const matches = useMemo(() => {
  const q = query.trim().toLowerCase();
  if (!q) return [];
  return nodes.filter((n) => {
    const label = (n.data.label as string)?.toLowerCase() ?? '';
    const text = ((n.data.html as string) ?? '').toLowerCase();
    return label.includes(q) || text.includes(q);
  });
}, [query, nodes]);
```

**Navigation:**
```typescript
const goTo = (index: number) => {
  if (matches.length === 0) return;
  const i = ((index % matches.length) + matches.length) % matches.length;
  setCurrentIndex(i);
  const target = matches[i];
  setSelectedNode(target.id);
  
  const flow = getFlowInstance();
  flow?.setCenter(target.position.x + 100, target.position.y + 30, {
    zoom: 1.2,
    duration: 400,
  });
};
```

### 7.13 Presentation Mode

**File:** `features/presentation/presentationStore.ts`

**BFS order:**
```typescript
function computeOrder(): string[] {
  const { nodes, edges } = useMindMapStore.getState();
  const childrenOf = new Map<string, string[]>();
  for (const e of edges) {
    if (!childrenOf.has(e.source)) childrenOf.set(e.source, []);
    childrenOf.get(e.source)!.push(e.target);
  }
  const targets = new Set(edges.map((e) => e.target));
  const root = nodes.find((n) => !targets.has(n.id)) ?? nodes[0];
  
  const order: string[] = [];
  const visited = new Set<string>();
  const queue: string[] = [root.id];
  
  while (queue.length > 0) {
    const id = queue.shift()!;
    if (visited.has(id)) continue;
    visited.add(id);
    order.push(id);
    for (const c of childrenOf.get(id) ?? []) queue.push(c);
  }
  return order;
}
```

**Focus behavior:**
```typescript
flow.setCenter(node.x + w/2, node.y + h/2, {
  zoom: 1.4,
  duration: 500,
});
```

**Keyboard:**
- `→` / `↓` / `Space` / `PageDown` = next
- `←` / `↑` / `PageUp` = prev
- `Esc` = exit

### 7.14 Icons

**Files:**
- `features/mindmap/utils/iconLibrary.ts` — Lucide icon map
- `features/mindmap/components/IconPicker.tsx` — Picker UI

**Two systems:**

1. **Lucide** (vector, ~90 icons)
2. **Emoji** (colorful, ~140)

**Storage:** `node.data.icon` = Lucide name OR emoji character.

**Detection:**
```typescript
export function isLucideIcon(icon: string | undefined): icon is LucideIconName {
  return !!icon && icon in LUCIDE_ICONS;
}
```

**Rendering:**
```typescript
const IconComp = data.icon ? getLucideIcon(data.icon) : null;
// If IconComp → <IconComp />
// Else → render as text (emoji)
```

### 7.15 i18n

**Structure:**
```
locales/
├── index.ts       # i18next config
├── ar/            # 4 namespaces
│   ├── common.json
│   ├── mindmap.json
│   ├── editor.json
│   └── templates.json
└── en/            # 4 namespaces (same)
```

**Namespaces:**

| Namespace | Contains |
|-----------|----------|
| `common` | General UI (save, cancel, delete) |
| `mindmap` | Mind map specific |
| `editor` | Rich text editor |
| `templates` | Template names + node labels |

**In components:**
```typescript
const { t } = useTranslation('mindmap');
t('toolbar.add');                // → "إضافة" / "Add"
t('maps.nodes', { count: 5 });   // → "5 عقدة" / "5 nodes"
```

**Outside React:**
```typescript
import i18n from '@/locales';
const label = i18n.t('mindmap:node.newNode');  // Explicit namespace
```

**Configuration:**
```typescript
i18n
  .use(LanguageDetector)
  .use(initReactI18next)
  .init({
    resources,
    fallbackLng: 'ar',
    supportedLngs: ['ar', 'en'],
    defaultNS: 'common',
    ns: ['common', 'mindmap', 'editor', 'templates'],
    interpolation: { escapeValue: false },
    detection: {
      order: ['localStorage', 'navigator'],
      lookupLocalStorage: 'mindflow:lang',
      caches: ['localStorage'],
    },
  });
```

### 7.16 Theming

**Design tokens** (`styles/tokens.css`):

```css
:root {
  /* Colors */
  --primary-500: #6366f1;
  --accent-500: #10b981;
  --color-danger: #ef4444;
  
  /* Typography */
  --font-arabic: 'Cairo Variable', 'Cairo', system-ui, sans-serif;
  --font-latin: 'Inter Variable', 'Inter', system-ui, sans-serif;
  --text-xs: 0.75rem;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.125rem;
  
  /* Spacing */
  --space-1: 4px;
  --space-2: 8px;
  --space-4: 16px;
  --space-8: 32px;
  
  /* Radius */
  --radius-sm: 6px;
  --radius-md: 10px;
  --radius-lg: 14px;
  --radius-xl: 20px;
  --radius-full: 9999px;
  
  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(0,0,0,.05);
  --shadow-md: 0 4px 12px rgba(0,0,0,.08);
  --shadow-lg: 0 10px 30px rgba(0,0,0,.12);
  
  /* Motion */
  --ease: cubic-bezier(0.4, 0, 0.2, 1);
  --dur-fast: 150ms;
  --dur-base: 220ms;
  --dur-slow: 350ms;
}
```

**Theme files** (`styles/themes/light.css` + `dark.css`):

```css
[data-theme="dark"] {
  --bg-app: #0b0f1a;
  --bg-surface: #141923;
  --bg-surface-2: #1e2430;
  --bg-hover: rgba(129, 140, 248, 0.12);
  --bg-selected: rgba(129, 140, 248, 0.22);
  --text-primary: #f1f5f9;
  --text-secondary: #cbd5e1;
  --text-muted: #64748b;
  --border-subtle: #2a3140;
  --border-strong: #3a4152;
  --canvas-bg: #0f141e;
  --edge-color: #4b5563;
}
```

**Provider** (`ThemeProvider.tsx`):
```typescript
export function ThemeProvider({ children }) {
  const [theme, setThemeState] = useState<ThemeMode>(() => {
    const stored = localStorage.getItem('mindflow:theme');
    return stored ?? 'system';
  });
  
  const [systemTheme, setSystemTheme] = useState(getSystemTheme);
  
  useEffect(() => {
    const mq = window.matchMedia('(prefers-color-scheme: dark)');
    const handler = (e: MediaQueryListEvent) => 
      setSystemTheme(e.matches ? 'dark' : 'light');
    mq.addEventListener('change', handler);
    return () => mq.removeEventListener('change', handler);
  }, []);
  
  const resolvedTheme = theme === 'system' ? systemTheme : theme;
  
  useEffect(() => {
    document.documentElement.setAttribute('data-theme', resolvedTheme);
  }, [resolvedTheme]);
  
  const setTheme = (newTheme: ThemeMode) => {
    setThemeState(newTheme);
    localStorage.setItem('mindflow:theme', newTheme);
  };
  
  // ...
}
```

**Theme switching = pure CSS** — no component re-renders.

---

## 8. Data Flow

### App Boot

```
1. index.html loads
2. main.tsx → <RootProviders><App /></RootProviders>
3. RootProviders:
   - imports '@/locales' → i18n initialized
   - wraps in <ThemeProvider>
4. App renders:
   - <Header> with <LanguageToggle> + <ThemeToggle>
   - <MindMapPage>
5. MindMapPage → useAutoSave()
   - Loads current map from IndexedDB
   - Sets mindmapStore state
6. MindMapCanvas renders ReactFlow
7. Ready for input
```

### Add Node (Tab key)

```
User presses Tab
  ↓
useKeyboard handler
  ├─ isInput? No
  ├─ key = 'Tab'
  └─ addNode(selectedNodeId ?? 'root')
  ↓
mindmapStore.addNode()
  ├─ genId() → 'node_<ts>_<rand>'
  ├─ newNode = { id, type: 'mindNode', position, data }
  ├─ newEdge = { id, source: parentId, target: newId }
  ├─ set((s) => ({
  │    ...withHistory(s),       ← Save state
  │    nodes: [...s.nodes, newNode],
  │    edges: [...s.edges, newEdge],
  │    selectedNodeId: newId,
  │  }))
  └─ return newId
  ↓
React Flow re-renders (nodes/edges changed)
  ↓
MindMapCanvas → computeVisibility()
  ↓
New node visible + selected
  ↓
useAutoSave → setTimeout(800ms) → saveCurrent()
  ↓
IndexedDB updated
```

### Switch Map

```
User clicks map in MapsDrawer
  ↓
useMaps.switchTo(id)
  ├─ mindMapRepo.getById(id)
  ├─ mindMapRepo.setCurrent(id)         ← Update kv table
  ├─ useMindMapStore.setState({
  │    nodes: map.nodes,
  │    edges: map.edges,
  │    selectedNodeId: null,
  │    past: [],                        ← MUST clear
  │    future: [],                      ← MUST clear
  │  })
  └─ refresh()                          ← Update maps list
  ↓
React Flow re-renders
  ↓
useAutoSave → schedules save (saves NEW map to current key)
```

### Apply Template

```
User clicks template
  ↓
TemplateGallery.applyBuiltIn(id)
  ├─ templates.find(t => t.id === id)
  ├─ tpl.build() → { nodes, edges }     ← i18n.t() runs
  ├─ useMindMapStore.setState({
  │    nodes, edges, selectedNodeId: null
  │  })
  │  ⚠️ No history clear — undoable
  └─ onClose()
  ↓
React Flow renders
  ↓
useAutoSave → saves state
```

---

## 9. Common Tasks

### Add a Node Style

1. `features/mindmap/store/types.ts`:
   ```typescript
   export type NodeStyle = 'default' | 'root' | 'idea' | 'task' | 'question' | 'note' | 'milestone';
   
   export const NODE_STYLE_COLORS = {
     // ... existing
     milestone: { bg: '#8b5cf6', border: '#7c3aed', text: '#ffffff' },
   };
   ```
2. `features/mindmap/components/ToolbarContent.tsx`:
   ```typescript
   const STYLE_KEYS: NodeStyle[] = ['root', 'default', 'idea', 'task', 'question', 'note', 'milestone'];
   ```
3. `locales/ar/mindmap.json` + `locales/en/mindmap.json`:
   ```json
   "style": {
     "milestone": "محطة"  // AR
     "milestone": "Milestone"  // EN
   }
   ```

Done. ContextMenu, styling, and templates update automatically.

### Add a Template

`features/templates/templates.ts`:

```typescript
{
  id: 'my-template',
  icon: '🎨',
  color: '#ec4899',
  build: () => {
    const nodes = [node('root', T('myTitle'), 0, 0, 'root')];
    const edges = [];
    return { nodes, edges };
  },
}
```

Add translations:
- `locales/{ar,en}/templates.json` → `items.my-template.name`, `items.my-template.description`
- `locales/{ar,en}/templates.json` → `nodes.myTitle`

### Add a Lucide Icon

`features/mindmap/utils/iconLibrary.ts`:

```typescript
import { /* existing */, Gift } from 'lucide-react';

export const LUCIDE_ICONS = {
  /* existing */
  Gift,
};
```

Appears automatically in IconPicker.

### Add an Export Format

1. Create `features/export-import/exporters/myExporter.ts`:
   ```typescript
   import { MindMapNode, MindMapEdge } from '../../mindmap/store/types';
   import { downloadBlob, timestampSuffix } from '../utils';

   export function exportAsMyFormat(nodes: MindMapNode[], edges: MindMapEdge[]) {
     const content = /* generate */;
     const blob = new Blob([content], { type: 'application/octet-stream' });
     downloadBlob(blob, `paperbridge-${timestampSuffix()}.myext`);
   }
   ```
2. `features/export-import/ExportImportMenu.tsx`:
   ```typescript
   import { exportAsMyFormat } from './exporters/myExporter';
   
   <button onClick={() => runExport(() => exportAsMyFormat(nodes, edges))}>
     <File size={16} /> My Format
   </button>
   ```
3. Add translation `exportImport.myformat` in both languages.

### Add a Language

1. **Copy folder:**
   ```bash
   cp -r src/locales/en src/locales/fr
   ```
2. **Translate all 4 files** in `src/locales/fr/`.
3. **`src/locales/index.ts`:**
   ```typescript
   import frCommon from './fr/common.json';
   import frMindmap from './fr/mindmap.json';
   import frEditor from './fr/editor.json';
   import frTemplates from './fr/templates.json';
   
   export const resources = {
     ar: { /* ... */ },
     en: { /* ... */ },
     fr: {
       common: frCommon,
       mindmap: frMindmap,
       editor: frEditor,
       templates: frTemplates,
     },
   };
   
   i18n.use(/* ... */).init({
     supportedLngs: ['ar', 'en', 'fr'],
     // ...
   });
   ```
4. **`src/app/config/appConfig.ts`:**
   ```typescript
   supportedLanguages: ['ar', 'en', 'fr'] as const,
   ```
5. **`src/shared/components/LanguageToggle.tsx`:**
   ```typescript
   const LANGS = ['ar', 'en', 'fr'] as const;
   
   const toggle = () => {
     const current = i18n.resolvedLanguage ?? 'ar';
     const idx = LANGS.indexOf(current as any);
     const next = LANGS[(idx + 1) % LANGS.length];
     i18n.changeLanguage(next);
   };
   ```
6. **For RTL languages (Persian, Urdu):**
   ```typescript
   const RTL_LANGS = ['ar', 'fa', 'ur'];
   document.documentElement.dir = RTL_LANGS.includes(lang) ? 'rtl' : 'ltr';
   ```

### Add a Keyboard Shortcut

`features/mindmap/hooks/useKeyboard.ts`:

```typescript
// Inside handler function

// New: Ctrl+S — Force save
if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 's') {
  e.preventDefault();
  const state = useMindMapStore.getState();
  mindMapRepo.saveCurrent(state.nodes, state.edges);
  return;
}
```

**Rule:** Check `isInput` before handling single-letter keys.

### Add a Theme

1. Create `src/styles/themes/sepia.css`:
   ```css
   [data-theme="sepia"] {
     --bg-app: #f4ecd8;
     --bg-surface: #fef9ee;
     --text-primary: #3d2817;
     /* ... all variables from light.css */
   }
   ```
2. Import in `src/styles/globals.css`:
   ```css
   @import './themes/sepia.css';
   ```
3. `appConfig.ts`:
   ```typescript
   export type ThemeMode = 'light' | 'dark' | 'sepia' | 'system';
   ```
4. `ThemeToggle.tsx`:
   ```typescript
   const modes = [
     { key: 'light', icon: Sun },
     { key: 'dark', icon: Moon },
     { key: 'sepia', icon: Coffee },
     { key: 'system', icon: Monitor },
   ] as const;
   ```

### Add a New Store Action

1. `features/mindmap/store/mindmapStore.ts`:

```typescript
// Add to interface
interface MindMapState {
  // ... existing
  
  duplicateNode: (id: string) => string;
}

// Add implementation
export const useMindMapStore = create<MindMapState>((set, get) => ({
  // ... existing
  
  duplicateNode: (id) => {
    const original = get().nodes.find((n) => n.id === id);
    if (!original) return '';
    
    const newId = genId();
    const copy: MindMapNode = {
      ...original,
      id: newId,
      position: {
        x: original.position.x + 60,
        y: original.position.y + 60,
      },
    };
    
    set((s) => ({
      ...withHistory(s),
      nodes: [...s.nodes, copy],
      selectedNodeId: newId,
    }));
    
    return newId;
  },
}));
```

2. Use in components:

```typescript
const duplicateNode = useMindMapStore((s) => s.duplicateNode);
duplicateNode(nodeId);
```

---

## 10. Gotchas & Pitfalls

### ⚠️ 1. `node_modules` on `/sdcard` FAILS

**Problem:** `/sdcard` = FAT/exFAT → no symlinks → `npm install` fails.

**Solution:** Work in `~/` or `/home/`.

```bash
# ✅ Correct
cd /home/MindFlow && npm install

# ❌ Fails with EACCES
cd /sdcard/Download/MindFlow && npm install
```

### ⚠️ 2. Don't Change DB or localStorage Names

**Even after rename to "PaperBridge":**

- DB name: `mindflow-db`
- localStorage: `mindflow:theme`, `mindflow:lang`

**Why:** Changing orphans existing users' data.

### ⚠️ 3. Dexie Migrations Must Be Additive

**Correct:**
```typescript
this.version(1).stores({
  mindmaps: 'id, updatedAt, title',
  kv: 'key',
});
this.version(2).stores({
  templates: 'id, createdAt',
});
```

**Wrong:**
```typescript
this.version(2).stores({
  mindmaps: 'id',  // ❌ Removed indexes
});
```

**Rule:** Each version block shows **new tables only** (Dexie merges).

### ⚠️ 4. History Must Clear on Map Switch

**Problem:** Switching map, then Ctrl+Z restores wrong map's nodes.

**Solution:**
```typescript
useMindMapStore.setState({
  nodes: map.nodes,
  edges: map.edges,
  selectedNodeId: null,
  past: [],      // ← CRITICAL
  future: [],    // ← CRITICAL
});
```

**Note:** Template apply is different — history preserved.

### ⚠️ 5. `onInit={setFlowInstance}` Type Error

**Problem:** TS complains `ReactFlowInstance<MindMapNode, MindMapEdge>` ≠ `ReactFlowInstance`.

**Solution:**

`features/mindmap/flowInstance.ts`:
```typescript
type FlowInstance = ReactFlowInstance<MindMapNode, MindMapEdge>;
let instance: FlowInstance | null = null;

export const setFlowInstance = (i: FlowInstance) => { instance = i; };
export const getFlowInstance = () => instance;
```

`MindMapCanvas.tsx`:
```typescript
onInit={setFlowInstance as any}
```

### ⚠️ 6. `require()` Doesn't Work in Vite

```typescript
// ❌ Runtime error
const { useMindMapStore } = require('../store/mindmapStore');

// ✅ ESM
import { useMindMapStore } from '../store/mindmapStore';

// ✅ Outside component
const state = useMindMapStore.getState();
state.addNode('root');
```

### ⚠️ 7. CSS `height: 100%` Inside Flexbox

**Problem:** `.mindmap-page { height: 100% }` inside `.app-main { flex: 1 }` → height = 0.

**Solution:** Use `position: absolute; inset: 0`:

```css
.mindmap-page {
  position: absolute;
  inset: 0;
  display: flex;
}
```

**Why:** `height: 100%` needs explicit parent height. Flex children don't have it.

### ⚠️ 8. Image Base64 Bloat

**Problem:** 10 images = 5+ MB in IndexedDB.

**Mitigation:**
- Compress on insert: max 800px wide, JPEG q=0.85 (~150KB each)
- Recommend ≤10 images per map
- No hard limit currently

### ⚠️ 9. `i18n.t()` Outside React Needs Namespace

```typescript
// ❌ Looks in 'common' namespace → undefined
i18n.t('node.newNode');

// ✅ Explicit namespace
i18n.t('mindmap:node.newNode');
```

**Why:** No `useTranslation()` hook to set default namespace.

### ⚠️ 10. TipTap Image Paste/Drop

**Problem:** Browser default paste = broken base64.

**Solution:** Custom `handlePaste` and `handleDrop` in `RichTextEditor`:

```typescript
handlePaste: (_, event) => {
  for (const item of Array.from(event.clipboardData?.items ?? [])) {
    if (item.type.startsWith('image/')) {
      event.preventDefault();
      const file = item.getAsFile();
      if (file) {
        fileToCompressedDataUrl(file).then((dataUrl) => {
          editor.chain().focus().setImage({ src: dataUrl }).run();
        });
      }
      return true;
    }
  }
  return false;
}
```

### ⚠️ 11. React Flow Inside Hidden Container

**Problem:** `<ReactFlow>` uses `ResizeObserver`. Hidden parent = 0×0.

**Our approach:** No hidden rendering. Focus/presentation hide Toolbar but canvas stays sized.

**If adding tabs:** Mount ReactFlow only on active tab, not `display: none`.

### ⚠️ 12. Zustand `useEffect` Dependencies

```typescript
// ❌ Re-renders on any change
useEffect(() => {
  const nodes = useMindMapStore.getState().nodes;
}, [useMindMapStore]);

// ✅ Only re-renders when nodes changes
const nodes = useMindMapStore((s) => s.nodes);
useEffect(() => {
  // use `nodes`
}, [nodes]);
```

### ⚠️ 13. Export PNG Missing Elements

**Problem:** `html-to-image` captures Controls, MiniMap.

**Solution:** Filter in export call:

```typescript
filter: (node) => {
  const c = node.className as string;
  return !c.includes('react-flow__controls')
      && !c.includes('react-flow__minimap')
      && !c.includes('react-flow__attribution')
      && !c.includes('react-flow__panel');
}
```

**Remember:** New overlay UI = add to filter.

### ⚠️ 14. `past` Array Memory

**Max:** 50 entries × large maps = memory use.

**Mitigation:** `MAX_HISTORY = 50`. Oldest dropped.

**If issues:** Consider diffs instead of full snapshots.

### ⚠️ 15. Template i18n Return Type

**Problem:** `i18n.t()` can return `object` type — TS complains.

**Solution:** Force string return:

```typescript
const T = (key: string, opts?: any): string =>
  String(i18n.t(`templates:nodes.${key}`, opts));
```

### ⚠️ 16. `flowInstance.ts` Singleton

**Problem:** `getFlowInstance()` may return `null` before React Flow mounts.

**Guard:**
```typescript
const flow = getFlowInstance();
if (!flow) return;
flow.setCenter(...);
```

### ⚠️ 17. ContextMenu Click-Outside + IconPicker

**Problem:** ContextMenu closes when clicking inside IconPicker (sibling element).

**Solution:** Explicit check in close handler:

```typescript
const close = (e: MouseEvent) => {
  const target = e.target as HTMLElement;
  if (target.closest && target.closest('.icon-picker')) return;
  if (ref.current && !ref.current.contains(target)) onClose();
};
```

### ⚠️ 18. `useAutoSave` First-Render Guard

**Problem:** `useAutoSave` would save initial (empty) state before loading.

**Solution:** `ready` ref:

```typescript
const ready = useRef(false);

useEffect(() => {
  (async () => {
    const saved = await mindMapRepo.loadCurrent();
    if (saved) useMindMapStore.setState({ /* loaded */ });
    ready.current = true;  // ← Only now
  })();
}, []);

useEffect(() => {
  if (!ready.current) return;  // ← Skip first render
  // ... save
}, [nodes, edges]);
```

---

## 11. Testing Checklist

### Manual Testing (Before Each Release)

#### UI & Theme
- [ ] Light theme renders
- [ ] Dark theme renders
- [ ] System theme follows OS
- [ ] Theme persists after reload
- [ ] Language switch works both ways

#### i18n
- [ ] All UI text in Arabic
- [ ] All UI text in English
- [ ] Templates translated in both
- [ ] Language persists after reload
- [ ] RTL direction correct for AR

#### Mind Map Core
- [ ] Tab adds child node
- [ ] Enter adds sibling
- [ ] Delete removes node (not root)
- [ ] Drag moves node
- [ ] Zoom + pan work
- [ ] MiniMap navigation
- [ ] Double-click opens editor

#### Rich Text
- [ ] Bold/Italic/Underline
- [ ] Lists (bullet/numbered)
- [ ] Colors + highlight
- [ ] Links
- [ ] Insert image from file
- [ ] Paste image (Ctrl+V)
- [ ] Save + Cancel buttons
- [ ] Esc cancels edit
- [ ] Ctrl+Enter saves

#### Collapse/Expand
- [ ] Collapse hides children
- [ ] Badge shows child count
- [ ] Expand restores children
- [ ] Undo restores collapse state
- [ ] Grandchildren hidden correctly

#### Maps
- [ ] Create new map
- [ ] Switch maps
- [ ] Rename map
- [ ] Duplicate map
- [ ] Delete map (not last)
- [ ] Data persists
- [ ] History clears on switch

#### Search
- [ ] Ctrl+F opens
- [ ] Matches by label
- [ ] Matches by HTML
- [ ] Enter = next
- [ ] Shift+Enter = prev
- [ ] Esc closes
- [ ] Node centers on match

#### Focus Mode
- [ ] Press F → hides header/toolbar
- [ ] Exit button appears
- [ ] Press F again → restores

#### Presentation
- [ ] BFS order
- [ ] → moves forward
- [ ] ← moves back
- [ ] Counter updates
- [ ] Esc exits

#### Icons
- [ ] Right-click → Icon
- [ ] Lucide tab (90 icons)
- [ ] Emoji tab (140 emojis)
- [ ] Remove icon
- [ ] Persists after reload

#### Auto Layout
- [ ] LR layout
- [ ] TB layout
- [ ] Circular layout
- [ ] Undo works

#### Auto-Save
- [ ] Add node → reload → persists
- [ ] Edit text → reload → persists
- [ ] Change style → reload → persists

#### Export
- [ ] PNG downloads correctly
- [ ] PDF opens in viewer
- [ ] JSON valid
- [ ] Markdown correct structure

#### Import
- [ ] JSON round-trip
- [ ] Markdown → map
- [ ] XMind file → map

#### Templates
- [ ] 11 built-in appear
- [ ] Each builds correctly
- [ ] Save current as template
- [ ] Delete user template

#### Mobile UI (< 768px)
- [ ] FAB appears bottom-center
- [ ] Tap FAB → bottom sheet opens
- [ ] Toolbar buttons work
- [ ] Close X works
- [ ] Tap outside closes

#### Persistence
- [ ] Close tab, reopen → data
- [ ] Different browser → data (IndexedDB shared)
- [ ] Clear storage → data gone

#### APK Build
- [ ] App installs
- [ ] Icon appears
- [ ] Opens offline
- [ ] Features work
- [ ] Data persists
- [ ] Export works

---

## 12. Build & Deploy

### Web (Static)

```bash
npm run build
```

**Output:** `dist/`
- `index.html`
- `assets/index-<hash>.js` (~890KB)
- `assets/index-<hash>.css` (~33KB)
- `favicon.svg`
- `icons/` (7 PNGs)

**`base: './'`** in `vite.config.ts` = relative paths → works anywhere.

### Android APK (WebToApp)

```bash
npm run build
cp -r dist "/sdcard/Download/PaperBridge-dist"
```

**In WebToApp:**
- Mode: `IMPORT_DIST`
- Folder: `/sdcard/Download/PaperBridge-dist`
- App Name: `PaperBridge`
- Package: `com.paperbridge.app`
- Icon: `public/icons/icon-512.png`
- ✅ JS, DOM Storage, Database, File Download
- ❌ Clear cache on exit

### Android APK (Capacitor)

```bash
npm run build
npx cap add android      # first time
npx cap sync android
npx cap open android
```

Then in Android Studio:
- `Build → Build Bundle(s)/APK(s) → Build APK(s)`

### Android APK (Gradle)

```bash
cd android
./gradlew assembleDebug
# Output: android/app/build/outputs/apk/debug/app-debug.apk
```

### Icons

```bash
node scripts/generate-icons.mjs
```

Regenerates from `public/favicon.svg`:
- `icon-192.png`, `icon-512.png` (PWA)
- `maskable-192.png`, `maskable-512.png`
- `apple-touch-icon.png`
- `favicon-32.png`, `favicon-16.png`

---

## 13. Glossary

| Term | Meaning |
|------|---------|
| **Node** | Single box in mind map |
| **Edge** | Line connecting two nodes |
| **Root** | Central node (id: `'root'`, undeletable) |
| **Collapse** | Hide all descendants of a node |
| **BFS** | Breadth-First Search (presentation order) |
| **Dagre** | Layout library (rows/columns) |
| **Namespace (i18n)** | Translation grouping (`common`, `mindmap`, `editor`, `templates`) |
| **Store** | Zustand reactive state container |
| **Selector** | `(s) => s.nodes` — pick part of state |
| **Snapshot** | Copy of state for undo |
| **Repository** | DB operations collection |
| **Debounce** | Delay until N ms after last trigger |
| **RTL** | Right-to-left (Arabic, Hebrew, Persian, Urdu) |
| **LTR** | Left-to-right |
| **Feature-first** | Organizing code by feature, not file type |
| **Alias** | Short import path (`@shared/utils/cn`) |
| **Singleton** | One instance globally (`flowInstance.ts`) |
| **History** | `past[]` + `future[]` arrays for undo/redo |

---

## Project Stats

- **~60 TypeScript files**
- **~12,000 lines of code**
- **~30 CSS files**
- **8 JSON translation files**
- **11 built-in templates**
- **90+ Lucide icons + 140+ emoji**
- **4 export formats, 3 import formats**
- **2 languages, 3 theme modes**
- **0 servers, 0 accounts, 0 tracking**

---

## Key Invariants

1. `mindmapStore` = single source of truth for current map
2. All persistence goes through `mindMapRepo` / `templateRepo`
3. History clears on map switch, NOT on template apply
4. All user-visible text in `locales/`
5. All colors as CSS variables
6. DB name = `mindflow-db` (never change)
7. localStorage = `mindflow:theme`, `mindflow:lang` (never change)
8. `root` node always exists, cannot be deleted
9. Every feature in `features/[name]/` follows `components/`, `hooks/`, `store/`, `utils/` structure
10. i18n.t() outside React needs explicit namespace (`'mindmap:key'`)

---

**Happy hacking!** 🚀

*See [README.md](./README.md) for public-facing docs.*
``
