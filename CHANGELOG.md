# Changelog

All notable changes to **RackArchitect MCP (`@rack-mcp/*`)** are documented in this file (**English first, followed by the German summary / Deutsche Zusammenfassung**).

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.4] - 2026-12-28

### Security & Dependencies
- **Transitive `hono` CVE Remediation (`CVE-2026-154431` / `GHSA-fchq-xxfc-3c5m`):** Pinned `hono: "^4.13.26"` in `pnpm-workspace.yaml` and updated `pnpm-lock.yaml`, resolving Dependabot Alert `#23` under `@modelcontextprotocol/sdk`.
- **Dependency Maintenance:** Merged Dependabot production updates (`@modelcontextprotocol/sdk` `1.32.3`, `three` `0.188.0`, `ws`) and folded in dev-dependency updates (`vite` `^8.4.6`, `@vitejs/plugin-react` `^6.4.0`, `jsdom` `^31.3.0`, `@types/react` `^19.3.4`, superseding PR `#26`).

### 🇩🇪 Zusammenfassung (Deutsch)
- **Behebung der `hono`-CVE (`CVE-2026-154431`):** Transitive Absicherung auf `hono ^4.13.26` über `pnpm-workspace.yaml` & `pnpm-lock.yaml` (schließt Dependabot Alert `#23`).
- **Dependency-Updates:** Merge der Produktions-Updates aus PR `#27` (`@modelcontextprotocol/sdk 1.32.3`, `three 0.188.0`, `ws`) sowie Übernahme der Dev-Updates aus PR `#26` (`vite ^8.4.6`, `@vitejs/plugin-react ^6.4.0`, `jsdom ^31.3.0`, `@types/react ^19.3.4`).

## [1.0.3] - 2026-12-14

### Security, Dependencies & Test Reliability
- **Transitive `cross-spawn` CVE Remediation (`CVE-2026-137197` / `CVE-2026-137198`):** Added `cross-spawn: ">=7.1.2"` override in `pnpm-workspace.yaml` and updated `pnpm-lock.yaml`, resolving both High-severity Dependabot advisories (`GHSA-w3gc-668g-rf8f` & `GHSA-m6qr-m48x-3xhh`) under `@modelcontextprotocol/sdk` and `@react-three/drei`.
- **Dependency Maintenance:** Updated `ws` (`^8.23.1`), `vite` (`^8.4.1`), `@vitejs/plugin-react` (`^6.3.1`), `vitest` (`^5.1.2`), `@types/node` (`^26.6.11`), `@types/react` (`^19.3.3`), and `webmcp-types` (`^0.2.1`), superseding Dependabot PRs `#20`, `#21`, and `#22`.
- **Calendar-Independent Telemetry Test (`packages/mcp-server/test/telemetry-tracker.test.ts`):** Replaced the hardcoded October 2026 timestamp (`Date.UTC(2026, 9, 29, 12, 0, 0)`) with a dynamic UTC-noon anchor based on the current date so checkpoint reload tests never prune fixtures after 30 days.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Behebung der `cross-spawn`-CVEs (`CVE-2026-137197` & `CVE-2026-137198`):** Transitive Absicherung auf `cross-spawn >= 7.1.2` über `pnpm-workspace.yaml` & `pnpm-lock.yaml` (schließt beide High-Severity-Dependabot-Alerts `#21` und `#22`).
- **Dependency-Updates:** Aktualisierung von `ws` (`8.23.1`), `vite` (`8.4.1`), `@vitejs/plugin-react` (`6.3.1`), `vitest` (`5.1.2`), `@types/node` (`26.6.11`), `@types/react` (`19.3.3`) und `webmcp-types` (`0.2.1`) aus den Dependabot-PRs `#20`–`#22`.
- **Zeitunabhängiger Telemetrie-Test (`telemetry-tracker.test.ts`):** Fix eines fest einprogrammierten Oktober-Datums, das nach 30 Tagen alle CI-Läufe der Dependabot-PRs fehlschlagen ließ.

## [1.0.2] - 2026-11-24

### Performance Optimizations (`@rack-mcp/web-viewer`)
- **GPU Memory Leak Fix & Lighter 3D Cable Geometry (`CableTube3D.tsx` & `RackSceneCanvas.tsx`):** Added `useEffect` `BufferGeometry.dispose()` cleanup for both `CableTube3D` and `ExternalBuildingDrops3D` `TubeGeometry` instances (eliminating WebGL memory leaks during `Explode Z` dragging) and tightened tube segments from `96–192 × 12` to `48–96 × 8` (~50% lower vertex allocation).
- **On-Demand 3D Rendering & HiDPI `dpr` Cap (`RackSceneCanvas.tsx` & `StlPreview3D.tsx`):** Enabled `frameloop="demand"` with explicit `invalidate()` on camera preset/geometry updates and `dpr={[1, 2]}`, dropping idle GPU usage from continuous 60–120 FPS to ~0%.
- **Lazy Tab-Scoped Derived Exports (`useRackState.ts` & `AppDashboard.tsx`):** Replaced eager synchronous recalculation of all 5 SVG/BOM/Label exports on every 3D mutation with lazy `useMemo` computation scoped to the active workspace tab (with on-demand elevation SVG generation for the 16:9 Share Card button).
- **Route/Drawer Code-Splitting & Vite Chunking (`AppDashboard.tsx` & `vite.config.ts`):** Lazy-loaded `BomAndExportsView`, `SvgPanZoomViewer`, and `CatalogBuilderDrawer` via `React.lazy` + `Suspense` and split `vendor-catalog` and `vendor-exporters` chunks, shrinking the initial app entry chunk (`index-*.js`) from `922 KB` (`227 KB` gzip) to `156 KB` (`38 KB` gzip).

### 🇩🇪 Zusammenfassung (Deutsch)
- **WebGL-Memory-Leak-Fix & leichtere 3D-Kabel (`CableTube3D.tsx`, `RackSceneCanvas.tsx`):** Automatisches `tubeGeo.dispose()` beim `Explode Z`-Slider & Unmount sowie ~50 % weniger Vertices pro 3D-Kabel (`48–96 × 8`).
- **On-Demand-3D-Rendering (`frameloop="demand"`, `dpr={[1, 2]}`):** Reduziert die Leerlauf-GPU-Last im 3D-Viewer und STL-Preview von dauerhaften 60–120 FPS auf nahezu `0 %`.
- **Lazy Exporte & Code-Splitting (`useRackState.ts`, `AppDashboard.tsx`, `vite.config.ts`):** 2D-SVGs, BOM und Etiketten werden nur noch im aktiven Tab berechnet; `BomAndExportsView`, `SvgPanZoomViewer` und `CatalogBuilderDrawer` laden per `React.lazy`, wodurch der Haupt-Chunk (`index-*.js`) von `922 KB` auf `156 KB` (`38 KB` gzip) schrumpft.

## [1.0.1] - 2026-11-24

### Security Fix
- **CodeQL Backslash & HTML Entity Escaping (`packages/cli/src/index.ts`):** Updated `escapeMarkdownCell` in the CI validation summary generator to escape backslashes (`\\` -> `\\\\`), ampersands (`&` -> `&amp;`), and quotes (`"` -> `&quot;`, `'` -> `&#39;`) prior to Markdown table pipes and angle brackets, resolving CodeQL High Alert `#9` (`js/incomplete-sanitization`).

### 🇩🇪 Zusammenfassung (Deutsch)
- **CodeQL Alert #9 Fix (`packages/cli/src/index.ts`):** Erweiterung von `escapeMarkdownCell` im CLI-CI-Report auf vollständiges Escaping von Backslashes (`\\` -> `\\\\`), `&`, `"` und `'` vor Tabellen-Pipes und spitzen Klammern (schließt CodeQL High Alert `#9`, `js/incomplete-sanitization`).

## [1.0.0] - 2026-11-24

### Added & Improved (Deterministic Optimizer, Printable Build Book, 101 Blueprints, Print-Bed Overlay & CI/Schema Suite)
- **Deterministic Rack Auto-Optimizer (`@rack-mcp/core-domain`, `@rack-mcp/mcp-server`, `@rack-mcp/web-viewer`):** Added `optimizeRackLayout()` (`packages/core-domain/src/optimization/rack-optimizer.ts`) and canonical 13th MCP tool `optimize_rack` (plus WebSocket command, W3C WebMCP registration, and 1-click **`Optimize`** `btn-optimize-rack` toolbar button) to optimize top-level rackmount U positions and rear PDU placement—eliminating collisions, lowering Center of Gravity (`CoG < 0.50`), preserving mid-height cable portals, and shortening 3D cable runs with optional `pin_instance_ids` locking.
- **Printable A4/Letter Build Book HTML/PDF (`@rack-mcp/exporters`, `@rack-mcp/mcp-server`, `@rack-mcp/web-viewer`):** Added deterministic `generateBuildBookHtml()` (`packages/exporters/src/build-book-exporter.ts`), `GET /api/export/build-book.html` (CSP-clean, zero external assets), `'build-book-html'` telemetry tracking, and the **`Build Book (PDF / Print)`** (`export-build-book-pdf`) button in `BomAndExportsView` combining title block, 2D elevation, 2-section wiring schematic, hardware/cable BOM, energy & validation reports, and 3D-print queue.
- **Interactive 3D Print-Bed Overlay & Bed-Fit Badge (`StlPreview3D.tsx`):** Added `STL_PRINT_BED_PRESETS` (`bambu-256` 256×256 mm, `prusa-mk4` 250×210 mm, `ender3` 220×220 mm, `a1-mini` 180×180 mm) and live **`stl-bed-fit-badge`** checking STL print-bed fit directly inside the 3D bracket/carrier preview.
- **101 Validated Hardware Blueprints (`@rack-mcp/hardware-catalog`):** Expanded catalog from `73` to **`101`** blueprints (`32` 10-inch, `29` 19-inch, `8` 6-inch, `14` 3D-printed carriers, `18` sub-modules), adding Netgate 4200, Synology DS923+, QNAP TS-464, ASUSTOR Lockerstor 4 Gen2, UGREEN NASync DXP4800 Plus, MikroTik CRS305/RB5009UG/L009/hEX S 2025, UniFi Enterprise 8 PoE / Pro Max 48 PoE / PDU Pro 2U / Flex Mini 2.5G / UCG-Ultra / UCK-G2-Plus, APC/Eaton/CyberPower 1U UPS, Protectli FW4B, TP-Link Omada ER605 v2, HP ProDesk 400 G6 Mini, and 4 new 3D-printed carriers.
- **JSON Schema, CI Mode & GitHub Action (`@rack-mcp/cli`, `schemas/`, `.github/actions/validate-rack`):** Added `rack-mcp schema` generating Draft 2020-12 [`schemas/rack.schema.json`](./schemas/rack.schema.json), `rack-mcp validate <file> --ci` emitting GitHub Actions annotations & JSON diagnostics, reusable composite action [`.github/actions/validate-rack/action.yml`](./.github/actions/validate-rack/action.yml), and [`docs/CI_INTEGRATION.md`](./docs/CI_INTEGRATION.md).

### 🇩🇪 Zusammenfassung (Deutsch)
- **Deterministischer Rack-Auto-Optimizer (`optimizeRackLayout` & `optimize_rack`):** Neues 13. MCP-Tool `optimize_rack` (inkl. WebMCP, WebSocket-Befehl und **`Optimize`**-Button in `TopNavBar`) optimiert HE-Positionen und Rear-PDUs voll deterministisch gegen 3D-Kollisionen, `CoG < 0.50`, Kabelportale und Kabellängen (inkl. `pin_instance_ids`).
- **Druckfertiges A4/Letter Build Book (`generateBuildBookHtml` & `GET /api/export/build-book.html`):** Neuer CSP-sauberer HTML/PDF-Report (**`Build Book (PDF / Print)`** in der BOM-Ansicht) mit Titelblock, 2D-Elevation, Schaltplan, Stückliste, Strom-/PoE-/USV-Diagnose und 3D-Druck-Liste.
- **Interaktives 3D-Druckbett-Overlay (`StlPreview3D.tsx`):** Presets für Bambu A1/P1S/X1C (`256×256`), Prusa MK4 (`250×210`), Ender 3 (`220×220`) und A1 mini (`180×180`) inkl. Live-`stl-bed-fit-badge`.
- **101 validierte Hardware-Blueprints (+28 neue Geräte & Carrier):** Ausbau auf `32×` 10", `29×` 19", `8×` 6", `14×` 3D-Druck-Carrier und `18×` Sub-Module sowie vollständige Doku-/Skill-Synchronisation.
- **JSON Schema (`rack-mcp schema`), CI-Flag (`validate --ci`) & GitHub Action:** Offizielles Draft-2020-12-Schema `schemas/rack.schema.json`, CI-Annotationen und GitHub-Workflow-Doku (`docs/CI_INTEGRATION.md`).

## [0.10.0] - 2026-11-24

### Added & Improved (Short Share Links, Client URL Compression & Compact Session Tokens)
- **Short Server-Side Share Links (`/?s=<8-char-id>` & `/s/:id`):** Added zero-PII content-addressed `RackShareStore` (`packages/mcp-server/src/remote/rack-share-store.ts`, SHA-256 deduplication, 5,000-entry LRU cache, 90-day TTL, 128 KB payload limit, atomic disk checkpointing alongside telemetry) plus `POST /api/share` (per-IP rate limit `30/min`, strict `Origin` check), `GET /api/share/:id`, and `GET /s/:id` (`302` redirect to `/?s=<id>`) in `@rack-mcp/mcp-server`, turning multi-thousand-char share URLs into ~40-char links on `https://mcp.rackarchitect.dev/`.
- **Compressed `#rack=v2.` Hash Fallback (`packages/web-viewer/src/state/rack-url-codec.ts` & `useRackState.ts`):** Added native `CompressionStream('deflate-raw')` / `DecompressionStream('deflate-raw')` URL hash encoding (`#rack=v2.<base64url>` with 256 KB decompression size cap and automatic `#rack=v1.` backwards compatibility), cutting static GitHub Pages / offline share links by ~75–85%.
- **Compact 22-Char Live Session `viewerToken` (`packages/mcp-server/src/remote/remote-session-registry.ts`):** Switched `deriveViewerToken` from 32 hex chars to 22 URL-safe Base64URL chars (~132 bits HMAC-SHA256 entropy), making `live_viewer_url` links shorter across all MCP clients.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Kurze Server-Share-Links (`/?s=<8-Zeichen-ID>` & `/s/:id`):** Neuer Zero-PII-Speicher `RackShareStore` (SHA-256-Deduplizierung, 5.000-Einträge-LRU, 90 Tage TTL, 128-KB-Limit) sowie `POST /api/share`, `GET /api/share/:id` und `GET /s/:id` in `@rack-mcp/mcp-server` — verwandelt lange JSON-Links auf `https://mcp.rackarchitect.dev/` automatisch in kompakte ~40-Zeichen-URLs.
- **Komprimierter `#rack=v2.`-Client-Fallback (`CompressionStream('deflate-raw')`):** Auf GitHub Pages / ohne Server komprimiert der `Share`-Button Rack-Projekte im Browser um ~75–85 % (inkl. 256-KB-Entpackungslimit und voller Abwärtskompatibilität zu `#rack=v1.`).
- **Kompaktere Live-Session-Tokens (`viewerToken`):** HMAC-SHA256-`viewerToken` für `live_viewer_url` von 32 Hex-Zeichen auf 22 URL-sichere Base64URL-Zeichen (ca. 132 Bit Entropie) verkürzt.

## [0.9.1] - 2026-11-24

### Security Fix
- **CodeQL Hostname Boundary Remediation (`packages/web-viewer/src/state/ui-telemetry.ts`):** Replaced `hostname.endsWith('github.io')` with exact domain boundary verification (`normalizedHost === 'github.io' || normalizedHost.endsWith('.github.io')`), resolving CodeQL High Alert `#8` (`js/incomplete-url-substring-sanitization`).

### 🇩🇪 Zusammenfassung (Deutsch)
- **CodeQL Alert #8 Fix (`packages/web-viewer/src/state/ui-telemetry.ts`):** Ersetzung von `hostname.endsWith('github.io')` durch eine exakte Domain-Grenzwertprüfung (`normalizedHost === 'github.io' || normalizedHost.endsWith('.github.io')`, behebt CodeQL High Alert `#8`, `js/incomplete-url-substring-sanitization`).

## [0.9.0] - 2026-11-24

### Added & Improved (Growth, 19-Inch 2-Part STL Splitting, Share Card & Deep-Links)
- **2-Part 19-Inch Print-Bed Bracket Splitting (`@rack-mcp/exporters` & `@rack-mcp/web-viewer`):** Added `split_half: 'full' | 'left' | 'right'` support to `CustomBracketOptions`, `generateCustomBracketOpenScad`, `generateCustomBracketStl`, and `renderCustomBracketPreviewSvg`, splitting `482.6 mm` 19-inch custom device brackets cleanly into `241.3 mm` (`<= 245 mm` Bambu/Prusa print-bed width) left/right halves with integrated rear **M3 bolt joiner lugs** and strict 2-manifold `.STL` geometry, plus interactive split controls and `Left Half .STL` / `Right Half .STL` download buttons in `BomAndExportsView`.
- **16:9 Carbon/Zinc Rack Share Card PNG/SVG (`packages/web-viewer/src/state/share-card-renderer.ts`):** Added deterministic `renderRackShareCardSvg` and `exportRackShareCardPng` (`1200×675` card embedding 2D elevation, power/PoE/thermal/acoustic/BOM KPIs, top mounted stack, and `mcp.rackarchitect.dev` branding), accessible from `TopNavBar` (`Card`) and `BomAndExportsView` (`Export Share Card (PNG)`).
- **URL Deep-Linking & GitHub Catalog Submission:** Extended `useRackState` with `?preset=<id>` + `?tab=3d|elevation|wiring|bom` startup deep-linking (without overriding requested presets by sidecar defaults) and `#custom-bracket` auto-scroll in `BomAndExportsView`, plus a 1-click pre-filled **Submit to GitHub Catalog** button in `CatalogBuilderDrawer`.
- **Privacy-First Zero-PII UI Event Telemetry (`@rack-mcp/mcp-server` & `@rack-mcp/web-viewer`):** Added same-origin `POST /api/ui-event`, `recordUiEvent(...)`, disk persistence, and `rack_mcp_ui_events_total{event="..."}` Prometheus metrics (`stl_download`, `bracket_stl_download`, `labels_download`, `file_import`, `share_card_export`, `custom_blueprint_register`), strictly guarded by origin checks and `512`-byte body limits.
- **GitHub Discoverability & Community Launch Kit (`docs/LAUNCH_KIT.md`):** Configured repository homepage URL (`https://mcp.rackarchitect.dev/`), added 20 curated GitHub repository topics, and authored copy-paste launch templates for `r/minilab`, `r/homelab`, Printables/MakerWorld, `Show HN`, and `awesome-mcp-servers`.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Zweiteilige 19-Zoll-Druckbett-Teilung (`<= 245 mm`) mit M3-Verbinder (`@rack-mcp/exporters` & `@rack-mcp/web-viewer`):** Breite `482,6 mm`-19-Zoll-Brackets lassen sich über `split_half: 'left' | 'right'` exakt mittig in zwei `241,3 mm`-Hälften inkl. hinterem **M3-Schraubverbinder-Block** und wasserdichter 2-Manifold-`.STL`-Geometrie für Standard-3D-Drucker (Bambu/Prusa) teilen — direkt wählbar inkl. `Left Half .STL` / `Right Half .STL`-Buttons in der BOM-Ansicht.
- **16:9-Share-Card-Exporter (PNG/SVG), Deep-Links & GitHub-Katalog-Einreichung:** Neuer `1200×675`-Rack-Steckbrief-Export (`renderRackShareCardSvg` / `exportRackShareCardPng`) in `TopNavBar` und BOM-Ansicht, direkte URL-Parameter `?preset=...&tab=...#custom-bracket` sowie Ein-Klick-Button **GitHub Catalog** im Custom-Blueprint-Wizard.
- **Datenschutzfreundliche UI-Event-Telemetrie & Launch-Kit:** Anonymer Same-Origin-Endpunkt `POST /api/ui-event` (Origin-Check + `512`-Byte-Limit) mit Prometheus-Zähler `rack_mcp_ui_events_total`, 20 optimierten GitHub-Topics, Repository-Homepage und fertigem Community-Launch-Kit in `docs/LAUNCH_KIT.md`.

