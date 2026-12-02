# 03 — PIPELINE DE GENERACIÓN COMPLETO: etapas reales y flujo

**Auditoría forense integral AICF V5.2 — 2026-12-02. Solo lectura.**
**Regla de esta auditoría: no se inventó ninguna etapa; todas las que siguen están ejecutadas por código citado.**

---

## 1. Rutas API reales (36 montadas bajo `src/app/api`)

### Entradas de generación (con guards)

| Ruta | Método | Archivo | Guards / función |
|---|---|---|---|
| `/api/generate-course` | POST | `src/app/api/generate-course/route.ts:645` | **Entry point real.** (1) `checkGenerationAuthFromHeaders` (WP1 GAP-03, token `AICF_GENERATION_AUTH`, timing-safe) `:657`; (2) `evaluateFreeOnlyRoutingForGeneration` (FREE_ONLY fail-closed, 409) `:677`; (3) Zod `generateSchema` `:697`; (4) `resolveModuleSelection` WP2.1 `:720`. Ejecuta `CourseWorker.run()` + fases post-hoc + release. `maxDuration=600` |
| `/api/bff/generate-course` | POST | `src/app/api/bff/generate-course/route.ts:39` | Proxy del dashboard: `checkOrigin` (allowlist loopback) → sesión HttpOnly `aicf-session` generation-capable (WP7) → invoca IN-PROCESS con header del servidor (el token nunca llega al navegador) `:107-119` |
| `/api/improve/apply` | POST | `src/app/api/improve/apply/route.ts:248` | Segunda entrada: snapshot `v{N}` → re-ejecuta `CourseWorker.run()` con brief original + instrucción → re-extracción → release `origin:'improve'`. Mismos guards `:59-65`. Modo revert |
| `/api/jobs/[jobId]/resume` | POST | `src/app/api/jobs/[jobId]/resume/route.ts:33` | **Re-ejecución completa** con clave de idempotencia nueva `resume-{jobId}-{ts}` (`:82-84`); solo estados `failed|paused` |
| `/api/improve` | POST | `src/app/api/improve/route.ts:139` | Solo clasifica (sin LLM, sin mutación) |
| `/api/module-recommendation` | POST | `src/app/api/module-recommendation/route.ts:45` | Preview read-only de recomendación AUTO de módulos (WP2.1) |

### Jobs (polling)

`/api/jobs` (GET, guard `GenerationAuthGuard`), `/api/jobs/[jobId]` (GET, detalle + diario WP6 + presupuesto F1), `/api/bff/jobs` (GET, proxy polling cada 4s).

### Curso / producto

| Ruta | Método | Función |
|---|---|---|
| `/api/course/[id]` | GET | Manifest + archivos + resumen alignment |
| `/api/course/[id]/delivery` | **GET (read-only)** / **POST (rebuild)** | GET: `readDeliveryStatus` (nunca reconstruye, `delivery/route.ts:91-122`). POST: `rebuildDeliveryPackage` con gates P22 T2 (curso completed sin REJECT → 409) y F4B.4 R2 (revisiones activas → 409 + lock), `route.ts:128-159`, `_shared/delivery-service.ts:115-152`. Auth: `authorizeDirectRequest` (GenerationAuthGuard PRIMERO + Origin cross-origin → 403 incluso con token) `:66-85` |
| `/api/course/[id]/delivery/preview` | GET | Sirve `delivery/index.html` con CSP estricta (`preview/route.ts:60-61`) para iframe sandbox; read-only |
| `/api/course/[id]/releases` | GET | Registry `release.json` (revisiones, eventos, zipChecks, gateClassification); `?revision=N` → `verifyRevisionIntegrity` |
| `/api/course/[id]/review` | GET/POST | GET: estado. POST: `APPROVED`→authorize (checklist V1-V6); `REJECTED`→reject; `PUBLISHED`→**503 bloqueado** (sin autenticación real, `review/route.ts:113-126`) |
| `/api/course/[id]/artifact` | GET | (1) `?file=*.zip` → distribución comercial: SOLO revisión PUBLISHED verificada; `CommercialDistributionGate` (kill-switch `AICF_COMMERCIAL_DISTRIBUTION` OFF→503; sin principal autenticado→403) `:67-115`. (2) Otros archivos → preview QA con gate P22 `:129-136` |
| `/api/course/[id]/premium16` | GET | Envuelve `evaluatePremiumRubric16` |
| `/api/course/[id]/pricing` | GET | `recommendPrice` (PricingRecommendationEngine, 21 países) |
| `/api/course/[id]/commercial-readiness` | GET | `evaluateCommercialReadiness` |
| `/api/course/[id]/learning-design` | GET/POST | WP2.2: revisión y aprobación/rechazo del diseño de aprendizaje |
| `/api/course/[id]/curriculum-blueprint` | GET/POST | WP2.3: materializa (determinista) el blueprint; POST registra decisión (`curriculum-blueprint-approval.json`) |
| `/api/course/blueprint` | GET | `generateCourseBlueprint` (CourseBlueprintEngine) |
| `/api/courses`, `/api/course-versions`, `/api/countries` | GET | Catálogos (países: 54 del extended, SIN consumidor de UI) |

