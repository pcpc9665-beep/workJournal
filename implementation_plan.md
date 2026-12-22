# Google Gemini API Integration Plan — `movie_filter`

This plan integrates the **Google Gemini API (Google AI Studio)** into `movie_filter` using the official `@google/genai` SDK. Following your preference, **Phase 1** builds the reusable server-side Gemini client and ships the primary feature (**AI Auto-Fill Metadata**), while **Phases 2–4** expand cleanly onto that foundation.

> [!IMPORTANT]
> **Security & Architecture Principle**: All Gemini API calls will run exclusively in Next.js server-side Route Handlers (`app/api/ai/...`) so `GEMINI_API_KEY` is never exposed to the browser.

---

## Phase 1: Core Gemini Client + AI Auto-Fill Metadata *(Implement First)*

### 1.1 Environment & Dependency Setup
- **Install SDK**:
  ```bash
  npm install @google/genai
  ```
- **Environment Variable** ([.env](file:///d:/PROJECTS/movie_filter/.env)):
  Add your Google AI Studio key:
  ```env
  GEMINI_API_KEY=your_google_ai_studio_api_key
  GEMINI_MODEL=gemini-2.5-flash
  ```
  *(Optional: create a `.env.example` documenting all required keys: `MONGODB_URI`, `CLOUDINARY_*`, and `GEMINI_API_KEY`.)*

### 1.2 Shared Gemini Client & Helpers (`lib/gemini.ts`)
Mirror the singleton/validation pattern in [lib/mongodb.ts](file:///d:/PROJECTS/movie_filter/lib/mongodb.ts):
- Validate `process.env.GEMINI_API_KEY` at call time with a clear error message if missing.
- Instantiate a cached `GoogleGenAI` client (`new GoogleGenAI({ apiKey })`).
- Export a helper `generateStructuredJSON<T>(prompt, responseSchema, options?)` using:
  - Default model: `process.env.GEMINI_MODEL || "gemini-2.5-flash"` (fast, low-latency, supports strict `responseSchema`).
  - `config.responseMimeType = "application/json"` and `config.responseSchema` (using `Type` from `@google/genai`) so responses strictly match [types/content.ts](file:///d:/PROJECTS/movie_filter/types/content.ts).
  - Normalized error handling (rate-limit `429`, invalid key `401`/`403`, malformed JSON fallback).

### 1.3 Auto-Fill API Route (`app/api/ai/autofill/route.ts`)
- **Endpoint**: `POST /api/ai/autofill`
- **Request Body**: `{ title: string; type?: ContentType }`
- **Behavior**:
  1. Validate `title` is non-empty.
  2. Call `generateStructuredJSON` with a schema aligned to [IContentBase](file:///d:/PROJECTS/movie_filter/types/content.ts#L24-L45) and [movie.ts](file:///d:/PROJECTS/movie_filter/models/movie.ts):
     - `title` (canonical title)
     - `type` (`"movie" | "series" | "anime" | "tv"`)
     - `genres` (`string[]`)
     - `cast` (`string[]` — top 4–6 main cast/voice actors)
     - `originalLanguage` (`string`)
     - `countryOfOrigin` (`string`)
     - If movie: `releaseDate` (`YYYY-MM-DD`), `runtime` (minutes as integer)
     - If series/anime/tv: `seasons` (`Array<{ seasonNumber, name, numberOfEpisodes }>`)
  3. Note on posters: LLMs cannot reliably guarantee live image URLs (and hallucinated URLs would fail in Cloudinary upload), so `posterImage` will remain user-provided via [ImageUpload.tsx](file:///d:/PROJECTS/movie_filter/app/utilities/ImageUpload.tsx) (or can later be paired with a dedicated metadata/image API like TMDB if desired).
  4. Return `{ success: true, data: ... }` matching existing route conventions in [app/api/movies/route.ts](file:///d:/PROJECTS/movie_filter/app/api/movies/route.ts).

### 1.4 UI Integration in Add Content Modal ([AddButton.tsx](file:///d:/PROJECTS/movie_filter/app/utilities/AddButton.tsx))
- Next to the `Title` input inside `AddContentModal`:
  - Add an **"✨ Auto-Fill"** button (disabled when `title.trim()` is empty or while AI request is loading).
  - Show an inline loading spinner and clear error banner if lookup fails.
  - On success, populate: `type` (optional or if user confirms), `genres` (comma-joined), `cast` (comma-joined), `originalLanguage`, `countryOfOrigin`, and either `releaseDate` + `runtime` (for movies) or `seasonEpisodes` (for series/anime/tv).
  - Keep all fields editable so the user can review/tweak before clicking **Save Content**.

---

## Phase 2: Natural-Language Watchlist Search & Filtering

### 2.1 Backend Search Route (`app/api/ai/search/route.ts`)
- **Endpoint**: `POST /api/ai/search`
- **Request Body**: `{ query: string }`
- **Approach** (works cleanly with MongoDB via [Content](file:///d:/PROJECTS/movie_filter/models/movie.ts#L117-L118)):
  - Fetch compact watchlist summaries from MongoDB (`_id`, `title`, `type`, `genres`, `cast`, `originalLanguage`, `countryOfOrigin`, `watchingState`, `runtime`, `numberOfSeasons`, `seasons` episode totals).
  - Ask Gemini with `responseSchema` to return `{ matchedIds: string[], explanation: string }` matching the natural-language query (e.g., *"short sci-fi movies under 2 hours"*, *"unwatched Japanese anime with 1 season"*).
  - Return the matched IDs (or empty array) plus a short explanation string.

### 2.2 UI Integration ([Header.tsx](file:///d:/PROJECTS/movie_filter/app/utilities/Header.tsx), [DashboardClient.tsx](file:///d:/PROJECTS/movie_filter/app/dashboard/DashboardClient.tsx), [ContentGrid.tsx](file:///d:/PROJECTS/movie_filter/app/utilities/ContentGrid.tsx))
- Add an **"AI Search"** toggle/button inside the search bar in `Header.tsx`:
  - Standard typing continues instant client-side filtering in `ContentGrid.tsx`.
  - Pressing Enter in AI mode (or clicking **Ask AI**) calls `/api/ai/search` and passes `aiMatchedIds` + `aiExplanation` into `ContentGrid.tsx` to filter displayed cards with a dismissible chip.

---

## Phase 3: AI Recommendations

### 3.1 Recommendations Route (`app/api/ai/recommend/route.ts`)
- **Endpoint**: `POST /api/ai/recommend`
- **Request Body**: `{ mode: "from_watchlist" | "discover_new"; mood?: string; contentType?: ContentType }`
- **Behavior**:
  - Query user's `Content` collection to summarize watched favorites, active series, and pending items (also avoiding suggesting duplicates already in MongoDB).
  - **`from_watchlist`**: Rank top 3–5 items from `watchingState: "pending"` (or paused `"watching"`) with personalized reasons.
  - **`discover_new`**: Suggest 3–5 *new* titles not in the watchlist, returning structured metadata compatible with [IContentBase](file:///d:/PROJECTS/movie_filter/types/content.ts#L24-L45) so the user can add any suggestion in one click.

### 3.2 UI Integration
- Add a **"✨ AI Picks"** button in [Header.tsx](file:///d:/PROJECTS/movie_filter/app/utilities/Header.tsx) (or `ContentGrid.tsx` header) opening a sleek dark-themed recommendation modal/drawer matching the `#0a0a0a` / `#3A0CA3` design system.
- Include quick mood chips (*"Quick watch"*, *"Mind-bending"*, *"Comfort"*) + custom prompt input, and a **"+ Add to Watchlist"** button on new discoveries that calls `POST /api/movies`.

---

## Phase 4: CSV Import Smart Enrichment

### 4.1 Batch Enrichment Route (`app/api/ai/enrich-csv/route.ts`)
- **Endpoint**: `POST /api/ai/enrich-csv`
- **Request Body**: `{ items: Partial<IContentBase>[] }` (only rows missing required fields such as `genres`, `originalLanguage`, `countryOfOrigin`, `releaseDate`/`runtime`, or `seasons`).
- **Behavior**:
  - Process rows in small batches (e.g., 5–10 items per Gemini request) using structured JSON output to fill *only missing fields*, never overwriting values already present in the CSV.

### 4.2 UI Integration ([CsvImport.tsx](file:///d:/PROJECTS/movie_filter/app/utilities/CsvImport.tsx))
- In the `"parsed"` preview phase (when `errorCount > 0` due to missing metadata fields like *"Missing genres"*, *"Missing runtime"*, *"Missing season/episode data"* from [mapCSVToContent](file:///d:/PROJECTS/movie_filter/lib/csvParser.ts#L362-L444)):
  - Add an **"✨ Enrich Missing Fields with AI"** button above the preview table.
  - Re-run validation on enriched rows so previously errored rows transition from ❌ to ✅ before calling `/api/import`.

---

## Planned File Changes (Phase 1 Scope)

| Action | File | Purpose |
|---|---|---|
| Modify | [package.json](file:///d:/PROJECTS/movie_filter/package.json) | Add `@google/genai` dependency |
| Modify | [.env](file:///d:/PROJECTS/movie_filter/.env) | Add `GEMINI_API_KEY` (and optional `GEMINI_MODEL`) |
| Create | `lib/gemini.ts` | Singleton `GoogleGenAI` client + `generateStructuredJSON` helper |
| Create | `app/api/ai/autofill/route.ts` | `POST` endpoint returning structured content metadata for a title |
| Modify | [app/utilities/AddButton.tsx](file:///d:/PROJECTS/movie_filter/app/utilities/AddButton.tsx) | Add **✨ Auto-Fill** button, loading/error states, and form hydration |

---

## Verification Plan

### Phase 1 Verification
1. **Type & Lint Check**: Run `npm run lint` and `npx tsc --noEmit` after installing `@google/genai` and creating Phase 1 files.
2. **Build Check**: Run `npm run build` to ensure server/client boundaries (no `GEMINI_API_KEY` or Node SDK imported into `"use client"` components).
3. **API Smoke Test**: Test `POST /api/ai/autofill` with both a movie (e.g., `Inception`) and an anime/series (e.g., `Attack on Titan`) and confirm JSON matches [types/content.ts](file:///d:/PROJECTS/movie_filter/types/content.ts) and passes Mongoose validation when saved via `POST /api/movies`.
4. **UI Manual Check**: Open `/dashboard`, click **Add Content**, enter a title, click **✨ Auto-Fill**, verify fields populate accurately, and save to MongoDB.