## [0.8.1] - 2026-11-23

### Security & CI Fixes
- **CodeQL Polynomial ReDoS Remediation (`packages/exporters/src/importers.ts`):** Replaced `.replace(/^-+|-+$/g, '')` in `toSlugToken` with an $O(n)$ character scan loop, resolving CodeQL High Alert `#7` (`js/polynomial-redos`).
- **GitHub Pages Build Order Fix (`.github/workflows/pages.yml`):** Added `pnpm --filter @rack-mcp/exporters build` prior to building `@rack-mcp/web-viewer` so standalone Pages builds resolve `@rack-mcp/exporters` declarations cleanly.

### 🇩🇪 Zusammenfassung (Deutsch)
- **CodeQL ReDoS-Fix (`packages/exporters/src/importers.ts`) & GitHub-Pages-Buildfix (`.github/workflows/pages.yml`):** Lineare Schleife statt `^-+|-+$`-Regex in `toSlugToken` (behebt CodeQL High Alert `#7`) sowie expliziter Build von `@rack-mcp/exporters` vor `@rack-mcp/web-viewer` im Pages-Deployment.

## [0.8.0] - 2026-11-23

### Added & Improved (A1–A3 & B4–B8 Product, Security & UX Release)
- **Unified Web-Viewer Exporter Engine (`A1`):** Consolidated all client-side 2D Elevation/Wiring SVG, Markdown BOM, OpenSCAD, and ASCII STL generators in `@rack-mcp/web-viewer` directly onto `@rack-mcp/exporters` via `deserializeRackScene()`, removing ~3,700 lines of duplicated code.
- **Automated Security & 7-Day Base Image Refresh (`A2`):** Enabled GitHub Dependabot automated security updates and configured Hetzner's `/usr/local/sbin/update-rack-architect-mcp.sh` auto-updater for weekly `--pull --no-cache` Alpine base image rebuilds with Trivy gate enforcement.
- **Full Drag-and-Drop `rack.yaml` / JSON / Infrastructure Import (`A3` & `B7`):**
  - Added `@rack-mcp/exporters/src/importers.ts` (`detectExternalImportFormat`, `importExternalInventory`) supporting NetBox DCIM, Ubiquiti UniFi Network API, and Proxmox VE (`/nodes`) exports alongside native `rack.yaml` and `rack.json`.
  - Added `rack-mcp import <file> --format netbox|unifi|proxmox --out <rack.yaml>` CLI command and full-window browser drag-and-drop (`AppDashboard`) + file picker (`TopNavBar`) with toast feedback.
- **Parametric Custom Device Bracket Generator & 3D `.STL` Preview (`B4`):**
  - Added `CustomBracket*` APIs (`validateCustomBracketOptions`, `generateCustomBracketOpenScad`, `generateCustomBracketStl`, `renderCustomBracketPreviewSvg`) in `@rack-mcp/exporters` producing 1U–3U 2-manifold watertight 3D-printable cradles for any custom box width/height/depth + optional keystones & engraved label.
  - Added `<StlPreview3D />` (`parseAsciiStlToBufferGeometry` + interactive Three.js OrbitControls preview) and interactive `2D CAD` / `3D STL` toggles in `BomAndExportsView`.
- **Cable & Port Wrap-Around Label Exporter (`B5`):**
  - Added `labels-exporter.ts` (`extractCableLabelEntries`, `generateCableLabelsCsv` with spreadsheet formula-injection neutralization, and `generateCableLabelsSvg` for `12 mm`, `18 mm`, and `24 mm` Brother P-Touch / DYMO / Niimbot tapes).
  - Exposed `'labels-csv'` and `'labels-svg'` across `MCP_TOOL_DEFINITIONS` (`export_deliverables`), remote `/api/export/labels.*` HTTP routes, CLI `export`, and `BomAndExportsView`.
- **UPS Autonomy Runtime, Energy Cost (€/kWh) & Budget Telemetry (`B6`):**
  - Extended `@rack-mcp/core-domain` with `ups_battery_wh`, `estimated_price_eur`, typical & peak UPS runtime calculation (at 85% inverter efficiency), `total_idle_watts`, `annual_energy_kwh_typical`, and `estimated_hardware_budget_eur`, plus editable `€/kWh` electricity pricing in `BOM.md`, `InspectorSidebar`, and `BomAndExportsView`.
- **Interactive 3D U-Slot Shift+Drag, Custom Blueprint Wizard & 6 New Blueprints (`B8`):**
  - Added `Shift + PointerDown` vertical 3D U-slot repositioning (`MountedDevice3D` + `RackSceneCanvas`) with live AABB collision ghost preview (`#10B981`/`#EF4444`) and `drag-u-hud`.
  - Added `Custom Blueprint` wizard tab in `CatalogBuilderDrawer` and `rack-mcp new-blueprint` CLI command.
  - Added 6 curated YAML blueprints (`67 -> 73`): `minisforum-ms-01-workstation`, `sipeed-nanokvm-full`, `apple-mac-mini-m4`, `3dprint-10inch-mac-mini-m4-plus-2keystone-2u`, `deskpi-10inch-4bay-nvme-nas-2u`, and `ubiquiti-usw-pro-xg-8-poe`.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Deduplizierte Web-Viewer-Exporter (`A1`) & Auto-Security (`A2`):** Vollständige Umstellung von `@rack-mcp/web-viewer` auf die Shared-Exporter (`deserializeRackScene`) sowie Aktivierung von GitHub Dependabot Security Updates und automatischen 7-Tage Alpine `--pull`-Rebuilds auf dem Server.
- **Drag-and-Drop YAML- & NetBox/UniFi/Proxmox-Import (`A3` & `B7`):** Direkter Browser-Datei-Upload/Drag-and-Drop sowie neuer CLI-Befehl `rack-mcp import` inkl. automatischer Erkennung von NetBox-, UniFi- und Proxmox-VE-Exporten.
- **Parametrischer Custom-Device-Bracket-Generator & 3D-`.STL`-Vorschau (`B4`):** Neuer Konfigurator für individuelle 1U–3U-Gerätehalterungen mit Live-Passformprüfung, OpenSCAD-/2-Mannigfaltig-STL-Export und interaktiver Three.js-3D-Vorschau (`<StlPreview3D />`).
- **Kabel-Etiketten-Export (`B5`):** Neue `labels.csv`- (mit Formel-Injektionsschutz) & `labels.svg`-Generatoren (`12 / 18 / 24 mm`) für Brother P-Touch, DYMO und Niimbot inkl. MCP-Tool- und Web-UI-Integration.
- **USV-Laufzeit, jährliche Stromkosten (€/kWh) & Hardware-Budget (`B6`):** Typische/Peak-Autonomieberechnung (85 % Wirkungsgrad), editierbarer Strompreis (`€/kWh`) in UI und `BOM.md` sowie Richtpreis-Kalkulation.
- **3D U-Slot Shift+Drag, Custom-Blueprint-Wizard & +6 Blueprints (`67 → 73`, `B8`):** Direktes vertikales Verschieben im 3D-Rack mit Kollisionsvorschau, grafischer Blueprint-Wizard in Web-UI & CLI (`rack-mcp new-blueprint`) sowie 6 neue Community-Blueprints (Mac Mini M4, Minisforum MS-01, NanoKVM, DeskPi 4-Bay NVMe NAS, USW-Pro-XG-8-PoE).

## [0.7.9] - 2026-11-23

### Security & Dependencies — Transitive Hono CVE Remediation, Vitest 5.1 & Toolchain Updates (`pnpm-workspace.yaml`, `.github`)
- **Resolved All 7 Transitive Runtime Security Advisories (`hono` & `@hono/node-server`):**
  - Pinned minimum patched runtime overrides (`hono >= 4.13.16` -> `4.13.20` and `@hono/node-server >= 2.1.6` -> `2.1.11`) in `pnpm-workspace.yaml` beneath `@modelcontextprotocol/sdk@1.32.2`, closing all 7 GitHub Dependabot & Trivy alerts (`CVE-2026-126210`, `CVE-2026-126343`, `CVE-2026-126355`, `CVE-2026-126356`, `CVE-2026-126357`, `CVE-2026-126358`, `CVE-2026-126359`) with `0` `pnpm audit` vulnerabilities.
- **Production, Dev & GitHub Actions Dependency Updates (`#15`, `#17`, `#18`):**
  - Merged grouped Dependabot updates: `ws` `8.22.1 -> 8.23.0`, `pnpm/action-setup` `v5 -> v6`, `vite` `8.3.5 -> 8.3.8`, `@vitejs/plugin-react` `6.1.2 -> 6.3.0`, `jsdom` `30.1.3 -> 31.0.1`, `webmcp-types` `0.1.10 -> 0.1.11`, and `vitest` `^5.0.5 -> ^5.1.0`.
  - Removed the obsolete `vitest: "^4.1.12"` and `"@vitest/mocker": "^4.1.12"` workspace overrides so `vitest@5.1.1` runs cleanly across all 10 unit & integration suites (57 tests).

### 🇩🇪 Zusammenfassung (Deutsch)
- **Behebung aller 7 transitiven Sicherheitswarnungen (`hono` & `@hono/node-server`):**
  - Gepatchte Mindestversionen (`hono >= 4.13.16` → `4.13.20` und `@hono/node-server >= 2.1.6` → `2.1.11`) in `pnpm-workspace.yaml` unterhalb von `@modelcontextprotocol/sdk@1.32.2` festgeschrieben — schließt alle 7 GitHub-Dependabot- und Node.js-Trivy-Alerts (`CVE-2026-126210`, `126343`, `126355`–`126359`) mit `0` `pnpm audit`-Befunden.
- **Abhängigkeits-, CI- & Vitest-5.1-Updates (`#15`, `#17`, `#18`):**
  - Alle drei gruppierten Dependabot-PRs gemergt (`ws 8.23.0`, `pnpm/action-setup v6`, `vite 8.3.8`, `@vitejs/plugin-react 6.3.0`, `jsdom 31.0.1`, `webmcp-types 0.1.11`, `vitest ^5.1.0`) und die veralteten `vitest ^4.1.12`-Overrides entfernt, sodass alle 10 Test-Suites (57 Tests) nativ auf `vitest@5.1.1` laufen.

## [0.7.8] - 2026-11-03

### Security & CI — CodeQL Full HTML/Markdown Sanitization & Grouped Dependabot (`@rack-mcp/exporters`, `.github`)
- **CodeQL High Alert Remediation for Incomplete String Escaping (`@rack-mcp/exporters`, `bom-markdown.ts`):**
  - Resolved GitHub CodeQL High Alert (`js/incomplete-sanitization` / `js/incomplete-html-sanitization`) in `sanitizeMarkdownText` and `sanitizeMarkdownCell` by fully encoding `&`, `<`, `>`, `"`, and `'` into valid XML/HTML entities (`&amp;`, `&lt;`, `&gt;`, `&quot;`, `&#39;`) and escaping Markdown table cell backslashes (`\\`) before pipes (`\|`).