### BFF sesión / delivery

`/api/bff/session` (GET/POST/DELETE — login operador timing-safe, promueve a generationCapable), `/api/bff/delivery/[courseId]` (GET estado / POST rebuild con sesión generation-capable; consume el MISMO `delivery-service.ts`), proxies BFF de learning-design/curriculum-blueprint/improve.

### Otras

`/api/providers/status|diagnostic|routing/apply` (esta última con `PoolMutationGuard` y hallazgo conocido: sin autenticación HTTP), `/api/internal/telemetry/{events,await}`, `/api`.

**Notas:** (1) NO existe `/api/course/[id]/jobs`. (2) Los 25 `route.ts` bajo `src/lib/runtime/**` NO son rutas Next (Next solo monta `src/app/**`) — ver doc 07. (3) `JobEngine.ts` (Sprint 3, 10 stages, in-memory) **no tiene consumidores** — NO es el pipeline de producción.

---

## 2. Orquestación real (quién llama a quién)

```
Operador (dashboard) ──POST──▶ /api/bff/generate-course (Origin + sesión generation-capable)
   └─in-process─▶ POST /api/generate-course (auth + FREE_ONLY + Zod + WP2.1)
        └─▶ new CourseWorker().run(jobRequest)            [FROZEN #7]
        ◀─ { job, artifacts[] }
        ├─ 1. persistArtifact (TODOS a disco)                       route.ts:822-846
        ├─ 2. AlignmentEngine → alignment-map.json                  route.ts:848-876
        ├─ 3. QuizObjectiveIdFixer + rebuild alignment (V28 P2)     route.ts:914-976
        ├─ 4. Re-evaluación PremiumQualityGate post-hoc (FASE 65, presupuesto F1) :1111-1136
        ├─ 5. Re-run evaluateCourseQuality (V30, merge worst-of)    :1257-1297
        ├─ 6. Manifest final del route                              :1427-1467
        └─ 7. RELEASE si baseStatus==='completed':
             ├─ job failed → failure manifest (F1 S-2) + recordFailedJobRelease (BLOCKED audit-only, SIN ZIP) :1484-1594
             └─ si no → CourseReleaseService.evaluateAndPackage() B1–B12 :1597
```

**Nombres EXACTOS de etapas del job** (`CourseJobStore.ts:35-37`, `STAGE_ORDER`):
`research → curriculum → modules → lessons → assessment → slides → quality → documents → export → finish`
Estados: `pending|queued|running|retrying|paused|completed|failed|cancelled` (`:39`).

---

## 3. Tabla de etapas (entrada/salida/servicio/modelo/validación/errores/tests)

