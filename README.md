# BALLIT - Stadium Living Organism Control Plane
### FIFA World Cup 2026 GenAI Stadium Operations Challenge Entry

BALLIT is a full-stack, voice-first companion and operational intelligence console that treats a stadium as a single living organism rather than isolated admin panels. It serves fans, volunteers, and command organizers through different lenses of the exact same neural telemetry.

---

## Vertical & Approach
* **Living Organism Metaphor:** Instead of standard sidebar navigations and generic grids, BALLIT visualizes stadium status via a pulsing, breathing, radial SVG map representing the stadium's "nervous system."
* **Role-Specific Lenses:**
  * **Fans Lens:** An ambient voice-first orb companion that speaks in multiple languages (via native SpeechSynthesis) and lights up green/blue vector "nerve pathways" on the map.
  * **Volunteer Staff Lens:** Translates raw sensors into tactile beats-per-minute (BPM) pulse rates, guiding volunteers in real time with crowd-redirect orders.
  * **Command Organizer Lens:** Surfaced operational briefings, alerts, and dispatch instructions that translate anomalies into high-value incident summaries.

---

## Architecture
* **Full-Stack Express + Vite:** A custom TypeScript Express backend (`/server.ts`) sits in front of Vite, handling asset compilation, serving static files, and proxying Gemini queries securely.
* **Modern @google/genai SDK:** All AI-powered processing utilizes the latest Google GenAI SDK (`@google/genai`), implementing server-side queries on `gemini-3.5-flash` with robust, structured JSON schemas.
* **Lightweight State Engine:** Follows clean state practices by managing state locally through React Hooks (`src/App.tsx`), maintaining high performance and direct state propagation without bulky boilerplates.

---

## Code Quality
* **Strict TypeScript Type-Safety:** Zero occurrences of `any` types. Strict TS typings for all stadium telemetry snapshotted datasets (`src/types.ts`).
* **Self-Documenting JSDoc Comments:** Every exported service function, agent, and schema declaration includes detailed JSDoc documentation (e.g., `runNavigatorAgent` in `src/agents/navigatorAgent.ts`).
* **ESModule Compliance:** Configured CJS compilation via Esbuild (`package.json`) to safely bundle backend files and completely prevent common Node ESModule import path issues.

---

## Security
* **Zero Client-Bundle Leaks:** The Gemini API key remains strictly on the server side (`/server.ts`). The client has no key reference.
* **Input Sanitization Pipeline:** All queries are filtered through `sanitizeUserInput` (`src/lib/sanitize.ts`), cleansing unsafe characters, truncating long strings, and neutralizing prompt injections.
* **Defensive Rate Throttling:** Calls are rate-limited via `TokenBucketRateLimiter` (`src/lib/rateLimiter.ts`), protecting endpoints with a strict global bucket (`globalGeminiRateLimiter`).
* **Security Guidelines:** Documented in full detail within `/SECURITY.md`.

---

## Efficiency
* **Low-Latency Gemini-3.5-Flash:** Built around the fastest low-latency text model to power conversational voice replies.
* **Strict Structured JSON Mode:** Employs Gemini's native `responseSchema` (JSON Mime-type) across all agents to avoid messy, inefficient string parsing and token wastage.
* **Client-Side Telemetry Snapshotting:** Only requests telemetry data upon scenario switches, caching state in local React state to prevent redundant queries.

---

## Testing
* **Vitest Suite Execution:** Comprehensive test suite in `src/tests/ballit.test.ts` with 9 passing unit/integration tests running under 500ms (`npm run test`).
* **Covered Units:**
  * Input Sanitizer: Alphanumeric assertions, safe punctuation translation, and length limits.
  * Adversarial Sanitizer Guard: Prompt-injection blocking.
  * Token-Bucket Rate Limiter: Capacity thresholds and token consumption.
  * Telemetry Generator: Core 32-node telemetry and health score assertions.
* **Mocked Integration:** Navigator Agent mock testing asserting correct path state translation from structured JSON outputs.

---

## Accessibility
* **WCAG 2.2 AA Compliance:** Designed with proper semantic markup, persistent focus indicators, and strict high-contrast color choices.
* **Sensory Mode (Dampened Motion):** A "Sensory Mode" toggle disables CSS breathing keyframes and concentric radial map pulses (`src/index.css`), satisfying `prefers-reduced-motion` safety criteria.
* **Aural Announcements:** Employs designated ARIA live regions (`role="status"`, `aria-live="polite"`) to announce telemetry alerts, spoken subtitles, and loading states to screen readers.
* **Native Speak Synthesis & Voice Dictation:** Integrates Web SpeechSynthesis and SpeechRecognition directly, allowing zero-literacy and visually impaired fans to interact hands-free.

---

## Problem Statement Alignment
* **Navigation & Transportation:** Fast route calculation, sector pathways, and travel time estimation (`src/agents/navigatorAgent.ts`).
* **Crowd Management & Operations:** Interactive radial map mapping 32 nodes over 8 gates, mapping densities to volunteer beats-per-minute (BPM) pulse directives (`src/agents/crowdAgent.ts`).
* **Accessibility Assist:** Physical obstruction routing, escalator failure detection, and multilingual native voice outputs (`src/agents/accessibilityAgent.ts`).
* **Sustainability Nudge:** Dedicated green transit options (Meadowlands wind-powered rail, zero-emission electric loop, landscape walking pathways) with proactive nudges to lower the event's carbon footprint.

---

## Assumptions & Scope
* **Sensor & Transit Data:** Artificially generated via `generateStadiumTelemetry` (`src/mocks/stadiumData.ts`) to model real-world World Cup scenarios.
* **AI Processing:** Real, live, full-stack Gemini API queries utilizing the user's secret keys.
* **Credentials:** It is assumed that the user will configure the `GEMINI_API_KEY` under the Settings > Secrets menu in AI Studio.