- **Grouped Dependabot Updates & TypeScript Major Version Lock (`.github/dependabot.yml`):**
  - Grouped Dependabot updates into `production-dependencies`, `dev-dependencies`, and `github-actions` to eliminate individual PR spam (consolidating 11 fragmented PRs into single atomic batches).
  - Explicitly locked TypeScript to semver-minor (`ignore: [typescript: semver-major]`) to preserve strict TypeScript 5.9 compiler gates and prevent broken TS 7 major bumps.
  - Closed failing Dependabot PRs #8 and #11.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Behebung der CodeQL-Sicherheitswarnung in `bom-markdown.ts`:**
  - Vollständige HTML- und Markdown-Zeichenmaskierung (`&`, `<`, `>`, `"`, `'` sowie Backslash-Escaping vor Tabellen-Pipes `\|`), wodurch der CodeQL-High-Alert („Incomplete string escaping or encoding") restlos aufgelöst wird.
- **Gruppierte Dependabot-Updates & TypeScript 5.9 Schutz:**
  - Dependabot fasst Aktualisierungen ab sofort gebündelt nach `production-dependencies`, `dev-dependencies` und `github-actions` zusammen (beendet die Flut an Einzel-PRs).
  - Major-Versionen von TypeScript werden ignoriert, um die strikten TypeScript 5.9 Compiler-Gates stabil zu halten; die fehlerhaften PRs #8 und #11 wurden geschlossen.

## [0.7.7] - 2026-11-03

### Security & Performance — Dual Security Audit Remediation, 3D Cable Router Acceleration & Viewer Token Isolation (🇬🇧 English)
- **Workspace-Confined `export_deliverables` & Local Sidecar DNS-Rebinding Guard (`@rack-mcp/mcp-server`, `@rack-mcp/cli`):**
  - Confined MCP `export_deliverables` `output_dir` resolution to the active project workspace directory (including `fs.realpathSync` ancestor symlink checks) so prompt-injected `../` or absolute paths cannot write files outside the workspace, while preserving explicit `--out-dir` support for human CLI invocations.
  - Added `Host` header validation (`isAllowedLocalHostHeader`, returning `421 Misdirected Request`) on local sidecar HTTP and WebSocket upgrade endpoints to block DNS rebinding attacks, added a stderr warning when local sidecar binds to `0.0.0.0`/`::`, and validated `discoverActiveSidecarProjectPath` against `process.cwd()`.
- **HMAC `viewerToken` Separation, Read-Only Remote Viewer WebSockets & Proxy/IPv6 Hardening (`@rack-mcp/mcp-server`, `@rack-mcp/web-viewer`):**
  - Separated the public read-only `viewerToken` (`HMAC-SHA256(secret, sessionId).slice(0, 32)`) used in `live_viewer_url` (`/?session=<viewerToken>`) and `/api/export/*` from the secret write-capable `Mcp-Session-Id` header so shared viewer links cannot be used to hijack `POST /mcp`.
  - Enforced read-only tool execution on remote viewer WebSockets (`/ws?session=<viewerToken>`) unless authenticated with `Mcp-Session-Id`, added per-WebSocket command rate limiting (`60 commands/min`) and `4 MB` `bufferedAmount` backpressure guards, restricted `isTrustedProxyAddress` to loopback, the Docker DMZ bridge (`172.30.250.0/29`), and explicit `RACK_MCP_TRUSTED_PROXIES`, normalized IPv6 rate-limit buckets to `/64` prefixes, rate-limited `/metrics` and `/api/telemetry` prior to Bearer-token verification, and stopped persisting the HMAC secret `saltHex` inside `telemetry.json`.
- **10x Faster 3D Catmull-Rom Cable Routing & Exporter/Schema Hardening (`@rack-mcp/core-domain`, `@rack-mcp/exporters`):**
  - Accelerated `routeProjectCables` in `catmull-rom-router.ts` via collinear spline segment compaction, 3D AABB segment/route bounding-box culling, `WeakMap<ComputedRackGeometry, ...>` obstacle caching, 8-subdivision candidate screening, and geometry-preserving route reuse in `evaluateRackScene` (e.g., on `hostname` renames).
  - Sanitized control/newline characters in OpenSCAD `.scad` comment interpolations, bounded `.stl` grid subdivisions (`MAX_STL_GRID_CELLS = 200,000`), escaped `|` and `<`/`>` in `BOM.md` Markdown tables, added missing `.max(...)` bounds across `hardware-blueprint.ts` and `mcp-tools.ts`, moved `pnpm` workspace overrides to `pnpm-workspace.yaml` for `pnpm v12` compatibility, split Three.js into a dedicated `vendor-three` Vite chunk, and added `.github/dependabot.yml`.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Pfad-Containment für `export_deliverables` & DNS-Rebinding-Schutz (`@rack-mcp/mcp-server`, `@rack-mcp/cli`):**
  - `export_deliverables` prüft in lokalen MCP-Sessions das Zielverzeichnis `output_dir` (inkl. `fs.realpathSync`-Symlink-Prüfung) strikt gegen das aktive Projektverzeichnis (`OUT_OF_RACK_BOUNDS` bei Ausbruchsversuchen per `../` oder absoluten Pfaden).
  - Der lokale Sidecar-Server (`127.0.0.1:3100`) validiert den `Host`-Header bei HTTP- und WebSocket-Anfragen (`421 Misdirected Request` gegen DNS-Rebinding).
- **Getrennte Read-Only `viewerToken`, geschützte Remote-WebSockets & IPv6-`/64`-Rate-Limiting (`@rack-mcp/mcp-server`, `@rack-mcp/web-viewer`):**
  - Öffentliche `live_viewer_url`- und Export-Links nutzen ab sofort einen abgeleiteten HMAC-SHA256-`viewerToken` statt der geheimen `Mcp-Session-Id`; unauthentifizierte Remote-Viewer-WebSockets sind schreibgeschützt (`readOnly: true`) und auf `60 Befehle/Min.` begrenzt.
  - Proxy-Header (`X-Forwarded-For`, `X-Real-IP`) werden nur noch von Loopback, der Docker-DMZ (`172.30.250.0/29`) oder `RACK_MCP_TRUSTED_PROXIES` akzeptiert; IPv6-Adressen werden für Rate-Limits auf `/64`-Präfixe zusammengefasst, und der geheime Telemetrie-HMAC-Schlüssel (`saltHex`) wird nicht mehr in `telemetry.json` auf die Festplatte geschrieben.
- **10x schnelleres 3D-Kabel-Routing & Exporter-/Schema-Härtung (`@rack-mcp/core-domain`, `@rack-mcp/exporters`):**
  - 3D-AABB-Vorfilterung, kollineare Spline-Kompaktierung, `WeakMap`-Geometrie-Caching und Routen-Wiederverwendung bei reinen Umbenennungen (`evaluateRackScene`) beschleunigen das 3D-Kabel-Routing drastisch; OpenSCAD-Kommentare und Markdown-BOM-Tabellen sind gegen Newline-/Pipe-/HTML-Injection gehärtet.

## [0.7.6] - 2026-11-02

### Fixed — Remote MCP Crawler Telemetry, Idle Probe Session Cleanup & Resilient MCP Registry Publishing (🇬🇧 English)
- **Accurate AI-Client Telemetry (`@rack-mcp/mcp-server`, `telemetry-tracker.ts`):** `classifyMcpClientFamily` now evaluates interactive MCP `clientInfo.name` first and then classifies automated MCP directory crawlers, liveness monitors, trust scorers, and indexers (`mcpbeat`, `AgentRankProbe`, `SealKeeperBot`, `EveryMCP-Probe`, `mcptry.com indexer`, `MCPWatch`, `GolemreachTrustBot`, and any `*Bot` / `probe` / `indexer` / `(+https://…)` User-Agent) as `registry-probe`, so ~1,500 crawler sessions per few days no longer inflate the `other-mcp` session counter on the Grafana dashboard.
- **Short Idle TTL for Never-Used Sessions (`remote-session-registry.ts`):** Remote MCP sessions that never executed a single tool and have no open 3D Web-Viewer WebSocket now expire after `10 min` idle (`unusedSessionTtlMs`) instead of `2 h`, releasing crawler-held in-memory rack workspaces far sooner while interactive tool sessions keep the full `2 h` TTL.
- **Resilient MCP Registry Publishing (`.github/workflows/release.yml`):** Wrapped `mcp-publisher login github-oidc` + `publish` in a 5-attempt linear-backoff retry loop after the `v0.7.5` release job failed transiently at the registry publish step (all build, test, CAD deliverable, `.mcpb`, and GitHub Release steps had succeeded).

### 🇩🇪 Zusammenfassung (Deutsch)
- **Korrekte KI-Client-Statistik:** Automatische MCP-Verzeichnis-Crawler und Erreichbarkeits-Checker (`mcpbeat`, `AgentRankProbe`, `SealKeeperBot`, `EveryMCP-Probe`, `mcptry.com` u. a.) werden jetzt als `registry-probe` statt `other-mcp` gezählt — die ~1.570 „other-mcp"-Sessions im Grafana-Dashboard waren fast ausschließlich solche Bots.
- **Schnellere Bereinigung ungenutzter Sessions:** Sessions ohne einen einzigen Tool-Aufruf und ohne offenen 3D-Viewer laufen nach `10 Min.` Leerlauf ab (statt `2 Std.`); echte Nutzer-Sessions behalten `2 Std.`.
- **Robuster MCP-Registry-Upload:** Der Veröffentlichungsschritt im Release-Workflow versucht es jetzt bis zu 5-mal erneut, nachdem `v0.7.5` dort einmalig fehlgeschlagen war.

## [0.7.5] - 2026-10-29

### Improved — Precision 5/5 TDQS MCP Tool Descriptions Across All 12 Tools (`@rack-mcp/core-domain`) (🇬🇧 English)
- **Per-Tool TDQS Optimization (`Behavior`, `Conciseness`, and `Parameters` in `packages/core-domain/src/schemas/mcp-tools.ts`):**
  - Restructured all 12 `MCP_TOOL_DEFINITIONS` descriptions into crisp, parenthetical-free 4-sentence contracts eliminating multi-clause run-on sentences and redundant schema restatements (`1U = 44.45mm` in `init_rack`, `output_dir` mode-dependence in `export_deliverables`).
  - Added explicit behavioral guarantees beyond boolean MCP annotations: deterministic catalog registration ordering and bounded unpaginated responses (`search_catalog`, `get_device_blueprint`), fixed output filenames and in-place overwrite vs. zero-disk remote URL streaming (`export_deliverables`), in-place `cable_id` upsert isolation (`connect_cables`), and non-throwing `status: 'INVALID'` diagnostic payloads (`disconnect_cables`, `define_custom_blueprint`).
  - Documented non-obvious cross-field parameter constraints across all parameterized tools: top-level `blueprint` wrapper and port-coordinate bounds (`define_custom_blueprint`), `rail_depth_mm + rear_clearance_mm` `+Z` wall bounds and `project_name` deliverable titles (`init_rack`), cross-hierarchy `instance_id` uniqueness/resolution (`mount_equipment`, `modify_equipment`), sequential `groups[] -> endpoints[]` port allocation and `custom_labels[]` index overrides (`plan_external_endpoints`), and undo/redo ring-buffer exclusions (`undo_redo`).

### 🇩🇪 Zusammenfassung (Deutsch)
- **TDQS-5/5-Feinschliff aller 12 MCP-Tool-Beschreibungen (`@rack-mcp/core-domain`):**
  - Alle 12 Tool-Beschreibungen in `packages/core-domain/src/schemas/mcp-tools.ts` für maximale LLM-Lesbarkeit und Glama-TDQS-Bewertung (`Behavior`, `Conciseness`, `Parameters`) in prägnante 4-Satz-Definitionen ohne verschachtelte Klammern oder Schema-Doppelungen umstrukturiert.
  - Fehlende Verhaltens- und Parameter-Details ergänzt: deterministische Katalog-Sortierung und unpaginierte Antwortgrenzen (`search_catalog`, `get_device_blueprint`), exakte Export-Dateinamen (`elevation.svg`, `wiring-schematic.svg`, `BOM.md`, `rack-scene.glb`, `<slug>.scad/.stl`) inkl. Überschreib-Verhalten (`export_deliverables`), Top-Level-`blueprint`-Wrapper (`define_custom_blueprint`), `rail_depth_mm + rear_clearance_mm`-Tiefengrenzen (`init_rack`) sowie Undo-/Redo-Stack-Regeln (`undo_redo`).

## [0.7.4] - 2026-10-29

### Improved & Fixed — Agent Skill (`SKILL.md`), 5 EIA-310 Archetypes & MCP Prompt/Schema Parity (🇬🇧 English)
- **Comprehensive `SKILL.md` Overhaul (`skills/rack-architect/SKILL.md`, `.agents/skills/rack-architect/SKILL.md`):**
  - Updated Hosted Remote MCP (`https://mcp.rackarchitect.dev/mcp`) guidance to reference the exact `data.live_viewer_url` field (`https://mcp.rackarchitect.dev/?session=<uuid>`), zero-disk HTTPS `data.exported_files[].download_url` + `data.rack_yaml_url` deliverable streaming (`2h` idle session TTL), permanent `#rack=v1.<base64url>` share links, and all `4` built-in MCP resources (`rack://current/*`) + `5` guided MCP prompts.
  - Documented `v0.7.2` rear-mounted PDU cavity routing (`resolveEffectivePortZone`), front `3dprint-*-cover-panel-*` pairing on shallow rear-PDU `U`-slots, detour-aware cross-face open-`U` / brush-panel portal selection (`scorePortalCandidate`, `preferred_portal_u`), all 3 categories of 3D-printable parts (modular carriers, desktop switch PETG cradles, designer cover panels), and the 2-Section `wiring-schematic.svg` (3-Tier Power/PoE DAG + Multi-Track Orthogonal Router).
  - Added **Archetype 5 (`6-Inch Portable Micro-Homelab, Edge & Travel Rack`)**, clarified `3dprint-19inch-dual-minipc-poe-carrier-1u` (`<= 182 mm` 1-Liter Mini-PCs + Pi 5 Quorum) vs. `3dprint-19inch-triple-mini-pc-carrier` (`<= 145 mm` compact nodes) in Archetype 4 & Phase 1 to prevent `SLOT_DIMENSION_OVERFLOW`, and aligned Phase 4 & Phase 5 1:1 with all `20` `CableTypeSchema` values and all `21` `DiagnosticCodeSchema` codes (`Stages 1–5`).
- **MCP Server Instructions & Guided Prompts Alignment (`@rack-mcp/core-domain`, `@rack-mcp/mcp-server`):**
  - Updated `RACK_MCP_SERVER_INSTRUCTIONS` and `export_deliverables.description` in `mcp-tools.ts`, and fixed `search_catalog({ category: "modular-carrier" })`, real catalog carrier slugs, canonical `power-usb-c` / `power-dc-5525` cable enums, and `THERMAL_HOTSPOT_STACKING` / `ACOUSTIC_NOISE_HIGH` diagnostic codes in the built-in MCP prompts in `packages/mcp-server/src/mcp/server.ts`.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Umfassendes Update des AI-Agent-Skills (`skills/rack-architect/SKILL.md` & `.agents/skills/rack-architect/SKILL.md`):**
  - Exakte Beschreibung des Hosted-Remote-MCP-Workflows (`https://mcp.rackarchitect.dev/mcp` mit `data.live_viewer_url`, direkten HTTPS-`download_url`-Exporten, `data.rack_yaml_url`, `2h` Session-TTL und `#rack=v1.`-Share-Links) sowie aller `4` MCP-Resources und `5` geführten MCP-Prompts.
  - Neue Engine-Funktionen aus `v0.5.0`–`v0.7.3` integriert: rückseitige PDU-Innenraumführung (`resolveEffectivePortZone`) kombiniert mit vorderen 3D-Druck-Designer-Cover-Panels, automatische Open-`U`- / Bürstenpanel-Portalwahl (`scorePortalCandidate`, `preferred_portal_u`), Unterscheidung zwischen `19"` Dual-Mini-PC-Träger (`<= 182 mm` für 1-Liter-Mini-PCs + Pi 5 Quorum) und Triple-Träger (`<= 145 mm`) sowie ein neuer **5. Referenz-Archetyp für `6-Zoll` Micro-Homelabs**.
  - 100 % Abgleich aller Tabellen und MCP-Prompts (`server.ts`, `mcp-tools.ts`) mit allen `21` echten `DiagnosticCodeSchema`-Codes (`Stufen 1–5`), allen `20` `CableTypeSchema`-Typen und allen `67` Katalog-Blueprints.

## [0.7.3] - 2026-10-29

### Changed & Added — Official `https://mcp.rackarchitect.dev` Dual-Stack HTTPS Domain & Multi-Origin CSWSH Support (🇬🇧 English)
- **Official Hosted Remote MCP & Live 3D Studio Domain (`https://mcp.rackarchitect.dev`):**
  - Migrated the canonical Hosted Remote MCP and Live 3D Studio URLs across `README.md`, `server.json` (MCP Registry), `glama.json`, `skills/rack-architect/SKILL.md`, `.agents/skills/rack-architect/SKILL.md`, `packages/mcp-server/README.md`, `packages/cli/README.md`, `docs/COMPLETE_SYSTEM_HANDBOOK.md`, `docs/RELEASE_NOTES.md`, and `AGENTS.md` to **`https://mcp.rackarchitect.dev`** (`Streamable HTTP` at `/mcp`, `SSE` at `/sse`, per-session `wss://` Live 3D Studio at `/?session=<uuid>`, and discovery at `/.well-known/mcp.json`) over Dual-Stack IPv4 + IPv6 with Let's Encrypt ECDSA TLS, HTTP/2, and HSTS.
- **Multi-Origin CSWSH & Scoped Session CORS Support (`@rack-mcp/mcp-server`):**
  - Added `additionalAllowedOrigins` (`RackSidecarServerOptions`) and comma-separated `RACK_MCP_ALLOWED_ORIGINS` environment parsing in `packages/mcp-server/src/sidecar/sidecar-server.ts` so secondary/legacy domains (`https://rack-mcp.167.233.80.33.sslip.io`) pass strict WebSocket Cross-Site WebSocket Hijacking (`CSWSH`) `Origin` verification and `/api/state` + `/api/export/*` scoped CORS alongside the primary `RACK_MCP_PUBLIC_URL` (`https://mcp.rackarchitect.dev`), while continuing to reject all untrusted cross-site origins with `403`.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Offizielle Dual-Stack-HTTPS-Domain `https://mcp.rackarchitect.dev`:**
  - Alle gehosteten Remote-MCP- und Live-3D-Studio-Endpunkte in `README.md`, `server.json`, `glama.json`, `SKILL.md`, den Paket-READMEs, `docs/COMPLETE_SYSTEM_HANDBOOK.md`, `docs/RELEASE_NOTES.md` und `AGENTS.md` auf die offizielle Domain **`https://mcp.rackarchitect.dev`** (`Streamable HTTP` unter `/mcp`, `SSE` unter `/sse`, Live-3D-Session-Viewer unter `/?session=<uuid>` via `wss://` sowie `/.well-known/mcp.json`) mit Dual-Stack IPv4 + IPv6, Let's Encrypt ECDSA-TLS, HTTP/2 und HSTS umgestellt.
- **Multi-Origin CSWSH- & CORS-Unterstützung für nahtlosen Parallelbetrieb (`@rack-mcp/mcp-server`):**
  - `additionalAllowedOrigins` und `RACK_MCP_ALLOWED_ORIGINS` in `packages/mcp-server/src/sidecar/sidecar-server.ts` ergänzt, sodass bestehende Links über den bisherigen `sslip.io`-Endpunkt parallel zu `https://mcp.rackarchitect.dev` ohne Unterbrechung weiterlaufen, während fremde Dritt-Domains weiterhin strikt per `403` blockiert werden.

## [0.7.2] - 2026-10-29

### Fixed — 3D Cavity Cable Routing, Rear-PDU Port Zone Resolution & 2D CAD / Wiring Plan Overhaul (🇬🇧 English)
- **Physical Port Zone Resolution & Internal Rear Cavity 3D Routing (`@rack-mcp/core-domain`):**
  - Exported `resolveEffectivePortZone` in `catmull-rom-router.ts` so inward-facing (`-Z`) ports on rear-mounted PDUs (`device.face === 'rear'` or `world_position.z > 35 mm`, such as `brennenstuhl-19inch-pdu-8way-schuko-1u:ac_in`) classify as `'rear'` cavity endpoints rather than `'front'` rail endpoints — eliminating bogus cross-face detours where rear UPS-to-PDU power cords crossed out a front brush panel and stabbed straight through front cover panels (`cover-u3`).
  - Added exact 3D Kay-Kajiya segment-vs-AABB chassis clearance checks (`segmentIntersectsExpandedAabb`, `computeMinChassisClearanceMm`), internal gap-first `computeRearPlenumZ` (`gapMinZ` / `gapMaxZ` threading between front device backs and rear-rail PDUs, plus `9.5 mm` outer-rear PDU step-overs), and detour-aware `scorePortalCandidate` so cross-face cables choose adjacent open-U portals (`U6`) and compact rear Z-depths behind short-depth Mini-PCs instead of detouring across distant brush panels (`U9`) or to the `400 mm` rear rails.
- **High-Contrast 2D Elevation, True 3D Z-Y Cutaway & Multi-Track Wiring Plan (`@rack-mcp/exporters`, `@rack-mcp/web-viewer`):**
  - Exported `ensureHighContrastCableHex` to lift ultra-dark `#18181B` / `#000000` power cords to crisp metallic graphite across 3D tubes (`CableTube3D.tsx`), `elevation.svg`, and `wiring-schematic.svg`, plus luminance-adaptive dark labels on anodized silver Ubiquiti faceplates and deferred top-layer `●->REAR` / `FRONT->●` portal grommet badges.
  - Upgraded `SIDE-PROFILE DEPTH CUTAWAY (Z-Y)` in both `elevation-svg.ts` and `standalone-homelab.ts` to project actual 3D `route.waypoints` `(z, y)` trajectories, added dashed `OPEN CABLE PASS-THROUGH PORTAL` guide bands and nearest-rail left/right duct selection, and upgraded `renderClientSideWiringSvg` to a full 2-Section **3-Tier Power/PoE Distribution DAG + Grouped Device Cards & Multi-Track Orthogonal Channel Router**.
  - Updated `useRackState.ts` so live session URLs carrying a `#rack=v1.` backup hash (`/?session=<uuid>#rack=v1...`) connect via live WebSocket first while preserving standalone `#rack=v1.` fallback when a session expires, and widened the 3D overhead roof conduit collar (`RackSceneCanvas.tsx`) for 9+ external building drops.

### 🇩🇪 Zusammenfassung (Deutsch)
- **3D-Kabelführung im hinteren Rack-Innenraum & Korrektur für rückseitig montierte PDUs (`@rack-mcp/core-domain`):**
  - `resolveEffectivePortZone` in `catmull-rom-router.ts` eingeführt: Nach innen gerichtete Anschlüsse (`-Z`) an hinten montierten Steckdosenleisten (`pdu-01` auf `face: 'rear'`, z. B. `ac_in` & Schuko-Ausgänge) werden korrekt dem hinteren Rack-Raum (`'rear'`) zugeordnet — dadurch laufen USV-zu-PDU-Stromkabel direkt auf kurzem Weg im hinteren Zwischenraum (`Z ≈ 318 mm`), statt unsinnig vorne aus dem Bürstenpanel herauszukommen und quer durch die vordere `U3`-Blende (`cover-u3`) zu stechen.
  - Exakte 3D-Segment-gegen-Gehäuse-Kollisionsprüfung (`segmentIntersectsExpandedAabb`), interne Spaltführung (`computeRearPlenumZ` führt USV-Stromkabel sauber durch den freien Innenraum zwischen kurzen Frontgeräten und der hinteren PDU bzw. sauber `9,5 mm` über die Oberkante der PDU hinweg) sowie umwegsensible Portal-Auswahl (`scorePortalCandidate` nutzt den direkt angrenzenden freien `U6`-Durchlass mit kompakter Tiefe hinter den Mini-PCs statt unnötiger Umwege über `U9` oder die `400 mm`-Rückwand).
- **Kontraststarker 2D-Bauplan (`elevation.svg`), echter Z-Y-Seitenschnitt & komplett neuer Live-Kabelplan (`@rack-mcp/exporters`, `@rack-mcp/web-viewer`):**
  - `ensureHighContrastCableHex` hebt tiefschwarze `#18181B`-Stromkabel in 3D und allen 2D-Plänen automatisch auf gut erkennbares Metallic-Graphit an; helle silberne Ubiquiti-Gehäuse erhalten kontraststarke dunkle Beschriftungen und `●->REAR` / `FRONT->●` Portal-Badges liegen stets sauber über allen Kabellinien.
  - Der 2D-Seitenschnitt (`SIDE-PROFILE DEPTH CUTAWAY`) projiziert jetzt exakt die echten kollisionsfreien 3D-Waypoints `(z, y)`; der Live-/Browser-Kabelplan (`Wiring Plan` / `renderClientSideWiringSvg`) wurde von der alten flachen Liste auf einen vollwertigen **2-Sektionen-Schaltplan (3-stufiger USV/PDU/PoE-Strombaum + gruppierte Geräte-Karten mit Multi-Track-Bus-Router)** aktualisiert.
  - Kombinierte Live-Session- & Share-Links (`/?session=<uuid>#rack=v1...`) verbinden sich jetzt vorrangig live per WebSocket mit der MCP-Session (mit `#rack=v1.` als automatischem Fallback nach Session-Ablauf).

## [0.7.1] - 2026-10-29

### Documentation & Visual Showcase (🇬🇧 English)
- **Animated 6-Scene 3D/2D Hero Demo GIF (`docs/assets/rack-architect-hero-demo.gif`, `README.md`, `docs/RELEASE_NOTES.md`):**
  - Captured and embedded an optimized, GitHub-autoplay-ready (`< 8 MB`, `1040x590`, zero-dither dark Carbon/Zinc palette) 6-scene animated Hero showcase directly in the top Hero section of `README.md` and `docs/RELEASE_NOTES.md`, demonstrating the real-time 3D Digital Twin (`19` devices + `22` collision-free 3D cables & building drops), `X-Ray` + `Explode Z (140 mm)` sub-U carrier and rear Schuko plug clearance wireframes, live `PLUG_CLEARANCE_COLLISION` detection, autonomous MCP agent self-correction, true-to-scale 2D `elevation.svg` & `wiring-schematic.svg` CAD views, `.STL`/`.SCAD` 3D-print BOM hub, and instant `19"` / `10"` / `6"` EIA-310 rack switching.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Animiertes 6-Szenen 3D/2D Hero-Demo-GIF (`docs/assets/rack-architect-hero-demo.gif`, `README.md`, `docs/RELEASE_NOTES.md`):**
  - Ein scharfes, für GitHub-Inline-Autoplay optimiertes (`< 8 MB`, `1040x590`, artefaktfreie Carbon/Zinc-Farbpalette) Hero-Demo-GIF direkt oben in der `README.md` und den `docs/RELEASE_NOTES.md` eingebettet — zeigt in 6 Live-Szenen den 3D Digital Twin (`19` Geräte + `22` kollisionsfreie 3D-Kabel), `X-Ray` & `Explode Z (140 mm)` mit Schuko-/IEC-Stecker-Freiräumen, die Live-Kollisionserkennung (`PLUG_CLEARANCE_COLLISION`), die autonome MCP-Selbstkorrektur, die 2D-CAD-Pläne (`elevation.svg` & `wiring-schematic.svg`), den `.STL`/`.SCAD`-3D-Druck- & BOM-Hub sowie den Wechsel auf ein 19-Zoll-Enterprise-Rack.

## [0.7.0] - 2026-10-29

### Added — GDPR-Safe MCP Usage, AI Client & Traffic Telemetry (`@rack-mcp/mcp-server`, `@rack-mcp/cli`) (🇬🇧 English)
- **Privacy-First Usage, Active MCP Tool & Wire-Traffic Telemetry Engine (`packages/mcp-server/src/telemetry/telemetry-tracker.ts`):**
  - Added `RackTelemetryTracker` tracking active and cumulative Remote MCP sessions (`streamable-http` vs `sse`), per-tool invocation counters (`calls`, `errors`, `durationMsSum` across all 12 MCP tools), AI client family classification (`claude-desktop`, `claude-code`, `cursor`, `windsurf`, `antigravity`, `vscode-copilot`, `zed`, `mcp-inspector`, `registry-probe`, `other-mcp`) from MCP `initialize` `clientInfo.name` and HTTP `User-Agent`, deliverable export format downloads (`svg`, `wiring`, `bom`, `glb`, `stl`, `scad`, `yaml`), and HTTP/WebSocket wire-byte traffic accounting (`mcp_http`, `viewer_assets`, `export_downloads`, `websocket`, `bot_scanner`).
  - Implemented GDPR-compliant rolling daily (`Today` / `7d` / `30d`) unique visitor deduplication via salted HMAC-SHA256 hashes (`RACK_MCP_TELEMETRY_SALT`, zero raw IP addresses ever stored in memory or on disk, bounded 31-day window) distinguishing **active MCP tool users (`mcp_active`)**, **connected MCP sessions (`mcp_connected`)**, **3D Web-Viewer users (`web_viewer`)**, and **internet scanners (`bot_scanner`)**.
  - Added Bearer-token / direct-loopback-gated `GET /metrics` (Prometheus OpenMetrics exposition) and `GET /api/telemetry` (structured JSON + Homepage `customapi` summary fields) secured via constant-time `crypto.timingSafeEqual` (`RACK_MCP_METRICS_TOKEN`), plus optional debounced atomic state persistence (`RACK_MCP_TELEMETRY_FILE`) for dedicated container data volumes while preserving `read_only: true` root filesystems.

### 🇩🇪 Zusammenfassung (Deutsch)
- **DSGVO-konformer MCP-Nutzungs-, KI-Client- & Traffic-Tracker (`@rack-mcp/mcp-server`, `@rack-mcp/cli`):**
  - `RackTelemetryTracker` ergänzt: erfasst aktive und gesamte Remote-MCP-Sessions (`streamable-http` & `sse`), Aufrufe/Fehler/Laufzeiten pro MCP-Tool (alle 12 Tools), verwendete KI-Clients (`claude-desktop`, `claude-code`, `cursor`, `windsurf`, `antigravity`, `vscode-copilot`, `zed`, `mcp-inspector`, `registry-probe`, `other-mcp`), CAD-/3D-Druck-Downloads nach Format (`svg`, `wiring`, `bom`, `glb`, `stl`, `scad`, `yaml`) sowie den ein- und ausgehenden Netzwerk-Traffic nach Kategorie (`mcp_http`, `viewer_assets`, `export_downloads`, `websocket`, `bot_scanner`).
  - DSGVO-konforme eindeutige Nutzerzählung (`Heute` / `7 Tage` / `30 Tage`) über gesalzene HMAC-SHA256-Hashes (`RACK_MCP_TELEMETRY_SALT`, **keine** Speicherung echter IP-Adressen, automatische 31-Tage-Rotation) mit klarer Trennung zwischen **aktiven MCP-Tool-Nutzern (`mcp_active`)**, **reinen MCP-Verbindungen (`mcp_connected`)**, **3D-Web-Viewer-Besuchern (`web_viewer`)** und **Bots/Scannern (`bot_scanner`)**.
  - Abgesicherte Endpunkte `GET /metrics` (Prometheus/Grafana) und `GET /api/telemetry` (JSON + Homepage-Dashboard-Widget) mit konstantzeitgeprüftem Bearer-Token (`RACK_MCP_METRICS_TOKEN`, öffentlich `403 Forbidden`) sowie optionaler atomarer Persistenz (`RACK_MCP_TELEMETRY_FILE`) für dedizierte Docker-Volumes bei weiterhin strikt schreibgeschütztem Container-Root (`read_only: true`).

## [0.6.7] - 2026-10-29

### Fixed — Release Pipeline & CodeQL Code Scanning Remediation (🇬🇧 English)
- **GitHub Actions Release Pipeline & Official MCP Registry `server.json` Validation (`.github/workflows/release.yml`, `server.json`):**
  - Restored the `"packages"` (`mcpb` desktop bundle) manifest entry alongside `"remotes"` (`streamable-http` + `sse`) in `server.json`, added defensive `packages` initialization in `.github/workflows/release.yml` Step 7, and kept `server.json` `description` within the official MCP Registry `<= 100`-character schema constraint (`mcp-publisher validate`).
- **GitHub CodeQL Security & Quality Remediation (`@rack-mcp/exporters`, `@rack-mcp/web-viewer`, `@rack-mcp/mcp-server`, `@rack-mcp/core-domain`, `@rack-mcp/hardware-catalog`):**
  - Fixed overly permissive character-class ranges (`[^A-Z0-9 -._/]` -> `[^A-Z0-9 ._/-]`, CodeQL `js/overly-large-range`) in `sanitizeCoverPanelLabel` (`openscad-carrier.ts`) and `sanitizeClientCoverPanelLabel` (`standalone-homelab.ts`), preventing unintended ASCII `0x20..0x2E` punctuation leakage and covering glyph sanitization with dedicated unit tests.
  - Replaced `dangerouslySetInnerHTML` SVG preview rendering in `BomAndExportsView.tsx` with a sandboxed `data:image/svg+xml;charset=utf-8` `<img />` preview (`js/xss-through-dom`), replaced polynomial trailing-slash/padding/kebab regexes on HTTP-header-tainted inputs with deterministic $O(n)$ helpers (`js/polynomial-redos`), stripped untrusted `output_dir` parameters from WebSocket `export_deliverables` frames (`js/path-injection`), and hardened dynamic object-map indexing with `Object.defineProperty` guards.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Fix der GitHub-Release-Pipeline & Validierung für die offizielle MCP-Registry (`.github/workflows/release.yml`, `server.json`):**
  - In `server.json` sowohl das `"packages"`-Bundle (`mcpb`) als auch die gehosteten `"remotes"`-Endpunkte (`streamable-http` & `sse`) kombiniert, Step 7 in `.github/workflows/release.yml` abgesichert und die `description`-Länge auf das strikte `<= 100`-Zeichen-Limit von `mcp-publisher validate` abgestimmt.
- **Behebung der GitHub CodeQL Code-Scanning-Warnungen (`@rack-mcp/exporters`, `@rack-mcp/web-viewer`, `@rack-mcp/mcp-server`, `@rack-mcp/core-domain`, `@rack-mcp/hardware-catalog`):**
  - Unbeabsichtigte ASCII-Zeichenbereiche (`[^A-Z0-9 -._/]` -> `[^A-Z0-9 ._/-]`, CodeQL `js/overly-large-range`) in `sanitizeCoverPanelLabel` (`openscad-carrier.ts`) und `sanitizeClientCoverPanelLabel` (`standalone-homelab.ts`) behoben und durch Unit-Tests abgesichert.
  - `dangerouslySetInnerHTML` in `BomAndExportsView.tsx` durch ein gekapseltes `data:image/svg+xml` `<img />` ersetzt (`js/xss-through-dom`), lineare $O(n)$-String-Helfer gegen polynomielles Regex-Backtracking (`js/polynomial-redos`) ergänzt, `output_dir` aus WebSocket-Export-Kommandos gefiltert (`js/path-injection`) und dynamische Objekt-Maps über `Object.defineProperty` gehärtet.

## [0.6.6] - 2026-10-29

### Documentation & Registry Visibility (🇬🇧 English)
- **Zero-Install Hosted Remote MCP Visibility Across GitHub, Glama, Registry Manifests & Release Notes (`README.md`, `glama.json`, `server.json`, `docs/RELEASE_NOTES.md`, `docs/COMPLETE_SYSTEM_HANDBOOK.md`, `packages/*/README.md`, `skills/rack-architect/SKILL.md`):**
  - Promoted the live **Zero-Install Hosted Remote MCP endpoint** (`https://rack-mcp.167.233.80.33.sslip.io/mcp` via `Streamable HTTP`, `/sse` via `HTTP+SSE`, and live per-session 3D viewer `/?session=<uuid>`) right into the top Hero callout and **Option A** of the `30-Second Quickstart` in `README.md`, complete with an endpoint reference table, `mcpServers` JSON snippets, 1-line `claude mcp add --transport http` CLI command, and `npx @modelcontextprotocol/inspector` quick-test command.
  - Added dedicated Zero-Install Hosted Remote MCP connection instructions (English & German) directly into `docs/RELEASE_NOTES.md` so every GitHub Release page highlights instant URL-based MCP access without local installation.
  - Updated `glama.json`, `server.json`, `packages/mcp-server/README.md`, `packages/cli/README.md`, `docs/COMPLETE_SYSTEM_HANDBOOK.md`, `skills/rack-architect/SKILL.md`, and `.agents/skills/rack-architect/SKILL.md` so MCP directories (`Glama`, `mcpservers.org`, `Awesome MCP Servers`, and official MCP registries) immediately surface the public Remote MCP URLs.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Prominente Darstellung des Zero-Install Hosted Remote-MCP-Endpunkts auf GitHub, Glama & in allen Dokumentationen (`README.md`, `glama.json`, `server.json`, `docs/RELEASE_NOTES.md`, `docs/COMPLETE_SYSTEM_HANDBOOK.md`, `packages/*/README.md`, `skills/rack-architect/SKILL.md`):**
  - Den live gehosteten **Zero-Install Remote-MCP-Server** (`https://rack-mcp.167.233.80.33.sslip.io/mcp` für `Streamable HTTP`, `/sse` für `SSE` sowie den Live-3D-Session-Viewer `/?session=<uuid>`) direkt oben in den Hero-Bereich und als **Option A** im `30-Second Quickstart` der `README.md` gesetzt — inklusive Endpunkt-Übersichtstabelle, Copy-Paste-`mcpServers`-JSON, 1-Zeilen-Befehl für `claude mcp add --transport http` und `npx @modelcontextprotocol/inspector`.
  - Eigene Remote-MCP-Schnellstart-Blöcke (Englisch & Deutsch) in `docs/RELEASE_NOTES.md` ergänzt sowie `glama.json`, `server.json`, `packages/mcp-server/README.md`, `packages/cli/README.md`, `docs/COMPLETE_SYSTEM_HANDBOOK.md` und beide `SKILL.md`-Dateien aktualisiert, damit Verzeichnisse wie **Glama**, **mcpservers.org** und **Awesome MCP Servers** sofort zeigen, dass der MCP-Server direkt per URL ohne Installation nutzbar ist.

## [0.6.5] - 2026-10-29

### Documentation, Automation & Multi-Agent Handover (🇬🇧 English)
- **Unified Multi-Agent Operational Rules, Zero-Egress DMZ Invariants & Zero-Downtime Auto-Deployment Protocol (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`):**
  - Added Section 10 to `AGENTS.md` codifying all production invariants for the Hosted Remote MCP instance (`https://rack-mcp.167.233.80.33.sslip.io`): strict compatibility with `read_only: true` (`EROFS`) in-memory execution, 100% self-contained assets under the Zero-Egress network DMZ (`br-rackmcp` + `Content-Security-Policy: default-src 'self'`), preservation of multi-tenant fair-share session limits and CSWSH/frame caps, and `server.json` version synchronization.
  - Added canonical `CLAUDE.md` and `GEMINI.md` agent entrypoint files linking directly to `AGENTS.md` (Sections 1–10), `ARCHITECTURE.md`, `docs/DESIGN_SYSTEM.md`, `docs/COMPLETE_SYSTEM_HANDBOOK.md`, and `skills/rack-architect/SKILL.md` so any AI coding agent (Antigravity, Claude Code, Gemini CLI, Cursor) immediately inherits all architectural, security, and release rules.
  - Documented the automated pull-based Zero-Downtime GitHub `main` auto-updater (`rack-mcp-autoupdate.timer` with Trivy `CRITICAL` CVE gate, automatic `:rollback` fallback, DMZ firewall self-healing, and public HTTPS `/health` verification).

### 🇩🇪 Zusammenfassung (Deutsch)
- **Multi-Agenten-Übergabedokumentation, Zero-Egress-DMZ-Invarianten & Zero-Downtime Auto-Update-Protokoll (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`):**
  - Abschnitt 10 in `AGENTS.md` ergänzt: dokumentiert verbindlich alle Produktions- und Sicherheits-Invarianten des gehosteten Remote-MCP-Servers (`https://rack-mcp.167.233.80.33.sslip.io`) — strikte `read_only: true`-Kompatibilität (100 % In-Memory im Remote-Modus), vollständige Eigenständigkeit aller Assets ohne externe Laufzeit-Requests in der Zero-Egress-DMZ (`br-rackmcp`), Erhalt aller Fair-Share-/CSWSH-/Schema-Schutzgrenzen sowie `server.json`-Synchronisation.
  - `CLAUDE.md` und `GEMINI.md` als zentrale Einstiegspunkte für alle KI-Coding-Agenten ergänzt, damit zukünftige Agenten automatisch sämtliche Architektur-, UI-, Sicherheits- und Release-Regeln aus `AGENTS.md` (Abschnitte 1–10) kennen.
  - Vollautomatischen Zero-Downtime Pull-Auto-Updater vom GitHub-`main`-Branch dokumentiert (`rack-mcp-autoupdate.timer` alle 15 Min. inkl. DMZ-Firewall-Selbstheilung, Trivy-`CRITICAL`-CVE-Gate, automatischem `:rollback`-Schutz und HTTPS-`/health`-Prüfung).

## [0.6.4] - 2026-10-29

### Security & Hardening (🇬🇧 English)
- **End-to-End Multi-Tenant Remote MCP, WebSocket, Schema & Container Security Hardening (`@rack-mcp/core-domain`, `@rack-mcp/hardware-catalog`, `@rack-mcp/mcp-server`, `Dockerfile`):**
  - **Fair-Share Multi-Tenant Session Isolation & Anti-Flood Protection (`remote-session-registry.ts`):** Added per-IP session ownership tracking (`maxSessionsPerIp = 12`), per-IP new-session rate limiting (`20 new sessions/min`), rightmost `X-Forwarded-For` proxy hop extraction (preventing left-prepending IP spoofing), bounded rate-limiter IP tracking (`maxTrackedIps = 10,000`), immediate session cleanup on `/sse` disconnect, and streaming `512 KB` JSON body limits (`413 Payload Too Large`) across both `POST /mcp` and `POST /messages`.
  - **WebSocket Frame Cap, CSWSH Origin Guard & Connection Limits (`sidecar-server.ts`):** Reduced `WebSocketServer` `maxPayload` from the `ws` `100 MB` default down to `256 KB` (`1009 Message Too Big`), disabled `perMessageDeflate` (preventing zip-bomb memory amplification), added Cross-Site WebSocket Hijacking (`CSWSH`) `Origin` verification (`403 Forbidden`), and enforced per-IP (`16`) and per-session (`8`) WebSocket connection caps plus Slowloris HTTP timeouts.
  - **Defensive HTTP Security Headers & Scoped CORS (`sidecar-server.ts`):** Added `Content-Security-Policy` (`default-src 'self'`, `frame-ancestors 'none'`, `object-src 'none'`), `Referrer-Policy: no-referrer` (preventing `?session=<uuid>` leakage via HTTP `Referer`), `X-Frame-Options: DENY`, `Permissions-Policy`, and `Cross-Origin-Opener-Policy: same-origin`, while scoping wildcard CORS (`*`) strictly to public MCP/discovery routes and restricting `/api/state` and `/api/export/*` to the authorized viewer origin.
  - **Algorithmic DoS Schema Bounds, URI Scheme Allowlist & Root-Owned Container Binaries (`core-domain`, `state-manager.ts`, `Dockerfile`):** Enforced strict upper bounds on rack dimensions (`u_height <= 60`), port expansion macros (`count <= 128`, `columns <= 64`, `rows <= 16`), external endpoint groups (`count <= 96`), and custom blueprints per session (`maxCustomBlueprints = 32`); restricted `printables_url` strictly to `http://` or `https://`; optimized per-session catalog initialization via `CatalogRegistry.clone()`; and locked `/app/packages` and `/app/node_modules` ownership to `root:root` inside the `USER node` runtime image.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Umfassendes Security-Hardening für Multi-Session Remote-MCP, WebSockets, Schemas & Docker-Runtime (`@rack-mcp/core-domain`, `@rack-mcp/hardware-catalog`, `@rack-mcp/mcp-server`, `Dockerfile`):**
  - **Fair-Share Mandanten-Schutz & Anti-Flooding (`remote-session-registry.ts`):** Pro-IP-Session-Limits (`maxSessionsPerIp = 12` & max. `20` neue Sessions/Min.) verhindern, dass ein einzelner Angreifer aktive Sessions anderer Nutzer verdrängen kann; sichere Auswertung des rechten `X-Forwarded-For`-Proxy-Hops gegen Header-Spoofing, sofortige Bereinigung geschlossener `/sse`-Streams sowie striktes `512 KB`-Body-Limit (`413 Payload Too Large`) auf `/mcp` und `/messages`.
  - **WebSocket-OOM-Schutz, CSWSH-Origin-Prüfung & Verbindungslimits (`sidecar-server.ts`):** WebSocket-`maxPayload` von `100 MB` (Standard in `ws`) auf `256 KB` gesenkt (`1009`), `perMessageDeflate` gegen Kompressions-Bomben deaktiviert, Cross-Site-WebSocket-Hijacking-Schutz (`Origin`-Prüfung -> `403 Forbidden`), Verbindungs-Limits pro IP (`16`) und Session (`8`) sowie HTTP-Slowloris-Timeouts ergänzt.
  - **HTTP-Security-Header & Scoped CORS (`sidecar-server.ts`):** Strikte `Content-Security-Policy`, `Referrer-Policy: no-referrer` (kein Leak von `?session=<uuid>` über `Referer`-Header), `X-Frame-Options: DENY`, `Permissions-Policy` und `Cross-Origin-Opener-Policy: same-origin` gesetzt; Wildcard-CORS (`*`) strikt auf öffentliche MCP-Routen begrenzt (`/api/state` und `/api/export/*` sind gegen fremde Origins geschützt).
  - **Algorithmische DoS-Grenzen, URI-Allowlist & `root:root`-Code-Schutz (`core-domain`, `state-manager.ts`, `Dockerfile`):** Obergrenzen gegen Speicher-/CPU-DoS in allen Zod-Schemas (`u_height <= 60`, `port_groups`, `external_endpoints`, max. `32` Custom-Blueprints pro Session), `http(s)://`-Pflicht für `printables_url` (blockiert `javascript:`-URIs), schneller `CatalogRegistry.clone()`-Start sowie unveränderliche `root:root`-Dateirechte für Programmcode im `USER node`-Container.

## [0.6.3] - 2026-10-29

### Fixed (🇬🇧 English)
- **Workspace Production Symlink Preservation in Docker (`Dockerfile`):**
  - Replaced root-only `pnpm prune --prod` with workspace-aware `pnpm install --prod --frozen-lockfile --ignore-scripts` plus a build-time CLI validation smoke check (`rack-mcp validate`), preserving `packages/*/node_modules/@rack-mcp/*` workspace symlinks while keeping **0 Critical and 0 High Trivy CVEs**.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Workspace-Symlinks im Produktions-Docker-Image (`Dockerfile`):**
  - `pnpm prune --prod` (das nur das Root-Manifest betrachtet) durch das Workspace-weite `pnpm install --prod --frozen-lockfile --ignore-scripts` inklusive Build-Zeit-Selbsttest (`rack-mcp validate`) ersetzt — alle `@rack-mcp/*`-Workspace-Links bleiben intakt bei weiterhin **0 Critical und 0 High Trivy-CVEs**.

## [0.6.2] - 2026-10-29

### Fixed & Hardening (🇬🇧 English)
- **Non-Interactive Docker Build Pruning & Sourcemap Cleanup (`Dockerfile`):**
  - Set `ENV CI=true` in the `builder` stage so `pnpm prune --prod --ignore-scripts` runs cleanly in headless non-TTY Docker builds without triggering `ERR_PNPM_ABORTED_REMOVE_MODULES_DIR_NO_TTY`.
  - Explicitly stripped any residual `*esbuild*` virtual-store directories and `packages/web-viewer/dist/assets/*.map` sourcemaps prior to copying into `runner`.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Headless Docker-Build-Fix & Sourcemap-Bereinigung (`Dockerfile`):**
  - `ENV CI=true` im `builder`-Stage gesetzt, damit `pnpm prune --prod --ignore-scripts` auch in nicht-interaktiven Docker-Builds ohne TTY (`ERR_PNPM_ABORTED_REMOVE_MODULES_DIR_NO_TTY`) sauber durchläuft, und `.map`-Sourcemaps sowie etwaige `*esbuild*`-Reste vor dem Kopieren in `runner` entfernt.

## [0.6.1] - 2026-10-29

### Security & Hardening (🇬🇧 English)
- **Zero-CVE Production Docker Image Hardening (`Dockerfile`):**
  - Added `pnpm prune --prod --ignore-scripts` in the `builder` stage before copying `/app/node_modules` into `runner`, removing build-only devDependencies (`@esbuild/linux-x64/bin/esbuild`, `vite`, `vitest`, `typescript`) from the runtime image (~350 MB smaller footprint and `0` Go stdlib CVEs).
  - Removed unused global package manager CLIs (`/usr/local/lib/node_modules/npm`, `npm`, `npx`, `corepack`, `/opt/yarn-*`) from the `node:22-alpine` runtime stage, achieving **0 Critical and 0 High CVEs** under Trivy container scanning.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Zero-CVE Docker-Runtime-Härtung (`Dockerfile`):**
  - `pnpm prune --prod --ignore-scripts` entfernt reine Build-Abhängigkeiten (`esbuild`, `vite`, `vitest`, `typescript`) vor dem Kopieren in das Produktions-Image (~350 MB schlankeres Image) und löscht ungenutzte globale Paketmanager (`npm`, `npx`, `yarn`) im `runner`-Stage — das Produktions-Image erreicht damit **0 Critical und 0 High CVEs** im Trivy-Sicherheits-Scan.

## [0.6.0] - 2026-10-29

### Added & Improved (🇬🇧 English)
- **Hosted Multi-Session Remote MCP Server (`Streamable HTTP` & `SSE`), Isolated Live 3D Session Viewer (`/?session=<uuid>`), Zero-Disk URL Exports & Production Security Hardening (`@rack-mcp/mcp-server`, `@rack-mcp/web-viewer`, `@rack-mcp/cli`, `Dockerfile`):**
  - **Multi-Tenant Remote MCP Transport (`remote-session-registry.ts`, `sidecar-server.ts`, `cli/src/index.ts`):** Added `--remote-mcp` (`RACK_MCP_REMOTE=1`) and `--public-url` (`RACK_MCP_PUBLIC_URL`) supporting both **MCP Streamable HTTP** (`POST / GET / DELETE /mcp` via `StreamableHTTPServerTransport`) and **Legacy HTTP+SSE** (`GET /sse` + `POST /messages` via `SSEServerTransport`), plus `/.well-known/mcp.json` discovery metadata.
  - **Strict Per-Session Isolation & Live 3D WebSocket Binding (`/?session=<uuid>`):** Each remote MCP connection allocates an isolated in-memory `ProjectStateManager` (bounded by `maxSessions = 200`, `2h` idle TTL sweep, and `512 KB` request body cap) and returns a dedicated `live_viewer_url` (`https://<host>/?session=<uuid>`). Opening that link binds `/api/state?session=<uuid>` and `wss://<host>/ws?session=<uuid>` strictly to that session for real-time bidirectional 3D/2D collaboration, while visiting the root URL `/` without `?session=` safely opens in browser-only `standalone-demo` mode.
  - **Zero-Disk Remote Deliverable Streaming (`tool-handlers.ts`, `mcp-tools.ts`, `sidecar-server.ts`):** In hosted remote mode, `export_deliverables` never writes arbitrary paths onto the server filesystem; instead, it returns direct HTTPS download URLs (`/api/export/elevation.svg`, `/api/export/wiring.svg`, `/api/export/bom.md`, `/api/export/scene.glb`, `/api/export/rack.yaml`, and `/api/export/printable/<carrier>.stl`/`.scad`) generated deterministically in memory.
  - **Bandwidth, Rate-Limit & Container Hardening (`Dockerfile`, `sidecar-server.ts`):** Added sliding-window per-IP rate limiting (`240 req/min` behind trusted reverse proxies), startup pre-computed `gzip` static bundle compression with `Cache-Control: public, max-age=31536000, immutable` on `/assets/*` (omitting `.map` sourcemaps from production RAM/traffic), and hardened the multi-stage `node:22-alpine` `Dockerfile` (`apk upgrade --no-cache`, `emSign` CA purge, non-root `USER node`, and native `/health` `HEALTHCHECK`).

### 🇩🇪 Zusammenfassung (Deutsch)
- **Gehosteter Multi-Session Remote-MCP-Server (`Streamable HTTP` & `SSE`), isolierter Live-3D-Session-Viewer (`/?session=<uuid>`), URL-basierte Exporte & Produktions-Härtung (`@rack-mcp/mcp-server`, `@rack-mcp/web-viewer`, `@rack-mcp/cli`, `Dockerfile`):**
  - **Multi-Session Remote-MCP ohne lokale Installation (`--remote-mcp` / `POST /mcp` & `GET /sse`):** Beliebige MCP-Clients (Claude, Cursor, VS Code, Windsurf, Antigravity) können sich ab sofort direkt per HTTPS-URL (`https://rack-mcp.167.233.80.33.sslip.io/mcp`) verbinden — ganz ohne lokales Node.js oder Docker.
  - **Strikte Mandanten-Trennung & eigener Live-3D-Viewer-Link (`/?session=<uuid>`):** Jede MCP-Verbindung erhält eine komplett isolierte In-Memory-Session (`maxSessions = 200`, automatische `2h`-TTL-Bereinigung) inklusive eigenem Live-3D-Link `https://<domain>/?session=<uuid>` (Echtzeit-Synchronisation über `wss://`), während Besucher der Hauptseite `/` ohne Session-Parameter sicher im lokalen Browser-Demo-Modus arbeiten.
  - **Sichere Download-URLs statt Server-Dateizugriff (`export_deliverables`):** Im Remote-Modus schreibt `export_deliverables` keine Dateien auf die Server-Festplatte, sondern liefert direkte HTTPS-Download-Links für `elevation.svg`, `wiring-schematic.svg`, `BOM.md`, `rack-scene.glb`, `rack.yaml` sowie alle wasserdichten `.stl`- und `.scad`-3D-Druckteile.
  - **Traffic-, Rate-Limit- & Container-Härtung:** Integriertes Sliding-Window-IP-Rate-Limiting (`240 Req/Min`), vorab komprimierte `gzip`-Assets mit `1 Jahr` Browser-Caching (`immutable`), Ausschluss der `.map`-Sourcemaps sowie gehärtetes Non-Root-Alpine-Image (`USER node`, `apk upgrade`, `emSign`-CA-Bereinigung & `HEALTHCHECK`).

## [0.5.0] - 2026-10-29

### Added & Improved (🇬🇧 English)
- **Live Rack Preset Switcher (`10"` · `19"` · `6"` · `Empty`), Shareable Zero-Backend Rack URLs (`#rack=v1...`), Interactive 3D-Print Cover-Panel Configurator & Direct 2-Click 3D Port Patching (`@rack-mcp/web-viewer`, `@rack-mcp/exporters`):**
  - **1-Click Live Rack Preset Switcher (`standalone-presets.ts`, `TopNavBar.tsx`, `useRackState.ts`):** Added an instant preset selector in the top studio navigation bar (`10" Homelab (8U · Proxmox + UniFi)`, `19" Enterprise HA (12U · FortiGate + 24p PoE++)` with `34` routed cables & `16` external drops, `6" DeskMate Micro-Lab (6U · Pi 5 + OpenWrt)` with `10` routed cables & `2` external drops, `Empty 10" Mini-Rack`, and `Empty 19" Server Rack`), allowing zero-install exploration of all three EIA-310 rack standards directly in the browser.
  - **Zero-Backend Shareable Rack Links (`rack-url-codec.ts`, `TopNavBar.tsx`):** Added deterministic URL-safe Base64 encoding/decoding (`#rack=v1.<base64url>`) validated via `RackProjectSchema.safeParse(...)`, automatic boot & `hashchange` hydration, and a **`Share`** button in `TopNavBar` that updates the browser hash and copies the shareable rack URL to the clipboard with `"Copied!"` confirmation.
  - **Interactive 3D-Print Slot Cover-Panel Configurator (`openscad-carrier.ts`, `standalone-homelab.ts`, `BomAndExportsView.tsx`):** Added Section **2.1 Custom 3D-Print Slot Cover-Panel Configurator** supporting **Rack Standard** (`10inch` / `19inch` / `6inch`), **Slot Height** (`0.5U` / `1U` / `2U` / `3U`), **Surface Pattern** (`lines` / `hex` / `ribs` / `vented-slots` through-cut / `solid`), and **Optional Engraved Front Text** (up to 14 uppercase characters `[A-Z0-9 -._/]`, properly X-mirrored on the `z = 0` build-plate face so face-down zero-support prints read Left-to-Right when mounted), complete with a live inline 2D CAD SVG preview and 1-click `.SCAD` + 100% watertight 2-manifold `.STL` downloads.
  - **Direct 2-Click 3D Port-to-Port Cable Patching (`PortMesh3D.tsx`, `MountedDevice3D.tsx`, `RackSceneCanvas.tsx`, `useRackState.ts`):** Clicking any free 3D port highlights it in emerald (`#10B981`) and opens a floating top-center CAD patching banner (`Esc` or `Cancel` to abort); clicking a second free 3D port automatically infers the matching `CableType` (`cat6a`, `sfp-plus-dac`, `power-c13-c14`, `power-schuko-c13`, `power-usb-c`, `power-dc-5525`, `rj45-serial-rollover`) and routes the 3D spline cable immediately.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Live-Preset-Switcher (`10"` · `19"` · `6"` · `Leer`), teilbare Rack-URLs ohne Backend (`#rack=v1...`), interaktiver 3D-Druck-Cover-Panel-Konfigurator & direktes 2-Klick-3D-Port-Patching (`@rack-mcp/web-viewer`, `@rack-mcp/exporters`):**
  - **1-Klick-Rack-Preset-Switcher in der Top-Navigation (`TopNavBar.tsx`, `standalone-presets.ts`):** Live-Umschaltung im Browser zwischen dem **8U 10-Zoll Proxmox & UniFi Homelab**, dem **12U 19-Zoll Enterprise HA-Rack** (`34` Kabel, `16` externe Zuleitungen, geschlossenes `1U`-Cover-Panel auf `U7 Front`), dem **6U 6-Zoll DeskMate Micro-Lab** (`10` Kabel, `2` externe Zuleitungen) sowie **leeren 10"- und 19"-Racks** zum sofortigen Selbstbauen.
  - **Teilbare Rack-Links per URL-Hash (`#rack=v1.<base64url>`):** Neuer **`Share`**-Button in der oberen Leiste kodiert das aktuelle Rack-Setup deterministisch in die URL (validiert gegen `RackProjectSchema`), kopiert den Link in die Zwischenablage (`Copied!`) und lädt geteilte Links beim Öffnen automatisch ohne Server/Datenbank.
  - **Interaktiver 3D-Druck Cover-Panel-Konfigurator (`0.5U`–`3U`, 5 Muster + eigene Front-Gravur):** Neuer Konfigurator im Tab **`BOM & 3D-Print`** (*2.1 Custom 3D-Print Slot Cover-Panel Configurator*) für **10" / 19" / 6"**, Höhen **`0.5U` / `1U` / `2U` / `3U`**, Muster (**Lines**, **Hex-Grid**, **Tech-Ribs**, luftdurchlässige **Vented Airflow Slots** oder **Solid**) sowie **eigenen eingravierten Front-Text** (z. B. `HOMELAB-01` oder `PROXMOX`, auf der `z = 0`-Druckbettseite korrekt X-gespiegelt für stützfreien Face-Down-Druck) — inklusive Live-2D-CAD-Vorschau und 1-Klick-Download als `.SCAD` und 100 % wasserdichte 2-Manifold-`.STL`.
  - **Direktes 2-Klick-Kabel-Patchen an den 3D-Ports (`PortMesh3D.tsx`, `RackSceneCanvas.tsx`):** Ein Klick auf einen freien 3D-Port markiert ihn smaragdgrün und zeigt ein kompaktes CAD-Patch-Banner (`Esc` zum Abbrechen); ein zweiter Klick auf den Ziel-Port erkennt automatisch den passenden Kabeltyp und verlegt das 3D-Kabel sofort.

## [0.4.12] - 2026-10-28

### Added & Improved (🇬🇧 English)
- **3D-Printable Designer Slot Cover Panels (`1U` & `2U` • `Lines` / `Hex` / `Tech-Ribs`), Closed `U2 Front` Slot Above UPS & Watertight `.SCAD`/`.STL` Generators (`@rack-mcp/hardware-catalog`, `@rack-mcp/exporters`, `@rack-mcp/web-viewer`):**
  - **7 New 3D-Printable Designer Slot Cover Panels Added to Hardware Catalog (`60` $\rightarrow$ `67` Blueprints):** Added closed, zero-cable-passthrough 3D-printable blanking cover panels across `1U` and `2U` slot sizes, surface relief patterns (`lines` = Horizontal Precision Lines, `hex` = Blind Hexagonal Honeycomb Relief, `ribs` = Vertical Tech-Ribs), and rack standards (`10inch`, `19inch`, `6inch`):
    1. `3dprint-10inch-cover-panel-lines-1u` (`1U`, `45 g`, Horizontal Precision Lines)
    2. `3dprint-10inch-cover-panel-hex-1u` (`1U`, `42 g`, Blind Hexagonal Honeycomb Relief)
    3. `3dprint-10inch-cover-panel-lines-2u` (`2U`, `85 g`, 6 Horizontal Precision Lines)
    4. `3dprint-10inch-cover-panel-ribs-2u` (`2U`, `88 g`, Vertical Tech-Ribs, `#E5E7EB`)
    5. `3dprint-19inch-cover-panel-lines-1u` (`1U`, `85 g`, 19-Inch Horizontal Precision Lines)
    6. `3dprint-19inch-cover-panel-hex-2u` (`2U`, `160 g`, 19-Inch Hexagonal Honeycomb Relief)
    7. `3dprint-6inch-cover-panel-lines-1u` (`1U`, `28 g`, 6-Inch Horizontal Precision Lines)
  - **Closed Open Slot on `U2 Front` Above the UPS (`reference-homelab.ts`, `standalone-homelab.ts`, `examples/10inch-homelab/rack.yaml`):** Mounted `cover-u2` (`3dprint-10inch-cover-panel-lines-1u`, `depth_mm: 8.0 mm`) on `U2 Front` directly above `ups-u1` (`U1 Front`) while `pdu-u2-rear` (`depth_mm: 55.0 mm`) remains on `U2 Rear` (`177 mm` internal Z clearance, `0` collisions, `19` total mounted devices), closing the front of `U2` with a clean patterned faceplate.
  - **3D WebGL, 2D CAD Elevation SVG & `.glb` Surface Pattern Rendering (`MountedDevice3D.tsx`, `elevation-svg.ts`, `glb-exporter.ts`):** Rendered recessed decorative bezels and 3D relief patterns (`lines`, `hex`, `ribs`) on `blank-panel` devices in the 3D viewer, 2D CAD elevation drawing, and binary glTF 2.0 exports (`rack-scene.glb`).
  - **Parametric OpenSCAD (`.scad`) & 100% Watertight 2-Manifold `.stl` Cover Panel Generators + Browser Download Hub (`openscad-carrier.ts`, `BomAndExportsView.tsx`):** Upgraded the `.scad` and `.stl` generators to produce closed `4.2 mm` faceplates with `1.4 mm` blind decorative pattern grooves on the front (`2.8 mm` solid backing wall, zero through-holes) plus rear perimeter stiffening ribs (`Z = 4.2..8.0 mm`), pre-generated all 4 10-inch `.scad`/`.stl` cover panels into `examples/10inch-homelab/`, and added Section **2.1 3D-Printable Slot Cover Panels Library** in the `BOM & 3D-Print Hub` tab.

### 🇩🇪 Zusammenfassung (Deutsch)
- **3D-druckbare Designer-Cover-Panels (`1U` & `2U` • `Linien` / `Waben` / `Tech-Rippen`), geschlossener `U2 Front`-Slot über der USV & 2-Manifold `.SCAD`/`.STL`-Dateien (`@rack-mcp/hardware-catalog`, `@rack-mcp/exporters`, `@rack-mcp/web-viewer`):**
  - **7 neue 3D-druckbare Cover-Panels im Hardware-Katalog (`60` $\rightarrow$ `67` Blueprints):** Komplett geschlossene Frontblenden ohne Kabeldurchlass für `1U`- und `2U`-Slots mit verschiedenen Oberflächen-Mustern (**horizontale Präzisions-Linien**, **Hexagon-Wabenrelief**, **vertikale Tech-Rippen**) für `10inch`-, `19inch`- und `6inch`-Racks.
  - **Offener Slot auf `U2 Front` über der USV geschlossen (`cover-u2`):** Auf `U2 Front` (direkt über der USV auf `U1`, wo hinten auf `U2 Rear` die Steckdosenleiste sitzt) ist nun standardmäßig das `1U` Designer-Cover-Panel `3dprint-10inch-cover-panel-lines-1u` (`8 mm` Tiefe, `177 mm` Freiraum zur hinteren PDU, `0` Kollisionen) montiert, sodass die Vorderseite von `U2` sauber mit einem feinen Linien-Relief geschlossen ist.
  - **Parametrischer `.scad`- & wasserdichter `.stl`-Generator + direkter Download für alle Muster & Größen:** Alle 4 10-Zoll-Cover-Panel-Varianten (`1U Lines`, `1U Hex`, `2U Lines`, `2U Tech-Ribs`) liegen als druckfertige `.scad`- und `.stl`-Dateien unter `examples/10inch-homelab/` und können zudem im Tab **`BOM & 3D-Print Hub`** unter **2.1 3D-Printable Slot Cover Panels Library** mit 1 Klick heruntergeladen werden.

## [0.4.11] - 2026-10-28

### Added & Improved (🇬🇧 English)
- **Top-Rear External ISP WAN & PoE Building Cable Drops in the GitHub Pages Demo, 3D Roof Conduit Collar & 2D/3D/GLB Exporters (`@rack-mcp/web-viewer`, `@rack-mcp/exporters`):**
  - **4 External Building & ISP Drops (`external_endpoints`) in the 8U 10-Inch Homelab Reference Scene & Live GitHub Pages Demo (`standalone-homelab.ts`, `reference-homelab.ts`, `examples/10inch-homelab/rack.yaml`):** Added 4 overhead external cable drops (`entry_position: 'top-rear'`) terminating onto the rear of the 12-port patch panel (`patch-u7:p6..p9`) and patched on the front to the gateway and PoE++ switch (`22` total cables, `33.5W / 196W` active PoE load):
    1. `ext-isp-wan` (**ISP Glasfaser-ONT 2.5G WAN-Uplink**, `category: 'isp-wan-uplink'`, `#EC4899`) $\rightarrow$ `patch-u7:p6` (rear) $\rightarrow$ front patch cable `patch-front-p6-wan` to `ks-u3-wan:coupler` (front) $\rightarrow$ `ucg-max:wan` (rear).
    2. `ext-ap-eg` (**UniFi U7-Pro Wi-Fi 7 Ceiling AP**, `category: 'wifi-ap'`, `21W` PoE+, `2.5gbe`, `#0EA5E9`) $\rightarrow$ `patch-u7:p7` (rear) $\rightarrow$ front patch cable `patch-front-p7-sw7` to `sw-u8:eth7` (2.5G PoE++).
    3. `ext-cam-einfahrt` (**4K PoE+ Surveillance Camera Driveway / Entrance**, `category: 'poe-camera'`, `12.5W` PoE+, `1gbe`, `#F59E0B`) $\rightarrow$ `patch-u7:p8` (rear) $\rightarrow$ front patch cable `patch-front-p8-sw8` to `sw-u8:eth8` (2.5G PoE++).
    4. `ext-office-lan` (**Home-Office 2.5G Workstation Wall Outlet**, `category: 'workstation-dock'`, `0W`, `2.5gbe`, `#14B8A6`) $\rightarrow$ `patch-u7:p9` (rear) $\rightarrow$ front patch cable `patch-front-p9-sw9` to `sw-u8:eth9` (10G/2.5G RJ45).
  - **3D Overhead Roof Cable Entry Conduit & Vertical Drop Splines (`RackSceneCanvas.tsx`, `glb-exporter.ts`):** Anchored the `top-rear` cable entry conduit collar at the top-rear roof plane of the rack (`collarY = totalHeightMm + 3.0 mm`) with external drop splines entering vertically from above the rack roof (`Y = totalHeightMm + 30.0 mm`) down through the roof gland to any patch panel U height (`U7` in the 10-inch homelab) in both the interactive 3D WebGL viewport and exported binary glTF 2.0 (`rack-scene.glb`).
  - **2D Rear Elevation & Side-Profile Cutaway External Drop Rendering (`elevation-svg.ts`, `standalone-homelab.ts`):** Rendered the `TOP-REAR ISP / BUILDING CONDUIT` collar and dashed external drop paths (`data-layer="external-building-drops"`) in both the Rear Elevation and Side-Profile Depth Cutaway views, and added a dedicated pink `ISP WAN` badge in `InspectorSidebar.tsx`.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Externe Zuführungskabel von oben (ISP-Glasfaser-WAN, PoE+ Überwachungskamera, PoE+ Wi-Fi 7 AP & 2.5G Büro-LAN) in der GitHub-Pages-Demo, im 3D-Dacheinlass & in allen 2D/3D-Exportern (`@rack-mcp/web-viewer`, `@rack-mcp/exporters`):**
  - **4 externe Gebäude- & Provider-Leitungen (`external_endpoints`, `top-rear`) im 8U 10-Zoll-Homelab & in der GitHub-Demo:**
    1. `ext-isp-wan` (**ISP Glasfaser-ONT 2.5G WAN-Uplink**, `#EC4899`) von oben auf `patch-u7:p6` (hinten) und vorne über `patch-front-p6-wan` auf den `WAN-ISP`-Keystone (`ks-u3-wan` auf U3 $\rightarrow$ `ucg-max:wan`).
    2. `ext-ap-eg` (**UniFi U7-Pro Wi-Fi 7 Decken-AP**, `21W` PoE+, `#0EA5E9`) von oben auf `patch-u7:p7` (hinten) und vorne auf `sw-u8:eth7` (PoE++).
    3. `ext-cam-einfahrt` (**4K PoE+ Überwachungskamera Einfahrt & Haustür**, `12.5W` PoE+, `#F59E0B`) von oben auf `patch-u7:p8` (hinten) und vorne auf `sw-u8:eth8` (PoE++).
    4. `ext-office-lan` (**Home-Office 2.5G Workstation-Dose**, `#14B8A6`) von oben auf `patch-u7:p9` (hinten) und vorne auf `sw-u8:eth9` (10G/2.5G).
  - **Sichtbarer 3D-Kabeleinlass von oben am Rack-Dach (`RackSceneCanvas.tsx`, `glb-exporter.ts`) sowie im 2D-CAD-Schnitt (`elevation.svg`):** Der obere Kabelkanal-Einlass sitzt nun direkt auf dem hinteren Rack-Dach (`Y = totalHeightMm + 3 mm`), sodass die externen Kabel im 3D-Viewer, in der `.glb`-Datei sowie in der 2D-Rückansicht und im 2D-Seitenschnitt sichtbar von oben ins Rack geführt werden und in der rechten Sidebar (`🏠 Haus- & Raum-Verkabelung`) inkl. `33.5W` PoE-Budget erscheinen.

## [0.4.10] - 2026-10-28

### Added & Improved (🇬🇧 English)
- **TDQS (Tool Definition Quality Score) Tier-A Overhaul Across All 12 MCP Tools, Documented `outputSchema` Contracts & Server Instructions (`@rack-mcp/core-domain`, `@rack-mcp/mcp-server`):**
  - **Upgraded All 12 Tool Definitions in `MCP_TOOL_DEFINITIONS` (`mcp-tools.ts`) to TDQS Tier A across All 6 Rubric Dimensions:** Rewrote tool descriptions to explicitly cover **Purpose Clarity** (specific verb + resource + sibling differentiation), **Usage Guidelines** (explicit when-to-use, preconditions, and named alternative tools), **Behavioral Transparency** (exact state/filesystem overwrite semantics, undo-stack behavior, and non-throwing `status: 'INVALID'` error handling), and **Parameter Semantics** (mutually exclusive modes, alias precedence, and filter combination rules) — specifically resolving the previous Glama TDQS ratings on `init_rack` (was Tier C `2.9`), `search_catalog` (was Tier B `3.2`), `validate_rack` (was Tier B `3.3`), and `export_deliverables` (was Tier B `3.3`).
  - **Documented `outputSchema` & `structuredContent` for Every Tool (`mcp-tools.ts`, `server.ts`):** Added fully described Zod output schemas (`SearchCatalogOutputSchema` through `UndoRedoOutputSchema`) and wired `outputSchema` + `structuredContent` into `McpServer.registerTool(...)` so MCP clients and TDQS evaluators receive 100% documented return schemas alongside 100% recursive input parameter description coverage.
  - **Complete MCP Behavioral Annotations & Meaningful Tool Titles:** Declared `title`, `readOnlyHint`, `destructiveHint`, `idempotentHint`, and `openWorldHint` on all 12 tools plus server-level `instructions` (`RACK_MCP_SERVER_INSTRUCTIONS`) on `McpServer`.
  - **Hardened `disconnect_cables` Input & Carrier Cascade Semantics (`tool-handlers.ts`):** Calling `disconnect_cables` with neither `cable_ids` nor `instance_id` now safely returns `status: 'INVALID'` with remediation guidance without mutating state, and supplying a parent `modular-carrier` `instance_id` also disconnects cables attached to its child sub-modules.

### 🇩🇪 Zusammenfassung (Deutsch)
- **TDQS (Tool Definition Quality Score) Tier-A-Upgrade für alle 12 MCP-Tools, dokumentierte `outputSchema`-Definitionen & Server-Instructions (`@rack-mcp/core-domain`, `@rack-mcp/mcp-server`):**
  - **Alle 12 MCP-Tools auf TDQS Tier A optimiert (`mcp-tools.ts`):** Vollständige Überarbeitung der Tool-Beschreibungen nach den 6 Glama-TDQS-Dimensionen (*Purpose Clarity*, *Usage Guidelines*, *Behavioral Transparency*, *Parameter Semantics*, *Conciseness* und *Contextual Completeness*) — behebt gezielt die bisherigen Abzüge bei `init_rack` (vorher C / `2.9`), `search_catalog` (vorher B / `3.2`), `validate_rack` (vorher B / `3.3`) und `export_deliverables` (vorher B / `3.3`) sowie bei allen übrigen Tools.
  - **Dokumentierte `outputSchema`-Verträge & `structuredContent` für alle 12 Tools:** Jedes Tool veröffentlicht nun ein vollständig beschriebenes JSON-Output-Schema (`status`, `summary`, `data`, `issues`) in `tools/list` und liefert validiertes `structuredContent` bei `tools/call`.
  - **Vollständige MCP-Annotationen, Tool-Titel & Server-Instructions:** Alle 12 Tools deklarieren `title`, `readOnlyHint`, `destructiveHint`, `idempotentHint` und `openWorldHint`; zudem veröffentlicht der MCP-Server `RACK_MCP_SERVER_INSTRUCTIONS`.

## [0.4.9] - 2026-10-28

### Added & Improved (🇬🇧 English)
- **30 New Hardware Blueprints Across 10-Inch, 19-Inch & 6-Inch Racks — Doubling the Validated Catalog to 60 Blueprints (`@rack-mcp/hardware-catalog`, `@rack-mcp/web-viewer`, `@rack-mcp/exporters`):**
  - **12 New 10-Inch Rackmount & Sub-Module Blueprints:** Added `ubiquiti-usw-ultra-60w` (`USW-Ultra-60W` 8-Port PoE+ Switch), `ubiquiti-ucg-fiber` (`UCG-Fiber` 10G SFP+ + 2.5G PoE+ Cloud Gateway), `mikrotik-crs309-1g-8s-plus-in` (8× 10G SFP+ Switch), `qnap-ts-433-10inch-3u` (4-Bay 2.5GbE ARM NAS on 10-Inch 3U Tray), `brennenstuhl-10inch-pdu-6way-iec-c13` (6-Way IEC-C13 Alu-Line Rack PDU), `netgear-gs108pp-10inch-poe-plus` (8-Port Gigabit PoE+ `123W` Switch), `3dprint-10inch-intel-nuc-plus-3keystone` (10" 1U Carrier for 4×4" Intel/ASUS NUC + 3× Keystone), `3dprint-10inch-sbc-pikvm-carrier-1u` (10" 1U Carrier for ZimaBoard + PiKVM v4 Mini + 2× Keystone), `hp-elitedesk-800-g6-mini` (1L Proxmox Mini-PC), `intel-nuc-13-pro-slim` (`NUC13ANKi7` Dual 2.5GbE NUC), `zimaboard-832-2-5g-router-nas` (Dual 2.5GbE Single-Board Server), and `pikvm-v4-mini-ip-kvm` (Out-of-Band IP-KVM over PoE).
  - **12 New 19-Inch Enterprise & Homelab Blueprints:** Added `fortinet-fortigate-200f-ngfw-1u` (HA Dual-PSU 10G SFP+ Enterprise NGFW), `apc-smart-ups-li-ion-short-depth-2u` (`SCL1000RMI2UC` 302 mm Short-Depth Li-Ion UPS), `3dprint-19inch-dual-minipc-poe-carrier-1u` (19" 1U Dual Mini-PC + 4× Keystone Carrier), `ubiquiti-udm-se` (`UDM-SE` with 180W PoE+ switch), `ubiquiti-unvr-4bay-1u` (4-Bay 1U 10G SFP+ Protect NVR), `ubiquiti-usw-pro-max-16-poe-rack-1u` (16-Port 2.5G PoE++ + 10G SFP+ with 19" 1U Rackmount Kit), `mikrotik-crs326-24g-2s-plus-rm` (24× GbE + 2× 10G SFP+ Switch), `mikrotik-ccr2004-16g-2s-plus` (Dual-PSU Cloud Core Router), `synology-rs1221-plus-2u` (8-Bay 2U Short-Depth RackStation NAS), `brennenstuhl-19inch-pdu-8way-schuko-1u` (8-Way Schuko 19" PDU), `generic-19inch-shelf-1u` (19" 1U Heavy-Duty Vented Cantilever Shelf), and `generic-19inch-blank-panel-1u` (19" 1U Flanged Steel Blanking Panel).
  - **6 New 6-Inch Micro-Rack Blueprints & Reference Project (`examples/6inch-microlab/`):** Added `ubiquiti-usw-flex-mini-6inch` (`USW-Flex-Mini` 5-Port Switch in 6" PETG cradle), `gl-inet-mt3000-beryl-ax-6inch` (`GL-MT3000` Wi-Fi 6 2.5G Router in 6" PETG cradle), `generic-6inch-patch-panel-6port` (6-Port Cat6A Micro Patch Panel), `generic-6inch-usb-pd-pdu-4port` (200W 4× USB-C PD + 12V DC GaN Power Strip with OLED), `generic-6inch-brush-panel-1u` (6" 1U Brush Strip Panel), `3dprint-6inch-rpi5-plus-keystone-carrier-1u` (6" 1U Carrier for Raspberry Pi 5 + 2× Keystone), and the complete [`examples/6inch-microlab/rack.yaml`](file:///home/alexb/projects/rack-designer/examples/6inch-microlab/rack.yaml) reference project.
  - **3D & 2D Visual Detail Upgrades (`MountedDevice3D.tsx`, `elevation-svg.ts`, `standalone-homelab.ts`):** Added procedural 3D and 2D CAD rendering for multi-bay hot-swap NAS/NVR drive sleds (`2`, `4`, `7`, and `8` drive bays with release latches and drive status LEDs), open L-shaped ventilated cantilever shelves (`10"` and `19"`), and `6"`/`10"` matte-black PETG adapter cradles for compact desktop gateways and switches.

### 🇩🇪 Zusammenfassung (Deutsch)
- **30 neue Hardware-Blueprints für 10-Zoll-, 19-Zoll- & 6-Zoll-Racks — Verdopplung des validierten Katalogs auf 60 Teile (`@rack-mcp/hardware-catalog`, `@rack-mcp/web-viewer`, `@rack-mcp/exporters`):**
  - **12 neue 10-Zoll-Rack- & Sub-Modul-Teile:** `ubiquiti-usw-ultra-60w`, `ubiquiti-ucg-fiber`, `mikrotik-crs309-1g-8s-plus-in`, `qnap-ts-433-10inch-3u` (4-Bay 3U NAS), `brennenstuhl-10inch-pdu-6way-iec-c13`, `netgear-gs108pp-10inch-poe-plus`, `3dprint-10inch-intel-nuc-plus-3keystone`, `3dprint-10inch-sbc-pikvm-carrier-1u`, `hp-elitedesk-800-g6-mini`, `intel-nuc-13-pro-slim`, `zimaboard-832-2-5g-router-nas` und `pikvm-v4-mini-ip-kvm`.
  - **12 neue 19-Zoll-Enterprise- & Homelab-Teile:** `fortinet-fortigate-200f-ngfw-1u`, `apc-smart-ups-li-ion-short-depth-2u`, `3dprint-19inch-dual-minipc-poe-carrier-1u`, `ubiquiti-udm-se`, `ubiquiti-unvr-4bay-1u`, `ubiquiti-usw-pro-max-16-poe-rack-1u`, `mikrotik-crs326-24g-2s-plus-rm`, `mikrotik-ccr2004-16g-2s-plus`, `synology-rs1221-plus-2u` (8-Bay 2U Short-Depth NAS), `brennenstuhl-19inch-pdu-8way-schuko-1u`, `generic-19inch-shelf-1u` und `generic-19inch-blank-panel-1u`.
  - **6 neue 6-Zoll-Micro-Rack-Teile & Referenzprojekt (`examples/6inch-microlab/`):** `ubiquiti-usw-flex-mini-6inch`, `gl-inet-mt3000-beryl-ax-6inch`, `generic-6inch-patch-panel-6port`, `generic-6inch-usb-pd-pdu-4port` (200W USB-C PD GaN-Leiste mit OLED), `generic-6inch-brush-panel-1u` und `3dprint-6inch-rpi5-plus-keystone-carrier-1u`.
  - **Erweiterte 3D- & 2D-CAD-Darstellung:** Detaillierte Hot-Swap-Laufwerksschächte (`2`, `4`, `7` und `8` Bays mit Entriegelungsgriffen und Status-LEDs), offene L-förmige gelochte Fachböden (`shelf`) sowie passgenaue 3D-Druck-Aufnahmeschalen für kompakte Desktop-Switches und Gateways.

## [0.4.8] - 2026-10-28

### Added & Improved (🇬🇧 English)
- **Shortest-Direct Monotonic 3D Cable Routing by Default & Optional Side-Duct Overrides (`@rack-mcp/core-domain`, `skills/rack-architect/SKILL.md`):**
  - Refactored `routeSingleCable` in [`catmull-rom-router.ts`](file:///home/alexb/projects/rack-designer/packages/core-domain/src/routing/catmull-rom-router.ts) so `same-face-duct` (`Case B`) and `cross-face-portal` (`Case C`) default to **Shortest-Direct Monotonic Orthogonal L-Bend / 1-Step Routing** (`routing_mode: 'shortest-direct'`) instead of forcing every multi-U cable all the way out to the extreme left/right rack side walls and back.
  - **20%–55% Shorter Cable Paths & Lower BOM Costs:** Eliminated horizontal zig-zags (`Right -> Up -> Far-Left -> Up -> Right`) across rear and front plenums (e.g., `trunk-ucg-lan1-to-patch1` dropped from `810.2 mm` to `444.6 mm`; `pwr-pdu-to-ucg` dropped from `523.4 mm` to `261.7 mm`; `cross-sw6-to-ucg-lan2` dropped from `836.4 mm` to `618.5 mm`) while preserving **100% collision-free 3D centerline separation (`>= 6.50 mm` across all 34 cables in `19inch-enterprise` and `>= 7.38 mm` across all 18 cables in `10inch-homelab`)**.
  - **Direct Rear PDU Over-Edge Entry:** Rear PDU cables (`p1.z >= rail_depth_mm - 5 mm`) now step vertically over the PDU's top/bottom edge directly at their socket column `rX1` into the interior rear plenum rather than looping horizontally behind the rear rack posts.
  - **Aligned Brush-Panel Portal Entry (`Case C`):** Cross-face cables now pass through the brush panel at a `portalX` aligned directly with the starting port column `rX1` instead of detouring to the far corner of the brush strip.
  - **Optional Explicit Side-Duct Mode (`routing_mode: 'left-duct' | 'right-duct'`):** Added `CableRoutingModeSchema` to `CableConnectionSchema` in [`rack-project.ts`](file:///home/alexb/projects/rack-designer/packages/core-domain/src/schemas/rack-project.ts) so an MCP user or AI agent can explicitly request routing a cable via the left (`FL`/`RL`) or right (`FR`/`RR`) vertical side channel whenever desired.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Kürzeste, sinnvolle & kollisionsfreie 3D-Kabelführung als Standard (`routing_mode: 'shortest-direct'`) + optionale Seitenkanal-Wahl (`left-duct` / `right-duct`):**
  - Die 3D-Kabelführung in [`catmull-rom-router.ts`](file:///home/alexb/projects/rack-designer/packages/core-domain/src/routing/catmull-rom-router.ts) führt Kabel ab sofort standardmäßig auf dem **kürzesten monotonen orthogonalen Weg (direkte L-Kurve bzw. 1-Stufen-Weg)** von Port zu Port, statt jedes Kabel unnötig im Zickzack bis ganz an die linke/rechte Außenwand und wieder zurück zu schicken.
  - **20 % bis 55 % kürzere Kabellängen (spart reale Kabelkosten in der BOM):** Unnötige Hin-und-her-Schlaufen sind komplett beseitigt (`trunk-ucg-lan1-to-patch1` sinkt z. B. von `810 mm` auf `445 mm`, `pwr-pdu-to-ucg` von `523 mm` auf `262 mm`), während alle Kabel weiterhin **100 % kollisionsfrei** bleiben (`>= 7,38 mm` Mindestabstand im 10"-Rack, `>= 6,50 mm` im 19"-Enterprise-Rack).
  - **Optionaler Umweg auf Nutzerwunsch (`routing_mode`):** Möchte ein Nutzer im Gespräch mit dem AI-Agent bewusst eine Führung über den linken oder rechten Seitenkanal, kann pro Kabel `routing_mode: "left-duct"` oder `"right-duct"` übergeben werden.

## [0.4.7] - 2026-10-28

### Added & Improved (🇬🇧 English)
- **Consistent English-First, German-Second Release Notes, Archive & Changelog Structure (`docs/RELEASE_NOTES.md`, `docs/RELEASE_ARCHIVE.md`, `CHANGELOG.md`, `.github/workflows/release.yml`):**
  - Unified [`docs/RELEASE_NOTES.md`](file:///home/alexb/projects/rack-designer/docs/RELEASE_NOTES.md), [`docs/RELEASE_ARCHIVE.md`](file:///home/alexb/projects/rack-designer/docs/RELEASE_ARCHIVE.md), [`CHANGELOG.md`](file:///home/alexb/projects/rack-designer/CHANGELOG.md), and the automated GitHub Releases curation workflow in [`.github/workflows/release.yml`](file:///home/alexb/projects/rack-designer/.github/workflows/release.yml) so **English always appears first (primary)** followed by the **complete German version (secondary)**, matching the repository's main `README.md` without switching languages back and forth.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Einheitliche Reihenfolge „Englisch zuerst, Deutsch danach" auf der GitHub-Releases-Seite, im Release-Archiv und im Changelog:**
  - [`docs/RELEASE_NOTES.md`](file:///home/alexb/projects/rack-designer/docs/RELEASE_NOTES.md), [`docs/RELEASE_ARCHIVE.md`](file:///home/alexb/projects/rack-designer/docs/RELEASE_ARCHIVE.md), [`CHANGELOG.md`](file:///home/alexb/projects/rack-designer/CHANGELOG.md) sowie der Release-Workflow [`.github/workflows/release.yml`](file:///home/alexb/projects/rack-designer/.github/workflows/release.yml) folgen nun durchgehend derselben Struktur wie die GitHub-Hauptseite (`README.md`): Zuerst die vollständige englische Version (Release-Highlights, Quick-Start-Guide, Asset-Tabelle), direkt gefolgt von der vollständigen deutschen Version.

## [0.4.6] - 2026-10-28

### Fixed (🇬🇧 English)
- **Zero Cable-Through-Rack-Rail / Frame Penetration, Convex-Hull-Bounded De Casteljau Corner Fillets & Clean Rear/Top Conduit Routing (`@rack-mcp/core-domain`, `@rack-mcp/web-viewer`):**
  - Replaced outward-bulging Barry-Goldman Catmull-Rom corner interpolation in [`catmull-rom-router.ts`](file:///home/alexb/projects/rack-designer/packages/core-domain/src/routing/catmull-rom-router.ts) (`evaluateCentripetalCatmullRomSpline`) with **De Casteljau quadratic Bezier inner corner fillets** ($C^1/C^2$ continuous), mathematically guaranteeing **0.0000 mm outward corner overshoot** and zero S-wave oscillation along straight duct runs while preserving exact endpoint clamping (`splinePoints[0] === P_start`, `splinePoints[last] === P_end`).
  - Shifted vertical side-duct margins from `[5.5, 12.5, 19.5]` to `[railWidth + 6.0, railWidth + 12.5, railWidth + 19.0]` (`[21.875, 28.375, 34.875] mm` on 10"/19" racks) and clamped `computePortRiserX` so cables **never pass through the 4 vertical EIA-310 mounting rails (`X ∈ [0, 15.875 mm]` / `[W - 15.875, W]`) or the 4 corner posts**.
  - Bounded interior rear vertical duct Z-planes strictly inside `[maxFrontDeviceZ + 10 mm, rail_depth_mm - 8.5 mm]` (`195–231.5 mm` in 240 mm 10-inch racks; `335–391.5 mm` in 400 mm 19-inch racks) so internal rear LAN/power cables never loop out the back of the rack frame.
  - Updated `ExternalBuildingDrops3D` in [`RackSceneCanvas.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/canvas/RackSceneCanvas.tsx) so the rear building cable trunk collar and drop tubes sit strictly inside the upper rear aperture below the top steel roof plate (`Y <= totalHeightMm - 7.5 mm`) and above the lower switch chassis (`Y >= portY`), eliminating both roof-plate and switch-chassis clipping.
  - Aligned 10G SFP+ DAC ports (`sfp4..sfp8`) and left/right PoE/Proxmox ports (`eth2`, `eth23`, `eth24`) in [`examples/19inch-enterprise/rack.yaml`](file:///home/alexb/projects/rack-designer/examples/19inch-enterprise/rack.yaml) so all core SFP+ trunks route as short vertical C-arches (`|dX| <= 48 mm`) and left/right bay cables stay on their respective side of the rack.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Kein Kabel-Clipping durch den Rack-Rahmen mehr, De-Casteljau-Kurven-Fillets & saubere Dach-/Rückseiten-Kabelführung:**
  - Alle vertikalen Kabelschächte liegen nun innerhalb der lichten EIA-310-Öffnung (`X >= 21,875 mm`, `0` Treffer an den 4 vertikalen Montageschienen und Eckpfosten).
  - Konvex-hüllen-beschränkte De-Casteljau-Bezier-Innenbögen verhindern jedes Überschwingen an 90°-Ecken (`0,0000 mm` Overshoot), halten interne Rückseiten-Kabel komplett im Rack-Rahmen und führen externe Haus-Kabel (`top-rear`) sauber unterhalb des Dachblechs ins Patchpanel.

## [0.4.5] - 2026-10-28

### Added & Improved (🇬🇧 English)
- **Automated GitHub Releases Page Curation (Keep Top 3 Recent Releases) & Release Archive (`.github/workflows/release.yml`, `docs/RELEASE_NOTES.md`, `docs/RELEASE_ARCHIVE.md`):**
  - Added automated GitHub Releases curation to [`.github/workflows/release.yml`](file:///home/alexb/projects/rack-designer/.github/workflows/release.yml) so the [GitHub Releases page](https://github.com/itAlex240/rack-architect-mcp/releases) always retains only the **3 most recent releases**, automatically collapses the Quick-Start tutorial into a `<details>` accordion on the 2nd and 3rd releases, and archives older release entries from the feed while preserving all Git tags (`v0.1.0`..`v0.4.2`).
  - Restructured [`docs/RELEASE_NOTES.md`](file:///home/alexb/projects/rack-designer/docs/RELEASE_NOTES.md) to show only the **3 most recent version highlights** at the top with a collapsible `<details>` summary for older releases, and created [`docs/RELEASE_ARCHIVE.md`](file:///home/alexb/projects/rack-designer/docs/RELEASE_ARCHIVE.md) to house the complete historical release archive.

### 🇩🇪 Zusammenfassung (Deutsch)
- **Automatische Bereinigung der GitHub-Releases-Seite (Top 3 Releases) & Release-Archiv (`docs/RELEASE_ARCHIVE.md`):**
  - Die GitHub-Releases-Seite behält automatisch nur die 3 aktuellsten Versionen aktiv im Feed, klappt die Einsteiger-Anleitung bei den beiden älteren Releases platzsparend ein und archiviert ältere Releases in `docs/RELEASE_ARCHIVE.md`.

## [0.4.4] - 2026-10-28

### Added & Improved
- **Real-World ANSI/TIA-942 & Homelab Rack Architecture Skill, 1:1 Port-Aligned Patching & 4 Ready-to-Build Use-Case Archetypes (`skills/rack-architect/SKILL.md`, `@rack-mcp/mcp-server`, `@rack-mcp/hardware-catalog`):**
  - Upgraded [`skills/rack-architect/SKILL.md`](file:///home/alexb/projects/rack-designer/skills/rack-architect/SKILL.md) and [`.agents/skills/rack-architect/SKILL.md`](file:///home/alexb/projects/rack-designer/.agents/skills/rack-architect/SKILL.md) with a clear **User Sovereignty vs. Consultative Architecture Mode** (*Mode A*: when a user specifies exact hardware or U-slots, respect their design 100% without fighting them; *Mode B*: when a user only has a rough idea or room/building requirements, apply industry-standard schematics instead of guessing randomly).
  - Documented the **5-Zone Bottom-to-Top Elevation Standard** (ANSI/TIA-942, Ubiquiti UniFi Design Center & DeskPi RackMate best practices), the **1:1 Vertical Port Alignment Law (`pN <-> ethN`)**, **Rear-to-Rear Internal Server Patching**, **Single Strategic 1U Brush Panel placement ("Less is More")**, and a **6-VLAN Enterprise/Homelab Segmentation Matrix** (`VLAN 1/99 Mgmt`, `VLAN 10 Trusted LAN`, `VLAN 20 Wi-Fi`, `VLAN 30 Cameras No-WAN`, `VLAN 40 IoT/Door`, `VLAN 50 Storage/Ceph`).
  - Added **4 Concrete Use-Case Archetypes** to `SKILL.md` and the MCP server guided prompts ([`server.ts`](file:///home/alexb/projects/rack-designer/packages/mcp-server/src/mcp/server.ts)):
    1. *Archetype 1:* `8U 10-Inch Silent Smart-Home, Media & NAS Starter Rack` (`< 45W` idle)
    2. *Archetype 2:* `8U 10-Inch Proxmox 2.5G High-Availability Cluster & Dev-Lab`
    3. *Archetype 3:* `9U–12U 19-Inch Smart-Building, PoE Surveillance & Wi-Fi 7 House Rack`
    4. *Archetype 4:* `12U 19-Inch Redundant Enterprise Core, Dual-WAN NGFW & Proxmox HA Stack`
  - Updated [`ubiquiti-usw-pro-max-24-poe.yaml`](file:///home/alexb/projects/rack-designer/packages/hardware-catalog/catalog/19inch/ubiquiti-usw-pro-max-24-poe.yaml) to match the physical single-row 24-port Etherlighting layout (`rows: 1, columns: 24`), enhanced `plan_external_endpoints` in [`tool-handlers.ts`](file:///home/alexb/projects/rack-designer/packages/mcp-server/src/mcp/tool-handlers.ts) to default to 1:1 vertical port alignment (`pN -> ethN`), and aligned [`examples/19inch-enterprise/rack.yaml`](file:///home/alexb/projects/rack-designer/examples/19inch-enterprise/rack.yaml) so all 14 building patch cords drop straight down (`p8..p21 <-> eth8..eth21`) with zero diagonal crossings.

## [0.4.3] - 2026-10-28

### Added & Improved
- **Human-Readable Device Descriptions, Full Manufacturer/Model Titles & Physical Mounting Guidance (`@rack-mcp/core-domain`, `@rack-mcp/hardware-catalog`, `@rack-mcp/exporters`, `@rack-mcp/web-viewer`):**
  - Added `description` to `HardwareBlueprintSchema` in [`hardware-blueprint.ts`](file:///home/alexb/projects/rack-designer/packages/core-domain/src/schemas/hardware-blueprint.ts) and populated detailed German/technical descriptions across all 30 catalog and custom blueprints (`packages/hardware-catalog/catalog/**/*.yaml` and `examples/19inch-enterprise/custom-catalog/*.yaml`).
  - Updated [`InspectorSidebar.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/ui/InspectorSidebar.tsx) and [`RackSceneCanvas.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/canvas/RackSceneCanvas.tsx) (`selected-device-guide-banner`) so selecting any device always shows its full **Manufacturer + Product Model** (`Ubiquiti UniFi Flex 2.5G PoE (USW-Flex-2.5G-8-PoE)`) alongside its assigned `hostname` (`sw-core-flex25g`), a physical **Mounting Method Badge** (`🖨️ Desktop-Gerät (benötigt 3D-Druck-Halterung / 1U-Fachboden)` vs. `🖨️ 3D-gedruckter 1U-Modulträger` vs. `🧩 Sub-Modul` vs. `🔩 Direktmontage`), and the **"Was ist dieses Gerät?"** explanation box.
  - Added 3D rendering of the matte-black PETG **10-Inch 1U Adapter Cradle/Tray** around compact polycarbonate desktop switches (`USW-Flex-2.5G-8-PoE`, `USW-Lite-8-PoE`) and full-span rack ears in [`MountedDevice3D.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/canvas/MountedDevice3D.tsx), plus `.SCAD`/`.STL` cradle downloads in [`BomAndExportsView.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/ui/BomAndExportsView.tsx) and [`standalone-homelab.ts`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/state/standalone-homelab.ts).
  - Added `### 2.1 Geräte-Erklärungen & Montage-Hinweise` to [`bom-markdown.ts`](file:///home/alexb/projects/rack-designer/packages/exporters/src/bom-markdown.ts) and device descriptions to [`CatalogBuilderDrawer.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/ui/CatalogBuilderDrawer.tsx).

## [0.4.2] - 2026-10-28

### Fixed
- **Eliminated Horizontal Clipping in Right Inspector Sidebar & Top Navigation Bar (`@rack-mcp/web-viewer`):**
  - Replaced `gridTemplateColumns: '1fr 1fr'` and `'repeat(3, 1fr)'` across [`InspectorSidebar.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/ui/InspectorSidebar.tsx) (`Ports (24)` list, `DIMENSIONS / POWER DRAW`, `UPS Load / PoE Budget`, mechanical KPIs, and demo controls) with `repeat(2, minmax(0, 1fr))` / `repeat(3, minmax(0, 1fr))` and added `minWidth: 0, overflow: 'hidden'` on all grid/flex cards so long port and building-drop labels (`🏢 Primary Fiber ONT (ISP 1)`, `🏠 Wi-Fi 7 PoE++ AP #1`) truncate cleanly with ellipsis instead of expanding the right column off-screen.
  - Locked `<aside data-testid="inspector-sidebar">` to `width: 368px; minWidth: 368px; maxWidth: 368px; overflowX: hidden; boxSizing: border-box`.
  - Updated [`TopNavBar.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/ui/TopNavBar.tsx) flex-shrink priorities (`flexShrink: 0` on the `RackArchitect` brand badge, workspace switcher, and action buttons; `flexShrink: 1` with ellipsis on the project title and compact filename badge) so the top navigation bar never clips on the left or right edge.

## [0.4.1] - 2026-10-28

### Fixed
- **Zero 3D Cable-to-Cable Tube Interpenetration (`@rack-mcp/core-domain`, `@rack-mcp/web-viewer`):**
  - Added exact 3D segment-to-segment distance clearance solver (`computeMinSplineClearanceMm`, `>= 6.2 mm` minimum centerline separation) and inter-column port riser shifting (`computePortRiserX`, `±7.8 mm` for 2-row switches and 2U UPS banks) to [`catmull-rom-router.ts`](file:///home/alexb/projects/rack-designer/packages/core-domain/src/routing/catmull-rom-router.ts).
  - Stratified front and rear Z-depth planes (`7.0 mm` lattice spacing), unified front/rear plane allocation across `Case A`, `Case B`, and `Case C` routes, and routed 1–2U vertically aligned patch cables (`dx <= 55.0 mm`) as parallel row-stratified C-arches so patch panels at either `U11` or `U12` have `0` cable-to-cable collisions.
  - Routed short-X front data uplinks on 19-inch racks (`wan1`/`wan2`) via the nearer outer rail channel instead of crossing the entire rack width, and widened 3D rear building drop spacing in [`RackSceneCanvas.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/canvas/RackSceneCanvas.tsx).

## [0.4.0] - 2026-10-28

### Added & Fixed
- **Visible 3D Ports, OLED Screens & Strain-Relief Boots on Protruding Devices (`@rack-mcp/web-viewer`):**
  - Projected all 3D port sockets (`PortMesh3D`), OLED screens, and cable terminator boots (`CableTube3D`) onto the device's actual outer faceplate (`chassis_box.min.z - 0.8mm` on `front`, `chassis_box.max.z + 0.8mm` on `rear`) in [`MountedDevice3D.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/canvas/MountedDevice3D.tsx), [`PortMesh3D.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/canvas/PortMesh3D.tsx), and [`CableTube3D.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/canvas/CableTube3D.tsx), fixing invisible/buried RJ45 & SFP+ ports on devices with `front_protrusion_mm > 0` (`ubiquiti-usw-pro-max-24-poe`, `ubiquiti-udm-pro`, `apc-smart-ups-1500-2u`).
  - Added dual front+rear 3D socket rendering on passthrough patch panels (`is_passthrough_coupler: true`) and shielded metallic RJ45/SFP+ port rims.
- **Realistic Hollow 3D Brush Panel with Segmented Nylon Bristles (`@rack-mcp/web-viewer`):**
  - Replaced the solid black chassis box on `brush-panel` (`generic-10inch-brush-panel-1u`, `generic-19inch-brush-panel-1u`) in [`MountedDevice3D.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/canvas/MountedDevice3D.tsx) with a hollow 4-sided anodized aluminum frame (`#27272A` with `#71717A` retainer strips) and 56 segmented upper/lower vertical nylon bristles (`#09090B` / `#18181B`) with cable deflection openings where `cross-face-portal` cables pass through.
- **External Building / Room Cable Drops (`external_endpoints`), `plan_external_endpoints` MCP Tool & Step-by-Step Patching Guide (`@rack-mcp/core-domain`, `@rack-mcp/mcp-server`, `@rack-mcp/exporters`, `@rack-mcp/web-viewer`):**
  - Added `ExternalEndpointSchema` (`external_endpoints`) to [`rack-project.ts`](file:///home/alexb/projects/rack-designer/packages/core-domain/src/schemas/rack-project.ts) and the `plan_external_endpoints` MCP tool in [`mcp-tools.ts`](file:///home/alexb/projects/rack-designer/packages/core-domain/src/schemas/mcp-tools.ts) and [`tool-handlers.ts`](file:///home/alexb/projects/rack-designer/packages/mcp-server/src/mcp/tool-handlers.ts) so external building cables (e.g., 10 PoE cameras, 5 Wi-Fi APs, 5 room LAN outlets for PC, projector, laptop, workstation, docking station) enter from the rear conduit (`top-rear` / `bottom-rear`), terminate on the rear of a Patch Panel (`0U` wasted rack space), and auto-create labeled front patch cables to the switch.
  - Extended Stage 2 & Stage 3 validation in [`validation-engine.ts`](file:///home/alexb/projects/rack-designer/packages/core-domain/src/validation/validation-engine.ts) to trace `external_endpoints` through passive patch-panel couplers to the connected switch port, validating `SPEED_MISMATCH`, `UNPOWERED_DEVICE`, `POE_CLASS_EXCEEDED`, and `POE_BUDGET_EXCEEDED`.
  - Added 3D rear building conduit & rear patch-panel cable drops (`ExternalBuildingDrops3D`), interactive step-by-step patching banner (`selected-cable-guide-banner`), and the **"🏠 Haus- & Raum-Verkabelung (Steck-für-Steck-Anleitung)"** in [`RackSceneCanvas.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/canvas/RackSceneCanvas.tsx), [`InspectorSidebar.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/ui/InspectorSidebar.tsx), [`BomAndExportsView.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/ui/BomAndExportsView.tsx), and [`bom-markdown.ts`](file:///home/alexb/projects/rack-designer/packages/exporters/src/bom-markdown.ts).

## [0.3.3] - 2026-10-28

### Added & Improved
- **Dedicated Local MCP Engineering Workbench vs. Static GitHub Pages Demo (`@rack-mcp/web-viewer`, `@rack-mcp/mcp-server`, `@rack-mcp/cli`):**
  - Strictly separated `standalone-demo` (GitHub Pages showcase) from `sidecar-live` (`http://127.0.0.1:3100` local engineering workspace) in [`TopNavBar.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/ui/TopNavBar.tsx), [`InspectorSidebar.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/ui/InspectorSidebar.tsx), and [`useRackState.ts`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/state/useRackState.ts):
    - Removed hardcoded demo tool logs (`DEFAULT_STANDALONE_TOOL_LOG`) and fake collision-simulation buttons (`Simulate LLM Collision`, `1. Trigger Collision`, `2. LLM Self-Correction`, `Reset Demo`) when connected to a live local Sidecar server (`connectionMode === 'sidecar-live'`).
    - Added live **`New Empty Rack` (`init_rack`)** popover, **`Export to Disk` (`export_deliverables`)** trigger, bound `rack.yaml` file indicator (`MCP Live · <file>`), chronological MCP tool-call timestamps (`HH:MM:SS`), **`Clear`** log action (`clear_tool_log`), and a clean `"Ready for External MCP Agent (rack_architect_mcp)"` waiting state.
  - Added multi-process `stdio` + Sidecar synchronization across [`state-manager.ts`](file:///home/alexb/projects/rack-designer/packages/mcp-server/src/state-manager.ts), [`sidecar-server.ts`](file:///home/alexb/projects/rack-designer/packages/mcp-server/src/sidecar/sidecar-server.ts), and [`cli/src/index.ts`](file:///home/alexb/projects/rack-designer/packages/cli/src/index.ts):
    - Automatic `EADDRINUSE` ephemeral port fallback (`port: 0`) when port `3100` is already bound by an active Web-Viewer sidecar, plus automatic active `projectPath` discovery from `http://127.0.0.1:3100/api/state` when `rack-mcp serve` is invoked without `--project`.
    - Atomic disk persistence and live file-watcher synchronization of `.rack-mcp-tool-log.json` and `custom-catalog/*.yaml` alongside `rack.yaml` so any external LLM agent running over `stdio` or WebSocket streams its mutations, custom blueprints, and tool calls live into `http://127.0.0.1:3100`.
- **400 mm Realistic 19-Inch Enterprise Network Cabinet & Non-Overlapping Portal Badges (`examples/19inch-enterprise`, `@rack-mcp/exporters`):**
  - Updated [`examples/19inch-enterprise/rack.yaml`](file:///home/alexb/projects/rack-designer/examples/19inch-enterprise/rack.yaml) to a `400 mm` wall/compact network cabinet depth with a short-depth `290 mm` Li-Ion UPS (`apc-smart-ups-li-ion-short-depth-2u`) and zero same-U Front/Rear overlap, plus `68 px` horizontal spacing for Brush-Panel portal badges in [`elevation-svg.ts`](file:///home/alexb/projects/rack-designer/packages/exporters/src/elevation-svg.ts).

## [0.3.2] - 2026-10-28

### Fixed & Improved
- **Coaxial Terminator Boot Insertion & Zero-Clipping 3D Cable Routing (`@rack-mcp/core-domain` & `@rack-mcp/web-viewer`):**
  - Added collinear post-boot approach waypoints (`b1`, `b2`) along the port normal across all 3 routing cases (`direct-vertical-patch`, `same-face-duct`, `cross-face-portal`) in [`catmull-rom-router.ts`](file:///home/alexb/projects/rack-designer/packages/core-domain/src/routing/catmull-rom-router.ts), ensuring every cable enters and exits its black strain-relief terminator cylinder 100% coaxially (`0.00mm` lateral kink at boot tips on `patch-u7`, `sw-u8`, `ucg-max`, and `pve-node-01`/`02`).
  - Upgraded Case C (`cross-face-portal`) to a 14-waypoint orthogonal 3D path that steps down into the front U-boundary runner first, traverses straight horizontally through `brush-u6` (`Z = -2mm -> +17mm` at constant `Y = 244.475mm`), and drops vertically in the rear duct at `Z = 206mm` (`21mm` behind the `185mm` carrier shelves of `U5` and `U4`) so it never clips through `carrier-u5` or `carrier-u4`.
  - Refined Rear Duct (`Case B`) and Same-U Rear Jumper (`Case A`) paths so cables step straight back into the rear duct (`Z = 204..214mm`) at port height before moving laterally, eliminating under-shelf loops beneath `carrier-u4` and floor clipping on `carrier-u3`.
  - Inset 3D-printed modular carrier tray floors and side gussets in [`MountedDevice3D.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/canvas/MountedDevice3D.tsx) to `spec.W_aperture - 1.5mm` between the left/right rack rails, and extended the `brush-u6` bristle slot across both front and rear faces.

## [0.3.1] - 2026-10-28

### Fixed & Improved
- **Physical 3D Cable Routing & Open 3D-Printed Carrier Trays (`@rack-mcp/core-domain` & `@rack-mcp/web-viewer`):**
  - Eliminated Catmull-Rom tangent overshoot on long vertical/horizontal duct segments (`clampNeighborArm` in [`catmull-rom-router.ts`](file:///home/alexb/projects/rack-designer/packages/core-domain/src/routing/catmull-rom-router.ts)), preventing cables from bowing above `U8` (`sw-u8`) or outside the rack footprint.
  - Added U-boundary horizontal cable comb runners (`computeDeviceHorizontalRunnerY`) and per-U depth-plane transitions (`zPlane1` / `zRearVerticalDuct` / `zPlane2`) so rear cables step out cleanly behind their devices before entering the side ducts and never clip diagonally through `carrier-u3`/`u4`/`u5`, `pdu-u2-rear`, or neighboring sockets.
  - Rendered 3D-printed modular carriers (`category === 'modular-carrier'`) in [`MountedDevice3D.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/canvas/MountedDevice3D.tsx) as open L-shaped PETG trays (`3.2mm` bottom support floor + `3.5mm` side gussets + `4.2mm` slotted front bezel frame) instead of opaque solid boxes, making sub-modules (`ucg-max`, `pve-node-01`/`02`), Keystone couplers, and rear cables 100% visible in 3D without needing X-Ray mode.
  - Aligned 3D cable strain-relief boots in [`CableTube3D.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/canvas/CableTube3D.tsx) strictly along the port normal (`waypoints[1] - waypoints[0]`).
- **2D Side-Profile Depth Cutaway Cable Harness (`@rack-mcp/web-viewer` & `@rack-mcp/exporters`):**
  - Upgraded [`renderClientSideElevationSvg`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/state/standalone-homelab.ts) and [`generateElevationSvg`](file:///home/alexb/projects/rack-designer/packages/exporters/src/elevation-svg.ts) so all 18 cables are rendered in the **Side-Profile Depth Cutaway (`Z-Y` plane)** alongside L-shaped carrier trays, plug clearance boxes, and U6 Brush-Panel Portal grommets.

## [0.3.0] - 2026-10-28

### Changed & Improved
- **Precision Hardware & CAD Studio Redesign (`@rack-mcp/web-viewer`):**
  - Replaced the navy-blue/neon-cyan aesthetic (`#090D16` / `#38BDF8`) with a neutral Carbon/Zinc engineering studio palette (`#09090b`, `#0e0e11`, `#121216`, `#18181d`) and `1px` translucent hairline borders (`rgba(255,255,255,0.07)`), inspired by Linear, Ubiquiti UniFi Design Center, and Shapr3D.
  - Added [`packages/web-viewer/src/styles/studio.css`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/styles/studio.css) with design tokens, `font-variant-numeric: tabular-nums` for telemetry alignment, and custom dark scrollbars.
  - Added [`packages/web-viewer/src/components/ui/Icons.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/ui/Icons.tsx) with 12 geometric vector SVG icons (`1.5px` stroke) replacing emoji-based buttons.
  - Redesigned [`TopNavBar.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/ui/TopNavBar.tsx) into a single-line `52px` studio header with zero text wrapping or clipping, a segmented 4-view switcher, compact status indicator dots, and icon buttons.
  - Moved [`FloatingHudToolbar.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/ui/FloatingHudToolbar.tsx) to a floating **Bottom-Center CAD Dock** (`bottom: 18px`, `backdropFilter: blur(14px)`) so the 3D rack top never collides with UI controls.
  - Redesigned [`InspectorSidebar.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/ui/InspectorSidebar.tsx) with a sticky 4-way section filter (`All` | `Element` | `Checks` | `MCP`), eliminating nested scroll traps (`maxHeight: 165px`) and replacing neon box borders with clean `2.5px` left severity accent bars.
  - Enhanced 3D rack frame contrast and hardware detail in [`RackFrame3D.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/canvas/RackFrame3D.tsx), [`MountedDevice3D.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/canvas/MountedDevice3D.tsx), and [`RackSceneCanvas.tsx`](file:///home/alexb/projects/rack-designer/packages/web-viewer/src/components/canvas/RackSceneCanvas.tsx) (anodized gunmetal posts, brushed steel EIA-310 rails, recessed front faceplates, and emerald status LEDs).

## [0.2.0] - 2026-10-28

### Added
- **Live MCP Agent Tool-Call Feed & Interactive Self-Correction Replay (`@rack-mcp/mcp-server` & `@rack-mcp/web-viewer`):**
  - Added `McpToolCallEntry` tracking in `ProjectStateManager` (`getToolCallLog()`, `recordToolCall()`) and real-time `toolCallLog` streaming over `/api/state` and WebSocket (`INITIAL_STATE`, `STATE_UPDATED`).
  - Added the **`MCP AGENT TOOL-CALL FEED`** panel in `InspectorSidebar.tsx` and the **`⚡ Simulate LLM Collision` / `✓ Apply LLM Self-Correction`** replay button in `TopNavBar.tsx` so users can inspect every MCP tool call (`init_rack`, `mount_equipment`, `connect_cables`, `modify_equipment`, `validate_rack`) and watch the LLM resolve a 3D `PLUG_CLEARANCE_COLLISION` autonomously.
- **Expanded Guided MCP Prompts to 5 Workflows (`@rack-mcp/mcp-server`):**
  - Added `design-19inch-enterprise-rack`, `design-3d-printed-carrier-bay`, and `audit-poe-and-thermals` alongside `plan-homelab-from-scratch` and `optimize-and-fix-rack`.
- **Automated GHCR Docker Image Publishing (`ghcr.io/italex240/rack-architect-mcp`):**
  - Added `LABEL io.modelcontextprotocol.server.name="io.github.itAlex240/rack-architect-mcp"` to `Dockerfile` and automated `ghcr.io/italex240/rack-architect-mcp:latest` & `:0.2.0` container publishing in `.github/workflows/release.yml`.

## [0.1.3] - 2026-10-28

### Added
- **Official Anthropic MCP Registry (`registry.modelcontextprotocol.io`) Integration:**
  - Added canonical `server.json` (`io.github.itAlex240/rack-architect-mcp`) and `mcpName` verification fields across workspace packages.
  - Upgraded `.github/workflows/release.yml` to build the `.mcpb` release bundle (`rack-architect-mcp.mcpb`), compute its SHA-256 digest, and automatically publish new versions to `https://registry.modelcontextprotocol.io` via GitHub Actions OIDC (`mcp-publisher login github-oidc`).

## [0.1.2] - 2026-10-28

### Added
- **Expanded Hardware Catalog to 30 Precision-Measured Blueprints (`@rack-mcp/hardware-catalog`):**
  - Added 10 new, millimeter-accurate YAML hardware blueprints across all 4 categories:
    - **10-Inch Rackmount:** `mikrotik-crs310-8g-plus-2s-plus-in` (MikroTik CRS310 8x 2.5G + 2x 10G SFP+ Switch), `tp-link-tl-sg2210mp` (TP-Link Omada 8-Port PoE+ 150W + 2x SFP Switch), `synology-ds224-plus-10inch-2u` (Synology DiskStation DS224+ 2-Bay NAS on 10-Inch 2U Tray).
    - **19-Inch Rackmount:** `ubiquiti-unas-pro-2u` (Ubiquiti UniFi UNAS Pro 7-Bay 2U 10G SFP+ NAS), `ubiquiti-usw-aggregation` (Ubiquiti UniFi Switch Aggregation 8x 10G SFP+), `generic-19inch-patch-panel-24port-cat6a` (24-Port Cat6A Passthrough Patch Panel), `generic-19inch-brush-panel-1u` (19-Inch 1U Cable Management Brush Strip Panel).
    - **Sub-U Modules:** `dell-optiplex-7010-micro` (Dell OptiPlex 7010 Micro 1L Proxmox Node with dual 1G/2.5G RJ45, `mini-pc-1liter`), `jetkvm-smart-ip-kvm` (JetKVM Open-Source Out-of-Band IP-KVM with Touchscreen, `jetkvm-bay`).
    - **3D-Printable Modular Carrier:** `3dprint-10inch-rpi5-jetkvm-2keystone` (10-Inch 1U PETG Carrier for 1x Raspberry Pi 5 + 1x JetKVM + 2x Keystone Jacks).
- **Official Open-Source Agent Skill (`skills/rack-architect/SKILL.md` & `.agents/skills/rack-architect/SKILL.md`):**
  - Published the complete autonomous 6-Step "Rack-as-Code" Engineering Workflow as an open-source Agent Skill compatible with Claude Code, Cursor, GitHub Copilot, Windsurf, and Google Antigravity (`npx skills add itAlex240/rack-architect-mcp`).

## [0.1.1] - 2026-10-27

### Added & Improved
- **Watertight 2-Manifold CSG `.stl` 3D-Print Mesher (`@rack-mcp/exporters` & `@rack-mcp/web-viewer`):**
  - Upgraded `generateCarrierStl` and browser client-side `generateClientSideCarrierStl` to a 3D rectilinear CSG voxel mesher (`0` non-manifold edges, `0` unpaired half-edges, `0` internal faces).
  - Directly bakes all 6 EIA-310 M6 mounting slots (`10.0 × 6.5 mm`), `+0.35 mm` FDM print-tolerance device bay cutouts, floor-fused retention guide rails, structural side gussets, and tray floor ventilation cutouts into the exported `.stl` mesh.
  - Added automated 2-manifold edge and signed-volume verification tests in `packages/exporters/test/exporters.test.ts`.

### Security
- **Zero Dependabot Vulnerabilities (`pnpm audit` clean):**
  - Upgraded `zod` to `^4.6.7` and `vitest` / `@vitest/mocker` to `^4.1.12` across all workspace packages and `pnpm.overrides`.
- **CodeQL Code Scanning Hardening:**
  - Replaced dynamic `fs` static file resolution in `sidecar-server.ts` with a pre-indexed in-memory static asset `Map` (`loadStaticWebViewerAssets`), strict loopback CORS origin allowlisting, `Content-Security-Policy` headers on SVG exports, and sanitized error responses.
  - Replaced `dangerouslySetInnerHTML` in `SvgPanZoomViewer.tsx` with a sandboxed `<img src="data:image/svg+xml;...">` element.
  - Added explicit `permissions: contents: read` to `.github/workflows/ci.yml` and global regex replacements (`/#/g`) in exporters.

## [0.1.0] - 2026-10-27

### Added
- **`@rack-mcp/core-domain`:**
  - Right-handed 3D millimeter coordinate engine (`1 U = 44.45 mm`) supporting EIA-310 `19inch`, `10inch`, and `6inch` standards and hierarchical sub-U modularity (`Carrier -> Slot -> ChildDevice`).
  - Dynamic connector plug clearance solver (`CONNECTOR_PLUG_CLEARANCE_MM`) for straight and right-angled plugs (`schuko-cee7`, `iec-c13`/`c14`, `sfp+`, `rj45`, `dc-barrel`, `lenovo-slim-tip`).
  - 5-stage deterministic validation engine producing 26 closed `DiagnosticCode` items with actionable `remediation_suggestions`:
    - Stage 1: Rack bounds & modular carrier slot checks
    - Stage 2: 3D AABB chassis & plug-clearance collision solver + front glass door / rear wall violation checks
    - Stage 3: Electrical & PoE PSE budget DAG solver (`CODE_POE_BUDGET_EXCEEDED`, `CODE_MISSING_POWER_INPUT`, `CODE_EXTERNAL_PSU_UNPLUGGED`, `CODE_PDU_OVERLOAD`)
    - Stage 4: Clamped 3D Catmull-Rom spline cable router (3 physical routing topologies: `direct-vertical-patch`, `same-face-channel`, `cross-face-portal`), bend-radius analyzer, and `SPEED_MISMATCH` (`cat5e` bottleneck on $\ge 2.5\text{ GbE}$ links)
    - Stage 5: Thermal dissipation (`BTU/hr`), airflow conflict (`THERMAL_AIRFLOW_CONFLICT`), passive hotspot stacking (`THERMAL_HOTSPOT_STACKING`), and logarithmic acoustic noise addition ($L_{\text{total}} = 10 \log_{10}(\sum 10^{L_i/10})\text{ dB(A)}$, `ACOUSTIC_NOISE_HIGH`)
- **`@rack-mcp/hardware-catalog`:**
  - 20 precision-measured YAML blueprints across `10inch`, `19inch`, `carriers`, and `sub-modules` (Ubiquiti UniFi USW-Flex-2.5G-8-PoE, UCG-Max, Pro-Max-16-PoE, MikroTik RB5009, Lenovo ThinkCentre M920q Tiny, Dell OptiPlex 7010 Micro, HP EliteDesk 800 G6 Mini, JetKVM, Raspberry Pi 5 PoE Blade, CyberPower 1U UPS, Digitus PDU, DeskPi 12-Port Patch Panel).
  - Automatic `port_groups` matrix macro expansion and local port overlap validation (`pnpm validate:catalog`).
- **`@rack-mcp/exporters`:**
  - Dual-Row CAD `elevation.svg` (`2620 × 1260 px`) with Equipment Schedule, Front View, Horizontally Mirrored Rear View, Cable Callout Lanes, and Right-Hand Z-Depth Cutaway Profile (`Z_min` to `Z_max`).
  - 5-Layer Logical `wiring-schematic.svg` with automatic `VLAN<id>` and `ip_cidr` subnet callouts.
  - Complete Markdown & CSV Bill of Materials (`BOM.md`).
  - Binary glTF 2.0 3D scene exporter (`rack-scene.glb`).
  - Parametric OpenSCAD (`.scad`) and ready-to-slice watertight ASCII `.stl` 3D-print generator (`openscad-carrier.ts`) for all `modular-carrier` blueprints.
- **`@rack-mcp/mcp-server` & `@rack-mcp/cli`:**
  - 11 canonical MCP tools (`init_rack`, `search_catalog`, `get_device_blueprint`, `define_custom_blueprint`, `mount_equipment`, `modify_equipment`, `connect_cables`, `disconnect_cables`, `validate_rack`, `export_deliverables`, `undo_redo`), 4 MCP resources, and 2 guided prompts.
  - 50-step Undo/Redo history with atomic `.tmp` $\rightarrow$ `rename` persistence and real-time WebSocket sidecar (`http://127.0.0.1:3100`).
  - Unified `rack-mcp` CLI (`serve`, `validate`, `export`).
- **`@rack-mcp/web-viewer`:**
  - React 19 + Three.js (`@react-three/fiber`) live 3D Digital Twin with `X-Ray Chassis`, `Clearance Boxes`, `Explode Z (0..140 mm)`, and 4 camera presets.
  - Interactive `CatalogBuilderDrawer` (`+ Mount on U<N>` & point-to-point 3D cable patching with VLAN/CIDR), `Import JSON`, `Remove Device`, `Disconnect Cable`, and 1-click `.SCAD`/`.STL`/`.GLB`/`.SVG`/`BOM.md` downloads.
  - Progressive W3C WebMCP (`document.modelContext.registerTool`) browser integration.