| # | Etapa | Servicio (archivo) | Entrada → Salida | Modelo | Validación | Manejo de errores | Tests |
|---|---|---|---|---|---|---|---|
| 0 | Contrato módulos | `ModuleSelectionContract.ts` (route `:720`; worker `CourseWorker.ts:384,409-413`) | Brief (AUTO/MANUAL) → `module-selection.json` | — (determinista) | fail-closed `module_selection_missing/invalid` ANTES de presupuesto/research | abort | WP21-ModuleSelectionContract, WP21-WorkerFailClosed, WP21-ModuleSelection |
| 0b | Presupuesto F1 | `LLMCallBudget.ts` (`CourseWorker.ts:432-435`) | jobId → registro (200 llamadas, `LLMCallBudget.ts:83`) | — | fallo de registro → abort antes de proveedor | abort `llm_budget_registration_failed` | LLMCallBudget, F1-C9-PostHocBudget |
| 1 | `research` | `ResearchAcquisitionService.ts` + `TavilyResearchProvider` (`CourseWorker.ts:492-547`) | brief → `research.json` (procedencia: url, provider, retrievedAt, hash) | **Tavily** (search+extract; SIN Wikipedia; SIN fallback) | `FAILED` o `evidence.length===0` → abort `research_acquisition_failed` | abort fail-closed (ResearchEngine FROZEN quedó FUERA de producción) | S1-Acquisition, WP3-ResearchBoundary (24/24), 5ER4-ResearchContextAudit |
| 2 | KnowledgeBase | `KnowledgeBase.ts` (`:552-570`) | keyFacts → `knowledge-base.json` | — | no bloqueante | no fatal | — |
| 3 | `curriculum` (planning) | `AgentCoordinator.ts` (`:578-595`) | topic, módulos, research → plan de coordinación (solo logs) | alias `aicf-default` | no bloqueante | no fatal | — |
| 3c | Assets | `AssetGenerator.ts` (`:600-622`) | title/description/locale → `asset-{type}.{format}` | — | no bloqueante | no fatal | — |
| 4a | `curriculum` (spec-first) | `CurriculumPlanner.ts` `plan()` (`:651-678`) | goal/audience/country/level/duration/effectiveModuleCount → `CurriculumSpecification` | alias (temp 0.4, 8,192) | Zod `CurriculumSpecSchema` (`:164-174,701`); fail-closed `plan()===null` → `curriculum_generation_failed` (`:686-691`); `modules.length !== effectiveModuleCount` → `module_count_mismatch` (`:692-697`) | abort + failure manifest + `curriculum-generation-failure.json` durable (`CurriculumPlannerFailureDiagnostics.ts:59,350-383`) | WP21-CurriculumPlanner-Contract, WP1-CurriculumTruncation, CurriculumPlannerDiagnostics, WP23-CurriculumBlueprint |
| 4a' | WP2.2 diseño | `LearningDesignBuilder.ts` (`:750`) | spec → `learning-design.json` (outcomes medibles + evidencia + rúbrica 4 niveles, determinista US$0) | — | `LearningDesignError` → abort `learning_design_*` (fail-closed R1) | abort | WP22-LearningDesign, WP22-LearningDesignApproval, WP22-FrozenProtection |
| 4b | `lessons` | `ContentGenerationService.generateFromSpec` envolviendo **ContentGenerator (FROZEN)** (`:780-830`) | spec + research + knowledge + asesor + país → `lesson-N.md`, `course.md`, telemetría/lección | lecciones: política WP4 (hoy alias; auth → DeepSeek); pacing 12s | Zod `ContentGenResultSchema` (`:176-182,802`); fail-closed 5E-R3 P1: fallback NUNCA aceptado; lección obligatoria fallida → `lessons:[] + 'FAILED'` → abort `no_lessons_generated` (`:795-800`); gate finishReason WP1; completitud `QualityChecks.analyzeCompletenessDefects` | abort; `lesson-generation-failure.json` durable (`LessonGenerationFailureDiagnostics.ts:166,356`) | WP1-LessonTruncation, F46.2-LessonReasoningEffort, F46.3-LessonModel, 5ER3-P1-FallbackIntegrity, 5ER4-FailureDiagnostics, WP5-ChunkingAndGroupPlanning |
| 4c | Actividades | `ActivityGenerator.ts` (`:845-849`) | spec + lessons → `activities.json` (5 tipos deterministas por Bloom) | — | no bloqueante | no fatal | Fase32-3-GoldenActivityQuality, Fix15CognitiveValidity |
| — | Consistencia | `ConsistencyEngine.ts` (`:917-936`) | courseMarkdown → `consistency-report.json` | — | no bloqueante | no fatal | — |
| 5 | `assessment` | ContentGenerator (FROZEN) `generateAssessment→WithRegeneration→Batched` (LOTE 5C) (`:1069-1087`); ShortAnswer: `ShortAnswerGenerator`+`Regenerator` máx 3 (`:1104-1181`); cobertura multimodal (`:1243-1247`) | objetivos del spec + blueprint (`AssessmentBlueprint.buildAssessmentBlueprint` + `blueprintToPromptContext`) + política de modalidad (`AssessmentModalityPolicy.applyModalityPolicy`) → `quiz.json`, `assessment-report.json`, `short-answer-tasks.json` (judge NO invocado), `coverage-report.json` | alias `aicf-default` | `AssessmentValidator.validateAssessment`; objectiveIds exactos por batch; duplicados rechazados; truncamiento → split; transport error PROPAGA (LOTE 5B); sin placeholder | **FATAL**: `assessment_generation_failed` + `assessment-failure.json` causa-raíz (`:245-330,1263-1289`) | Fix12-17 (6), LOTE5C-AssessmentBatching, AssessmentModalityPolicy (13), Fase29RoutingContract, Fase29ShortAnswerIntegration, QuizObjectiveIdFixer |
| 5b | Gate contenido | `ContentQualityGate.ts` (`:1304-1343`) | spec+content+activities+assessments+research → `content-quality-report.json` (D1/D2 BLOCKER, D3 WARNING) | — | REJECT alimenta `courseQualityStatus` | no fatal aquí | I1-Completeness, Fase32-1-ProductAcceptance, EvaluateStructuralContract |
| 6 | `slides` | ContentGenerator.generateSlides (`:1348-1362`) | topic → `presentation.html` (si contentTypes incluye 'presentation') | alias | no bloqueante | no fatal | — |
| 7 | `quality` | `QualityGates.validate` + **PremiumQualityGate (FROZEN)** + auto-repair (`:1367-1534`); `FactCheckService` 8 claims (`:1385-1407`) | courseMd/lessons/factCheck → `quality-report.json` (gates A/B/C/F), `fact-check-report.json` | alias (Gate F = LLM-as-Judge, umbrales 90/80, `PremiumQualityGate.ts:83-93`) | gates A estructura, B profundidad ≥85, C alignment ≥90, F Judge | no fatal (reparación best-effort); QM autoritativo = post-hoc del route (`CourseWorker.ts:1414`) | Fase32-2-PedagogicalQuality, Fase30-5B-PedagogicalAudit, Fase32-4/5, G-Grounding, D1-Grounding |
| 8 | `documents` | ContentGenerator.generateDocument (`:1539-1559`) | topic + lessons reales → `workbook.md`, `teacher-guide.md` (deterministas, extracción de lecciones) | — (determinista) | no bloqueante | no fatal | — |
| 8b | Storyboard | `StoryboardGenerator.ts` (`:1564-1604`) | courseId/theme/locale(CountryEngine) → `storyboard.json` | — | sin lecciones → throw capturado | no fatal | Fase32-3 |
| 8c | Imágenes | `ImageGenerator.generateBatch` (`:1609-1640`) | prompts visuales del storyboard → `image-concept-N.{png,svg,…}` + `diagram-N.svg` (Kroki) | cadena Cloudflare→StableHorde→HF→Pollinations→SVG local | no bloqueante | no fatal | **SIN TESTS** (ver doc 05) |
| — | Inyección refs | `injectImageRefsIntoLessonArtifacts` (`:1653-1668,2062-2090`) | imágenes + lessons → lesson-N.md mutados con `![alt](assets/…)` | — | idempotente | no fatal | sin tests |
| 8d | Presentación interactiva | `InteractivePresentationEngine.build` (`:1673-1691`) | storyboard + images + theme → `interactive-presentation.html` (autocontenido) | — | no bloqueante | no fatal | — |
| 9 | `export` | `ExportEngine.exportAll` (`:1696-1712`) | courseMarkdown + quiz → `course.{md,html,html-interactive,docx,pdf,pptx,json,xml,xapi,moodle,canvas}` | — (determinista) | no bloqueante | no fatal | Fase30-5C-ArchitectureClosure |
| 10 | Runtime M09 | **DESHABILITADO** (`:1715-1725`) | — | — | — | — | — |
| 11 | `finish` | `CourseQualityGate.evaluateCourseQuality` + ADN comercial (`:1735-1925`) | contentQuality + coverage + premium + generationMode/fallbackPct reales → `course-quality-report.json`; `manifest.json` (pricing/salesMetadata/qm/moduleSelection/learningDesign/commercialReadinessScore); dual-write `Cursos/{id}/versions/v{N}/` (`:1927-1934`) | — | REJECT o premium REJECTED → **job status='failed'** (`:1948-1958`) | fail-closed honesto | 5ER3-P1-RouteQualityReport, Fase32-Acceptance |

