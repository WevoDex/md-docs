# Secure File Manager UI — Backend Integration Guide

This guide explains how the current UI is structured and exactly where to connect backend APIs. It covers data types, component responsibilities, state and event flow, and recommended API contracts. Use it to replace the existing mock data and in-memory operations with real endpoints.

## 1) Tech Stack and Conventions

- Framework: Next.js (App Router)
- UI: React + Tailwind CSS v4 + shadcn/ui primitives
- Theming: next-themes via ThemeProvider (attribute="class") with CSS variables in app/globals.css
- Notifications: Custom toast system (hooks/use-toast + components/ui/toaster)
- State: Client-side state in app/page.tsx for folder, selection, sorting, dialogs, uploads
- Icons: lucide-react

## 2) High-level Structure

- app/
  - layout.tsx — Global HTML shell, ThemeProvider, Toaster, Analytics
  - page.tsx — Main File Manager page: owns top-level state and passes callbacks to children
  - loading.tsx — Minimal fallback
- components/
  - theme-provider.tsx — Thin wrapper around next-themes ThemeProvider (attribute="class")
  - ui/ — shadcn/ui building blocks (button, input, toast, etc.)
  - file-manager/
    - navbar.tsx — Header with brand and DarkModeToggle
    - sidebar.tsx — Folder tree with expandable nodes
    - toolbar.tsx — Actions (upload, download, copy, move, rename, delete, new folder) + drag-and-drop
    - file-list.tsx — Search, sort, and table rendering for files/folders
    - types.ts — UI-facing node type for the mock filesystem
    - (referenced) context-menu.tsx — Right-click actions
    - (referenced) dialogs.tsx — Create/Rename dialogs
    - (referenced) upload-progress.tsx — Progress UI
    - (referenced) password-prompt.tsx — Lock screen

Note: The referenced files are used by page.tsx; their exact contents may vary but the integration points below remain the same.

## 3) UI Domain Types (current)

From components/file-manager/types.ts:

