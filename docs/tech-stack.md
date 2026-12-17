# Technology decisions

STAF turns search results into structured CSV columns by running batches of API requests from a desktop application.

## Product goals and design

The goal was to build a dedicated desktop tool for searching and structuring data across many rows. A key constraint was control over parallel work when browser-side requests were a concern. The desktop app schedules requests locally. Gemini still runs on a remote service, and its quotas still apply.

A row can be waiting for a search result while another row starts processing. The React UI lets the user inspect results while Rust schedules the work through Tokio. Separating the number of active tasks from the rate of new requests helps handle variable response times. Other API providers are a future goal. One useful boundary is the adapter that translates each provider’s output into the same CSV columns.

The goals above reflect the developer’s account. The comparisons below are retrospective. The original evaluation of individual libraries is undocumented unless stated.

## How it works and retrospective comparisons

### Desktop boundary

The [CSV uploader](../app/components/CsvUploader.tsx) and [preview](../app/components/CsvPreview.tsx) sit on the TypeScript side. PapaParse handles CSV fields, including quoted separators that a simple string split would misread. [Zustand](../app/stores/appStore.ts) lets controls and results subscribe to shared state. Component state would suffice for an isolated preview. Shared state requires a clear reset when a different file is loaded.

[React Router](../react-router.config.ts) disables SSR. A client-rendered view fits a desktop session where file selection drives the initial content. A server-rendered framework would introduce a rendering boundary without access to that local selection. Tailwind provides utility classes and Radix supplies interactive primitives. A custom component would reduce dependencies at the cost of owning focus and keyboard behavior.

### TypeScript, Rust and Tauri

[useGeminiProcessor](../app/hooks/useGeminiProcessor.ts) invokes process_rows and can request abort_processing. The [Rust entry point](../src-tauri/src/lib.rs) connects commands to the desktop runtime. Serde handles the data crossing that boundary. Rust checks ownership within the processor, while TypeScript checks callers within the UI. The two compilers cannot independently guarantee that serialized field names match.

Tauri uses the system webview, which requires testing across target platforms. Electron ships Chromium and allows a JavaScript main process, trading a bundled runtime for more control over browser versions. A browser-only version would need a different design for desktop file access and updates.

### Throughput and cancellation

The [processor](../src-tauri/src/processor.rs) uses Tokio tasks, a semaphore for simultaneous work and governor for admission over time. Four slow requests can fill four slots, while fast requests can recycle those slots many times per second. A semaphore alone cannot enforce a requests-per-minute quota. Serial execution simplifies ordering but leaves network waits unshared. Test both fast and slow responses and measure queue time separately from API latency.

The [Gemini adapter](../src-tauri/src/gemini.rs) records a change from direct REST calls to gemini-rust. The SDK centralizes request construction but ties available features to its interface. The original reason for the switch is undocumented.

## Declared direct dependencies

These declarations include optional and development packages. A declaration alone does not establish runtime use. See each manifest for versions.

### [package.json](../package.json)

- dependencies · `@dnd-kit/core`, `@dnd-kit/sortable`, `@dnd-kit/utilities`, `@google/genai`, `@radix-ui/react-dialog`, `@radix-ui/react-label`, `@radix-ui/react-progress`, `@radix-ui/react-select`, `@radix-ui/react-slider`

- dependencies · `@radix-ui/react-slot`, `@radix-ui/react-switch`, `@radix-ui/react-tabs`, `@react-router/node`, `@react-router/serve`, `@tauri-apps/api`, `@tauri-apps/plugin-dialog`, `@tauri-apps/plugin-fs`, `@tauri-apps/plugin-store`

- dependencies · `@tauri-apps/plugin-updater`, `class-variance-authority`, `clsx`, `isbot`, `lucide-react`, `next-themes`, `p-limit`, `papaparse`, `react`

- dependencies · `react-dom`, `react-router`, `sonner`, `tailwind-merge`, `zustand`

- devDependencies · `@react-router/dev`, `@tailwindcss/vite`, `@tauri-apps/cli`, `@types/node`, `@types/papaparse`, `@types/react`, `@types/react-dom`, `tailwindcss`, `tw-animate-css`

- devDependencies · `typescript`, `vite`, `vite-tsconfig-paths`

### [src-tauri/Cargo.toml](../src-tauri/Cargo.toml)

- dependencies · `anyhow`, `gemini-rust`, `governor`, `log`, `once_cell`, `regex`, `reqwest`, `schemars`, `serde`

- dependencies · `serde_json`, `tauri`, `tauri-plugin-dialog`, `tauri-plugin-fs`, `tauri-plugin-log`, `tauri-plugin-single-instance`, `tauri-plugin-updater`, `thiserror`, `tokio`

- dependencies · `tokio-util`, `windows`

- build-dependencies · `tauri-build`

## Reference documentation

- [v2.tauri.app — architecture](https://v2.tauri.app/concept/architecture/)
- [www.electronjs.org — process-model](https://www.electronjs.org/docs/latest/tutorial/process-model)
- [docs.rs — struct.Semaphore.html](https://docs.rs/tokio/latest/tokio/sync/struct.Semaphore.html)