### Post-worker (route) y release B1-B12

Release (`CourseReleaseService.evaluateAndPackage`): B1 lock → B2 revisión rN+1 → B3 materializar → B4 pin manifest (sha256) → **B5 buildHTML5LearnerPackage → `delivery/`** → B6 `DeliveryPackageValidator` (10 checks) → B7 digests (allowlist) → B8 PremiumRubric16 (16 dims + 13 hard gates, 7 obligatorios) + CommercialReadiness (9 dims ≥70) fail-closed → B9 snapshot `versions/rN/` (tmp+rename+verify) → **B10 ZIP desde snapshot** (`{courseId}-rN.zip`) → B11 PACKAGED → B12 mirror manifest.

---

## 4. Diagrama de flujo REAL (Mermaid)

```mermaid
flowchart TD
    UI["Dashboard (generate.tsx)"] --> BFF["POST /api/bff/generate-course<br/>(Origin + sesión generation-capable)"]
    BFF -->|in-process + header servidor| RT["POST /api/generate-course"]
    RESUME["POST /api/jobs/:jobId/resume<br/>(re-ejecución, clave nueva)"] --> W
    IMPR["POST /api/improve/apply<br/>(re-run worker)"] --> W
    RT --> G1["GenerationAuthGuard :657"] --> G2["FreeOnlyRoutingGuard :677"] --> G3["Zod :697"] --> G4["WP2.1 módulos :720"]
    G4 --> W["CourseWorker.runPipeline — FROZEN #7"]
    W --> S0["module-selection.json :409"] --> S0B["Presupuesto F1 :433"]
    S0B --> S1["STAGE research (Tavily)<br/>→ research.json :544"]
    S1 --> S2["knowledge-base.json :565"] --> S3["AgentCoordinator :580"] --> S3C["asset-* :607"]
    S3C --> S4A["CurriculumPlanner.plan<br/>fail-closed :663"] --> W22["learning-design.json :750"]
    W22 --> S4B["STAGE lessons<br/>ContentGenerationService + ContentGenerator FROZEN<br/>premiumLesson → lesson-N.md, course.md :784"]
    S4B --> S4C["activities.json :845"] --> CONS["consistency-report.json :919"]
    CONS --> S5["STAGE assessment<br/>blueprint + modality policy + batched<br/>→ quiz.json, short-answer-tasks.json,<br/>coverage-report.json :1069-1247"]
    S5 --> S5B["content-quality-report.json :1314"]
    S5B --> S6["STAGE slides :1351"] --> S7["STAGE quality<br/>QualityGates + PremiumQualityGate FROZEN<br/>+ auto-repair + FactCheck :1370-1523"]
    S7 --> S8["STAGE documents :1548"] --> S8B["storyboard.json :1575"]
    S8B --> S8C["image-concept-N + diagram-N :1621<br/>+ inyección refs en lesson-N.md :1661"]
    S8C --> S8D["interactive-presentation.html :1678"]
    S8D --> S9["STAGE export<br/>course.{md,html,json,pdf,pptx,xml,…} :1702"]
    S9 --> S10["Runtime M09 — DESHABILITADO :1715"]
    S10 --> S11["STAGE finish<br/>course-quality-report.json :1735<br/>manifest.json :1863<br/>REJECT ⇒ failed :1951"]
    S11 --> P1["persistArtifact :837"] --> P2["alignment-map.json :860"]
    P2 --> P3["QuizObjectiveIdFixer :914"] --> P4["PremiumQualityGate post-hoc (F1) :1116"]
    P4 --> P5["evaluateCourseQuality worst-of :1257"] --> P6["Manifest final :1427"]
    P6 -->|"completed"| REL["CourseReleaseService B1–B12<br/>delivery/ + versions/rN/ + ZIP"]
    P6 -->|"failed"| FR["failure manifest + recordFailedJobRelease<br/>BLOCKED audit-only, SIN ZIP :1484-1594"]
    REL --> PREV["GET /delivery/preview (CSP)"] --> VIEW["DeliveryViewer iframe<br/>sandbox=allow-scripts"]
    REL --> ART["GET /artifact?file=*.zip<br/>CommercialDistributionGate 503/403"]
    W -.registra.-> JSDB[("CourseJobStore SQLite<br/>db/course-jobs.db + StageJournal")]
    W -.memoria.-> AR[("CourseArtifactRegistry")]
```