\`\`\`ts
export type FileNode = {
  id: string
  name: string
  type: "file" | "folder"
  size?: string
  modified?: string
  children?: FileNode[]
}
\`\`\`

The UI presently uses FileNode to represent both folders and files for the mock tree. When integrating a backend, you’ll likely want more structured server types (see Section 7).

## 4) Top-level State and Event Flow (app/page.tsx)

Key state owned by page.tsx:
- unlocked: boolean — Password gate state (PasswordPrompt)
- root: FileNode[] — Root of the in-memory tree (mock data)
- current: FileNode | null — Current folder being viewed
- selection: Set<string> — Selected row IDs
- sortKey: "name" | "size" | "modified" and sortDir: "asc" | "desc"
- search: string — Search query within current folder
- Context menu state: ctxOpen, ctxPos, ctxTargetId
- Dialog state: renameOpen, createOpen, renameInitial
- Upload state: showProgress, uploadProgress

Key functions to replace or connect:
- setSort(key: SortKey)
- onUploadFiles(files: File[]) — currently simulates progress with setInterval
- withToast(action, cb?) — wraps an action and shows a toast
- findById(list, id) — tree helper
- doRename(id, name) — in-memory rename
- doCreateFolder(name) — in-memory create
- handleContextAction(action) — open/rename/copy/move/delete/new-folder dispatch
- Inline deletions/copy/move handlers inside Toolbar onDelete/onCopy/onMove

Rendering:
- <Navbar /> — header with DarkModeToggle
- <Sidebar /> — displays tree and changes current folder
- <Toolbar /> — action buttons, input type="file", and a drag-and-drop target
- <FileList /> — search, sorting, selection, context menu trigger
- <ContextMenu /> — uses onAction to call handlers
- <RenameDialog />, <CreateFolderDialog /> — controlled by state
- <UploadProgress /> — shows progress while uploading

## 5) Backend Integration Strategy

Replace the in-memory logic with fetch calls (or server actions) and drive the UI from server responses.

Recommended approach:
- Read: Fetch current folder contents (files + subfolders) based on current folder id, sort, search, and pagination params.
- Mutations: Create folder, rename, delete, move, upload, and download should call route handlers under app/api/storage/* or your own backend endpoints.
- Use toast notifications (hooks/use-toast) for success/error feedback.

Where to integrate (by function):

1) Listing folder contents
- Current behavior: Derives current files from in-memory tree (current?.children || root).
- Replace with:
  - On load or when current/sort/search change, fetch data:
  \`\`\`ts
  // pseudo
  const res = await fetch(`/api/storage/list?parentId=${currentId ?? ""}&q=${search}&sortBy=${sortKey}&dir=${sortDir}`)
  const data: { files: FileItem[]; folders: FolderItem[]; cursor?: string } = await res.json()
  \`\`\`
  - Transform to FileNode for UI or refactor FileList to accept server shapes.

2) Create folder
- Current: doCreateFolder(name) inserts into root/current.
- Replace with:
  - POST /api/storage/folders { name, parentId }
  - On success, re-fetch list or update state.

3) Rename file/folder
- Current: doRename(id, name).
- Replace with:
  - PATCH /api/storage/files/:id { name } or /folders/:id { name }
  - Update state or re-fetch list.

4) Delete (single or bulk)
- Current: filter from tree.
- Replace with:
  - DELETE /api/storage/files/:id and DELETE /api/storage/folders/:id
  - or POST /api/storage/bulk-delete { fileIds?: string[], folderIds?: string[] }
  - Update state or re-fetch list.

5) Move (drag-and-drop or action)
- Current: toast only.
- Replace with:
  - POST /api/storage/move { fileIds?: string[], folderIds?: string[], destinationId }
  - Update state or re-fetch list.

6) Download
- Current: toast only.
- Replace with:
  - GET /api/storage/files/:id/download (redirect to signed URL or stream)
  - In the client, follow the URL to start download.

7) Upload (with progress)
- Current: onUploadFiles simulates progress.
- Replace with either:
  - Direct-to-storage: POST /api/storage/uploads/sign { files: [{ name, type, size }] }
    - PUT to signed URLs with progress; then POST /api/storage/files/commit with metadata.
  - Or multipart POST to /api/storage/uploads that streams to storage server-side.
- Update progress UI via setUploadProgress.

8) Search & sort
- Current: client-side filtering and sorting for the current folder.
- Replace with server-side search/sort:
  - Query params: q, sortBy, dir, cursor, limit.
  - Return { files, folders, cursor }.

## 6) Component Responsibilities and Integration Points

- Navbar
  - Displays app name and DarkModeToggle.
  - No backend integration needed.

- Sidebar
  - Displays folder tree; expand/collapse stored locally.
  - Integration:
    - Fetch folder-only tree (or lazy-load children when expanding).
    - onSelect(node) should set current folder id and trigger list fetch.

- Toolbar
  - Upload: input[type=file] and drag-and-drop area call onUploadFiles(files).
    - Integrate to signed URL flow or server upload endpoint.
  - Download/Copy/Move/Rename/Delete/New Folder actions:
    - Replace toasts/memory ops with actual API calls, then re-fetch list.

- FileList
  - Search input (query), sorting controls (sortKey/sortDir), checkboxes for selection.
  - Integration:
    - Drive table rows from server response for the current folder.
    - On header click, update sortKey/dir and re-fetch.

- ContextMenu
  - Actions: "open", "rename", "copy", "move", "delete", "new-folder".
  - Integration:
    - Wire to the same handlers used by Toolbar.

- Dialogs
  - RenameDialog, CreateFolderDialog — controlled via props.
  - Integration:
    - Submit handlers call PATCH/POST endpoints and close on success.

- UploadProgress
  - Purely presentational; receives a value prop.
  - Integration:
    - Update during PUT upload or server streaming.

- PasswordPrompt
  - App lock gate; purely UI. Handle auth separately at the API layer.

## 7) Suggested Server Contracts (example)

\`\`\`ts
// Server-side (suggested)
export type FileId = string
export type FolderId = string

export type FileItem = {
  id: FileId
  name: string
  mimeType: string
  size: number       // bytes
  createdAt: string  // ISO
  updatedAt: string  // ISO
  parentId: FolderId | null
  ownerId?: string
  shared?: boolean
}

export type FolderItem = {
  id: FolderId
  name: string
  createdAt: string  // ISO
  updatedAt: string  // ISO
  parentId: FolderId | null
}

export type SortState = {
  by: "name" | "size" | "updatedAt" | "createdAt" | "type"
  dir: "asc" | "desc"
}

export type ListResponse = {
  files: FileItem[]
  folders: FolderItem[]
  cursor?: string
}

export type ActionResult<T = unknown> = {
  ok: boolean
  data?: T
  error?: string
}
\`\`\`

Transformers:
- If you keep FileList expecting FileNode, map FileItem/FolderItem to FileNode:
  \`\`\`ts
  function toNode(x: FileItem | FolderItem): FileNode {
    const isFolder = (x as any).mimeType === undefined
    return {
      id: x.id,
      name: x.name,
      type: isFolder ? "folder" : "file",
      size: isFolder ? undefined : formatBytes((x as FileItem).size),
      modified: x.updatedAt,
      // children are not returned from the list API except for tree endpoints
    }
  }
  \`\`\`

## 8) Recommended API Routes (Next.js Route Handlers)

- app/api/storage/list/route.ts — GET (list folder contents with q, sortBy, dir, cursor, limit)
- app/api/storage/folders/route.ts — POST (create folder)
- app/api/storage/folders/[id]/route.ts — PATCH (rename), DELETE
- app/api/storage/files/[id]/route.ts — PATCH (rename), DELETE
- app/api/storage/bulk-delete/route.ts — POST (bulk delete)
- app/api/storage/move/route.ts — POST (move files/folders)
- app/api/storage/files/[id]/download/route.ts — GET (signed URL or stream)
- app/api/storage/uploads/sign/route.ts — POST (sign direct uploads)
- app/api/storage/files/commit/route.ts — POST (commit uploaded metadata)

## 9) Authentication, Authorization, and Security

- Authenticate all API routes (cookies/JWT/session).
- Enforce ownership and sharing/permissions on every request.
- For storage:
  - Prefer short-lived signed URLs for upload/download.
  - Validate file type/size server-side.
- Consider soft-deletes and audit logs if compliance matters.
- Validate folder graph operations (no cycles, existing parentId).

## 10) Error Handling and Toasts

- The UI uses toast({ title, description }) for UX feedback.
- Standardize API responses to ActionResult with meaningful error strings.
- Non-2xx should still return JSON: { ok: false, error: "…" } to simplify client code.
- The UI closes dialogs only on success.

## 11) Sorting, Search, and Pagination

- Accept query params: q, sortBy, dir, cursor, limit.
- Index common fields (name, updatedAt).
- Return cursor tokens to support infinite scroll or paging.
- Consider case-insensitive, numeric-aware sort (UI uses Intl.Collator).

## 12) Upload Flow (Direct-to-storage recommended)

1) Client requests signed URLs:
   - POST /api/storage/uploads/sign
   - body: { files: [{ name, type, size, parentId }] }
   - returns: [{ name, type, size, uploadUrl, storageKey, checksum? }]

2) Client uploads with PUT to uploadUrl, reporting progress (update UploadProgress).

3) Client commits:
   - POST /api/storage/files/commit
   - body: { uploads: [{ name, type, size, storageKey, parentId, checksum? }] }
   - returns: ActionResult<FileItem[]>

4) Client re-fetches folder list.

## 13) Theming and Accessibility (already wired)

- ThemeProvider attribute="class" sets .dark on html; globals.css controls variables for both modes.
- Avoid hard-coded colors in new components; use semantic tokens or Tailwind dark: utilities.
- Maintain keyboard navigation and aria-* attributes in dialogs/menus.

## 14) Implementation Checklist

- [ ] Replace mock listing with GET /api/storage/list (drive FileList from server data)
- [ ] Implement POST /api/storage/folders and wire CreateFolderDialog
- [ ] Implement PATCH rename for files/folders and wire RenameDialog
- [ ] Implement DELETE and bulk delete; reflect in UI
- [ ] Implement POST /api/storage/move; wire drag-and-drop or action
- [ ] Implement upload signing + PUT + commit + progress
- [ ] Implement download redirect/stream
- [ ] Add auth guards and RBAC/ownership checks
- [ ] Return ActionResult consistently; surface errors with toasts
- [ ] Add pagination (cursor) and server-side search/sort

## 15) Quick Reference: Functions to Replace in app/page.tsx

- onUploadFiles(files) — integrate signed upload -> PUT -> commit -> refresh
- doCreateFolder(name) — POST folders
- doRename(id, name) — PATCH file/folder
- onDelete (in Toolbar) — DELETE single/bulk
- handleContextAction(action) — route to open/rename/copy/move/delete/new-folder:
  - open: set current folder and re-fetch list
  - rename: open RenameDialog then PATCH
  - copy/move: POST to move/copy endpoints
  - delete: DELETE
  - new-folder: open CreateFolderDialog then POST
- setSort(key) + search: trigger re-fetch with query params

With these integration points and contracts, you can connect any storage/database backend while preserving the current UX.
