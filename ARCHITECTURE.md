# Lexia � Technical Architecture

## 0. Build Tiers (read first)
- **Tier 1 (MVP)**: �1.1-1.3, �2.1-2.4, �3, �4.1, �5.1-5.2, �6.1-6.3, �7.1, �7.3, �11.1-11.3, autosave, .docx/.pdf I/O, AI rewrite/summarize/continue, spell+grammar
- **Tier 2**: �1.4 nav/TOC, �2.2-2.3 advanced type, �4.2-4.3 styles, �5.3-5.5 advanced tables, �7.2 smart chips, �8.2-8.4 comments/versions, �9.1 full AI, �11.4-11.6 forms/watermarks
- **Tier 3**: �8.1 realtime CRDT, �9.2 voice, �9.3 macros/mail-merge, �9.4 OCR, �11.7-11.8 PDF/A, portfolios, redaction

## 1. Stack
- Vite 5 + React 18 + TypeScript 5 + Tailwind v4
- **Editor**: Tiptap 2 / ProseMirror � only mature OSS editor with plugin depth for this scope
- **State**: Zustand + Immer; Yjs reserved for Tier 3 realtime
- **Persistence**: IndexedDB via Dexie; OPFS for large assets
- **PDF render**: pdfjs-dist 4
- **PDF generate**: pdf-lib (programmatic) + @react-pdf/renderer (layout export)
- **DOCX I/O**: docx (write) + mammoth (read) + custom Tiptap converter
- **Spell**: nspell + Hunspell en-US dict, Web Worker
- **Grammar**: harper-wasm, Web Worker
- **OCR**: tesseract.js, Web Worker
- **Diagrams**: mermaid; **Charts**: recharts
- **Voice**: Web Speech API
- **Signatures**: signature_pad
- **Forms**: pdf-lib AcroForm API
- **AI proxy**: Vercel Edge Function ? Anthropic Claude API (streaming SSE)
- **UI primitives**: Radix UI; **Icons**: lucide-react
- **Tests**: Vitest + Playwright

## 2. Folder Structure
src/
  app/              # shell, routes, providers
  editor/
    core/           # Tiptap setup, schema, commands
    extensions/     # custom ProseMirror plugins (one folder per feature)
      pagination/
      sections/
      headers-footers/
      footnotes/
      toc/
      comments/
      track-changes/
      smart-chips/
      tables-advanced/
      fields/
      styles/
    pagination/     # measurement + reflow engine
    toolbar/        # menus, ribbons, inspectors
    panels/         # outline, nav, comments, versions
  pdf/
    import/         # pdfjs ? Tiptap doc
    export/         # Tiptap doc ? pdf-lib
    annotate/       # highlight, notes, shapes, stamps
    forms/          # AcroForm create/fill/sign
    security/       # redact, encrypt, metadata
    optimize/       # compress, PDF/A preflight
  docx/             # import + export + style mapping
  ai/
    client/         # hooks, command palette, diff preview
    proxy-contract/ # shared types with /api/ai
  lang/             # spell, grammar, dictionary, translate
  collab/           # Yjs provider (Tier 3)
  automation/       # mail-merge, macros, quick-parts, fields
  accessibility/    # tagging, validation, a11y tree
  store/            # Zustand slices
  db/               # Dexie schemas, migrations
  workers/          # spell, grammar, ocr, pagination-measure
  ui/               # Radix-based components
/api/ai.ts          # Vercel Edge Function

## 3. Data Model (abridged)
Document { id, title, sections: Section[], styles: StyleSet, theme, metadata, versions: Version[] }
Section { id, pageSetup, headers, footers, columns, content: Node[] }
Node = ParagraphNode | HeadingNode | TableNode | ImageNode | FootnoteRef | FieldNode | SmartChip | ListNode | ...
StyleSet { paragraphStyles, characterStyles, tableStyles, listStyles, basedOn }
Comment { id, anchor, thread: Message[], resolved }
Change { id, type: 'insert'|'delete'|'format', author, timestamp, accepted }
Annotation { id, pageId, kind: 'highlight'|'note'|'shape'|'stamp'|'draw'|'measure', geometry, color, author }
FormField { id, kind, rect, value, required }
Version { id, timestamp, label, snapshot }

## 4. State: Zustand slices � documentSlice, selectionSlice, uiSlice, commentsSlice, changesSlice, annotationsSlice, versionsSlice, aiSlice, collabSlice. Undo via Tiptap history + snapshot stream persisted to Dexie.

## 5. Pagination Algorithm
1. Maintain a hidden measurement iframe with identical styles
2. On doc change (debounced 150ms), walk block nodes, accumulate height via getBoundingClientRect
3. When cumulative > contentAreaHeight, insert PageBreak decoration before overflow node
4. Respect: keep-with-next, keep-lines-together, page-break-before, widow/orphan (min 2 lines)
5. Tables: split at row boundaries unless noSplit; repeat header rows via decoration
6. Preserve cursor: map ProseMirror position through reflow using stable node IDs
7. Section breaks force new page when type = nextPage/odd/even

## 6. AI Proxy Contract
POST /api/ai  { command, selection, context, params } ? SSE stream of { delta } then { done, usage }
Commands: rewrite, summarize, expand, shorten, tone, translate, explain, continue, generate, proofread, insights
Key in env only; per-IP rate limit via Upstash; never log selection content.

## 7. Dependency Graph
foundation ? editor-core ? pagination ? sections/headers ? styles ? tables ? lists ? toolbar ? spell/grammar ? comments ? track-changes ? versions ? PDF-import ? PDF-export ? PDF-annotate ? forms ? AI ? accessibility ? TOC/nav ? automation ? security ? optimize ? realtime

## 8. Acceptance per stage: see Prompts 1�10 below.

## 9. Risks
- Pagination � track-changes interaction: mitigate with change decorations that don't affect layout
- DOCX fidelity: accept 90% round-trip, document lossy features
- Realtime + pagination: Yjs awareness only; reflow runs per-client
- Bundle size: lazy-load pdf/ocr/voice/macros via dynamic import