---

## 5. Puntos de persistencia

| Ruta | Contenido | Quién |
|---|---|---|
| `experiments/fase64/courses/{id}/` (override `AICF_COURSE_DATA_DIR`) | TODOS los artefactos del curso (research, knowledge, module-selection, learning-design, lesson-N.md, course.md, activities, quiz, assessments, reports, storyboard, imágenes, presentation, exports, alignment-map, manifest, failures) | `FilesystemCourseStore.ts:32-36`; route `:822-846` |
| `…/{id}/delivery/` | **Paquete HTML5 del estudiante** (ver doc 05) | `HTML5LearnerPackageBuilder.ts:345-356` |
| `…/{id}/versions/r{N}/` | Snapshot inmutable del release + ZIP | `CourseReleaseService.ts:1173-1194,1246-1247` |
| `…/{id}/release.json` | Registry autoritativo (append-only) | `ReleaseRegistry.ts:8` |
| `Cursos/{id}/versions/v{N}/` (env `COURSE_STORAGE_DIR`) | Manifest versionado (dual-write) | `FilesystemCourseStore.ts:192-209`; `CourseWorker.ts:1927` |
| `db/course-jobs.db` (env `AICF_JOBS_DB_PATH`) | Jobs durables + diario | `CourseJobStore.ts:186-190`; `journal/StageJournal.ts:58-64` |
| `db/llm-budget.db` (env `LLM_BUDGET_DB_PATH`) | Presupuesto F1 + ledger + telemetría | `LLMCallBudget.ts:16,437-443` |
| `{dataRoot}/_diagnostics/{jobId}/` | Diagnósticos cuando el curso no es resoluble | `LessonGenerationFailureDiagnostics.ts:197-212` |
| (memoria) `CourseArtifactRegistry` | Artefactos con sha256/sizeBytes; la ruta los vuelca al final | `CourseArtifactRegistry.ts:23-44` |

**Nota:** los artefactos SOLO llegan a disco cuando `/api/generate-course` (o improve/apply) los vuelca tras `worker.run()`; el worker solo registra en memoria + job store. En el sandbox NO existe ningún curso generado (solo 4 `curriculum-generation-failure.json`).

---

## 6. ¿Qué contiene el paquete entregable y cómo llega al estudiante?

**El paquete** = árbol `delivery/` autocontenido (SPA + lecciones + assets + quiz + slides + metadatos; detalle en doc 05). **El ZIP comercial** se construye SOLO desde el snapshot verificado (`versions/rN/`) con allowlist (`ReleaseAllowlist.ts:48-131`): archivos raíz exactos (manifest pineado, course.md/json, activities, quiz, short-answer-tasks, alignment-map, research) + `lesson-{N}.md` + assets + **todo `delivery/**`**. Denegado por defecto: reportes QA, release.json, versions/, v{N}/, ZIPs viejos, temporales, exports (course.pdf/pptx/html).

**Flujo al estudiante:** (1) Preview: `/delivery/preview` con CSP `default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; img-src data:` (`preview/route.ts:60-61`) embebido en `<iframe sandbox="allow-scripts">` SIN allow-same-origin (`master-productization.tsx:1086-1092`). (2) DeliveryPanel: GET/POST por BFF. (3) ZIP: solo con `releaseResult.status==='PACKAGED'` y tras `CommercialDistributionGate` (hoy cerrado a propósito — decisión 8: publicación manual del operador).

---

## 7. Bloqueo estructural: Resume durable vs CourseWorker FROZEN #7

`docs/implementation/R5-WP6-RESUME-CHECKPOINT-BLOCKER.md` (2026-12-01):

- `CourseWorker.ts` es FROZEN #7 (blob `37f6878c…` — verificado 8/8 en esta auditoría). El pipeline es **lineal monolítico**: el estado intermedio (`researchResult`, `curriculumSpec`, `contentGenResult`) vive en variables locales; **cero escrituras de `checkpoint`** en el archivo.
- `CourseJobStore.create()` inicializa `checkpoint: {stage:'research', data:{}}` y **ninguna ruta de producción lo vuelve a escribir** — el checkpoint expuesto está siempre vacío.
- `CourseJobStore.resume(id)` existe pero solo cambia de estado (`paused→running`) sin restaurar datos, sin callers en producción; `VALID_TRANSITIONS` prohíbe `failed→running` (`CourseJobStore.ts:41-50`).
- `CourseArtifactRegistry` en memoria sin dedupe → re-entrada duplicaría artefactos.
- **Consecuencia:** `POST /api/jobs/[jobId]/resume` es una re-ejecución completa honestamente etiquetada. La continuación durable requiere excepción FROZEN autorizada o re-arquitectura (~10 fronteras de etapa, `R5-WP6:51-88`).
- **BLOQUEADO** — no se modificó nada (regla FROZEN).

Otros bloqueos/limitaciones del pipeline: publicación/descarga comercial cerrada por decisión de producto; QM autoritativo duplicado (worker pasa `courseDir: undefined` a propósito — el autoritativo es el post-hoc, `CourseWorker.ts:1414`); suite no 100% hermético en filesystem (tests dejan cursos en `experiments/fase64/courses/`, defecto documentado `AGENTS.md:64-68`); `POST /api/providers/routing/apply` sin autenticación HTTP (hallazgo referenciado en `releases/route.ts:51-54`); baseline ~28 fallos + tsc ~353 errores de clases conocidas bun:test/bun:sqlite (`AGENTS.md:104-107`).

---

*Continúa en `04_CURRICULUM_RUBRICAS_EVALUACIONES.md`.*
