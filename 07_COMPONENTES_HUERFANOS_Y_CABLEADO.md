# 07 — COMPONENTES HUÉRFANOS Y CABLEADO: inventario exhaustivo

**Auditoría forense integral AICF V5.2 — 2026-12-02. Solo lectura.**
**Método:** análisis de alcanzabilidad por grafo de imports (estáticos + dinámicos `import()`) desde `src/app/**` (36 rutas montadas) y `scripts/`, con verificación manual de referencias dinámicas, registro por string, `ModuleFactory`, `runtime.manifest.ts`, `AIFactory`, `EngineRegistry`, `RuntimeEngineRegistration`, `WorkerRegistry`. No se marcó huérfano ningún archivo sin verificar referencias indirectas.

---

## 1. Hallazgo estructural central

`src/lib/runtime/` = **421 archivos .ts** (sin tests/baks), 78 subdirectorios.

1. **CourseWorker usa el runtime SOLO como gate:** `getRuntimeService()` (`CourseWorker.ts:451`) solo se consulta `if (!service) fail`; la delegación M09 `service.executeJob(...)` está **comentada/desactivada** (Stage 10, `CourseWorker.ts:1714-1725`, "DISABLED (L12)").
2. **Las fachadas M08/M18/M21 no existen:** se importan dinámicamente de `download/content-intelligence|infrastructure|real-generation/index.js` (`runtime-singleton.ts:63-65`) — **directorios ausentes** del repo y de la entrega → `facadesAvailable=false` → `useBootstrap=false` (`:131-140`) → **el bootstrap y los 9 módulos del manifiesto nunca se instancian**.
3. `AI_RUNTIME_ENABLED` (única otra entrada a la capa runtime, `AIService.ts:26-55`) apagada por defecto.

**Conclusión:** toda la "plataforma runtime" (módulos/stages/pipeline/services) se CARGA pero nunca EJECUTA nada en el flujo real. La cadena viva es: `generate.tsx → BFF → /api/generate-course → CourseWorker (spec-first) → delivery/release`.

**UNPLANNED DEPENDENCY (formato del mandato §14)**
- Archivo: `src/lib/runtime/bootstrap/runtime-singleton.ts:63-65` (fachadas `download/content-intelligence/index.js`, `download/infrastructure/index.js`, `download/real-generation/index.js`).
- Motivo: la capa runtime espera fachadas compiladas que nunca se entregaron ni en la migración ni en los ZIPs.
- Evidencia: import dinámico con catch → `facadesAvailable=false`; `download/` solo contiene el ZIP de entrega integral.
- Riesgo: bajo para el flujo real (degradación elegante a gate-only); alto para la confusión arquitectónica (30% del LOC parece "vivo" pero duerme).
- Alternativas: (a) documentar la desactivación como definitiva y marcar la capa como legacy; (b) regenerar las fachadas; (c) eliminar en una limpieza autorizada.
- Recomendación: (a) ahora; (b)/(c) solo con decisión del operador. **No se modificó.**

---

## 2. Inventario clasificado (A-I)

**A = implementado e integrado · B = parcialmente conectado (cargado/dormido) · C = huérfano/no invocado · D = simulado/mock · E = diseñado no implementado · F = reemplazado/desactivado · G = FROZEN · H = integrado recientemente validado · I = integrado recientemente sin validación suficiente**

| # | Componente | Ruta | Función | Consumidor real | Clase | Trabajo para conectar |
|---|---|---|---|---|---|---|
| 1 | **CoursePipeline core** (81 archivos: CourseWorker, ContentGenerationService, CurriculumPlanner, ResearchAcquisitionService, delivery/, release/, commercial/, exporters/, journal/, blueprint/, chunking/, evaluation/) | `src/lib/runtime/course/**` | Pipeline spec-first FASE 32 | `/api/generate-course` → BFF → dashboard | **A** | — |
| 2 | locale/CountryCatalog + CountryEngine | `locale/` | Catálogo 9 países + contexto | generate.tsx, CourseWorker:1566/1612 | **A** | — |
| 3 | locale/CountryCatalogExtended (54 países) | `locale/CountryCatalogExtended.ts` | +45 países con datos | PricingRecommendationEngine; `/api/countries` (sin consumidor UI) | **B** | Exponer en selector UI vía /api/countries; cambiar CountryEngine a extended |
| 4 | engines/InteractivePresentationEngine | `engines/` | Slides autocontenidos | CourseWorker:1677 | **A** | — |
| 5 | theme/ThemeEngine + ThemeCatalog | `theme/` | Temas WCAG | CourseWorker:1568 | **A** | — |
| 6 | media/MediaGenerator | `media/` | SVG por locale | ImageGenerator/AssetGenerator | **A** | — |
| 7 | stages/ (Cache LRU, Metrics, PromptBuilder, Response, Execution, Validate, Audit, PostProcessing, Policy, Routing — 10 etapas) | `stages/*.ts` | Pipeline interno del RuntimeService | PipelineRegistry→RuntimeService→solo rutas muertas + RuntimeAdapter (flag off) | **B** | Encender `AI_RUNTIME_ENABLED` o invocar `service.execute()` desde un handler vivo |
| 8 | modules/generation (12 arch., Generators+Templates: course/doc/quiz/pres) | `modules/generation/` | Generadores IGenerator | ModuleFactory→manifest (dormido) | **B** | Desplegar facades o arrancar bootstrap sin ellas |
| 9 | modules/m08/m18/m21 (wrappers) | `modules/m08|m18|m21/` | Adaptadores de fachadas | runtime-singleton (facades nunca cargan) | **B/E** | Restaurar `download/*` (no existen) |
| 10 | modules/m08 internos (ContentIntelligenceEngine, ModelSelector, PolicyEngine, ProviderRouter) | `modules/m08/*.ts` | Lógica M08 | Solo el wrapper | **C** | Ídem |
| 11 | modules/workflow (48 arch.: engine, saga, checkpoints, queue, governance, secrets, cache, registry) | `modules/workflow/` | Workflows durables M09 | ModuleFactory (dormido) + bundle.ts→rutas muertas | **B/C** | Requiere bootstrap + entry HTTP real en `src/app/api/runtime/workflow` |
| 12 | modules/course, presentations, quizzes, documents (BusinessModules) | `modules/*/` | createCourse/createQuiz/generateDocument/exportDocument | Registrados en BusinessModuleRegistry (`runtime-singleton.ts:148-158`) pero `executeJob` solo lo llamaba el Stage 10 DESACTIVADO | **B (F en su invocación)** | Re-activar delegación M09 o llamar `executeJob()` — requiere decisión (motivo original de desactivación: sobrescribían artefactos Épica 6, `CourseWorker.ts:1717-1720`) |
| 13 | modules/localization | `modules/localization/` | Plugin i18n "de referencia" (5 frases) | ModuleFactory (dormido) | **B + D** | Sustituir diccionario por Intl + catálogos reales; conectar a delivery |
| 14 | modules/assets, reports, observability | `modules/` | Plugins Sprint 19 | ModuleFactory (dormido) / observability cableado pero bus sin eventos | **B** | Bootstrap |
| 15 | composer/ — LaboratoryEngine, AssessmentEnginePro, SlideBuilderPro, QAPublishEngine, StoryboardEngine, InteractiveEngine (852 LOC) | `composer/*.ts` | Labs interactivos, assessment pro, QA-publish | **NADIE** (0 importers) | **C** | Inyectar en HTML5LearnerPackageBuilder (labs) y PremiumQualityGate (QA) |
| 16 | jobs/JobEngine (Sprint 3, 10 stages research→architecture→…→export, in-memory) | `jobs/JobEngine.ts` | Cola legacy | **NADIE** | **C (F: reemplazado por CourseJobStore WP6)** | Su granularidad de stages es la UX de progreso que el dashboard simula; migrar el shape al StageJournal |
| 17 | pipeline/CoursePipeline (+PipelineState/Stage/StageRegistry, 614 LOC) | `pipeline/` | Orquesta M08-decide + AIFactory 17→7 stages | Solo JobEngine (huérfano) | **C** | Decidir: legacy |
| 18 | AIFactory + RuntimeEngineRegistration + EngineRegistry + CourseOrchestrator (Épica 7/8) | `course/AIFactory.ts` etc. | Fábrica legacy (19 engines registrados `RuntimeEngineRegistration.ts:291-298`) | CoursePipeline/JobEngine (huérfanos) | **C (F: reemplazado por spec-first)** | — |
| 19 | Builders legacy: AssessmentBuilder, QuizBuilder, ExerciseBuilder, SlideBuilder, GuideBuilder | `course/*Builder.ts` | Generadores LLM por etapa | Solo RuntimeEngineRegistration (huérfano); la vía viva usa AssessmentBlueprint/ContentGenerator/StoryboardGenerator | **C (F)** | — |
| 20 | course/agents/ (11: ResearchAgent, CurriculumArchitect, LessonWriter, PublisherAgent…) | `course/agents/` | Agentes multi-rol | Solo barrel huérfano | **C** | Fusionar con AgentCoordinator si se quiere multi-agente real |
| 21 | Resto legacy de course/ (~64 archivos): ProductionEngine, PublishingEngine, CourseWorkflows, RecoverySystem/Manager, CourseMemory(+Manager), AutoGapCloser, QualityAssurance, PrePublishValidators, CaseStudyBuilder, ChecklistBuilder, TemplateBuilder, Lesson/ModulePlanner, LessonWriter(Engine), ExerciseWriter, PromptRegistryV2, LocalizationProfile/Derivation, CostEngine, AuditTrail, EvidenceProvenanceTracker, ObservabilityManager, ProductionResultStore, ShortAnswerJudge(ver doc 04), CurriculumBuilder, CourseAcceptanceContract, interactions/, EngineContract… | `course/*.ts` | Motor Épica 6, QA, recuperación, memoria, costes | 0 importers (AutoGapCloser tiene test propio pero 0 wiring) | **C** (varios son F: sustituidos por QualityGates/PremiumQualityGate/StageJournal) | Evaluar 1×1 |
| 22 | export/ — ExportManager, DownloadableEngine, CourseHtmlBuilder, ZipBuilder | `export/` (5 arch.) | Export "downloadable" con LocaleContext | Solo CoursePipeline/AIFactoryServices (huérfanos) | **C (F: reemplazado por course/exporters + ZipExporter)** | — |
| 23 | presentation/ — CountryAdapter, SlideGenerator, InteractiveHtmlEngine | `presentation/` | Slides + adaptador país | Solo ExportManager (huérfano) | **C** | Cubierto por InteractivePresentationEngine |
| 24 | lesson/LessonEngine + ExerciseEngine | `lesson/` | Lecciones/ejercicios con LocaleContext | 0 importers | **C** | — |
| 25 | marketing/LandingEngine · teacher/TeacherPack · experience/StudentExperience · certificate/CertificateEngine · checkpoint/CheckpointEngine · assessment/AssessmentEngine · qa/QualityEngine | `marketing|teacher|experience|certificate|checkpoint|assessment|qa/` | Landing, pack docente, experiencia estudiante, certificados, checkpoints | 0 importers | **C** | CertificateEngine + TeacherPack = candidatos de mayor valor comercial para el paquete |
| 26 | workers/WorkerRegistry | `workers/` | Registro de workers | Solo `registry/ModuleLoader.ts` (huérfano) | **C** | — |
| 27 | repository/ArtifactRepository | `repository/` (171 LOC) | Persistencia artefactos | 0 importers (F: CourseArtifactRegistry+FilesystemCourseStore) | **C (F)** | — |
| 28 | quality/QualityIntelligence | `quality/` (111 LOC) | QA inteligente | Solo composer/QAPublishEngine (huérfano) | **C** | Conectar como capa extra pre-release |
| 29 | audit/ — AuditProvider (instanciado por observability-singleton) · audit/route.ts + index (rutas NO montadas) | `audit/` | Audit append-only | singleton init; sin consumidores del log | **B / C** | Exponer vía /api/internal/telemetry |
| 30 | events/ — RuntimeEventBus+Metadata+Events (bus global instanciado, IDLE) · EventRegistry+index | `events/` | Bus EDA | subscribers wired (`runtime-singleton.ts:174`) pero nadie publica (execute() nunca corre) | **B / C** | Emitir eventos por stage del CourseWorker al bus existente → progreso en vivo |
| 31 | services/RuntimeService (+AIFactoryServices C) | `services/` | Orquestador runtime | runtime-singleton (gate-only) | **B** | Ver #12 |
| 32 | runtime.manifest.ts (9 módulos) | `runtime.manifest.ts:86-161` | Registro de módulos | Lo lee RuntimeBootstrap (nunca corre sin facades) | **B** | Ver #9 |
| 33 | **25 rutas muertas** `route.ts` bajo `src/lib/runtime/**` (execute, executeJob, status, chat, deep-health, healthz, metrics, models, dashboard, audit, capabilities — 1 archivo VACÍO —, course/[id]×6, course/generate, course/health, workflow×5) | `src/lib/runtime/**/route.ts` | Handlers "runtime" | **Ninguno** — Next solo monta `src/app/**` | **C** | Mover a `src/app/api/runtime/**` si se quiere exponer |
| 34 | configuration/ — ConfigurationMapper (C) · ConfigurationStore/CourseConfiguration (B tipo) | `configuration/` | Mapeo brief→config con LocaleContext | CourseConfiguration solo como type | **B/C** | — |
| 35 | **FROZEN 8/8** | ver doc 01 §4 | PremiumQualityGate, AssessmentBuilder, ResearchEngine, CommercialReadinessScorer, PremiumRubric16, QualityChecks, CourseWorker, ContentGenerator | En producción (A) — el freeze es del contenido, no de su uso | **G** (verificado 8/8 con `git hash-object`) | Excepciones solo con autorización (precedente WP2.2 aditiva) |
| 36 | Integraciones recientes: L15-WIRE-a (country→premiumLesson), WP2.1 ModuleSelectionContract, WP2.2 LearningDesignBuilder, WP2.3 Blueprint, QuizObjectiveIdFixer, PricingRecommendationEngine, CountryCatalogExtended, WP4-WP7, seguridad delivery 2026-12-02 | `course/…`, `app/api/…` | Wiring comercial/curricular/seguridad | CourseWorker+route | **H** (con suites propias) | — |
| 37 | L15-WIRE-a sin test unitario propio (validado por checklist CA manual del worklog:118); CourseInfoBuilder brief-passthrough ("caller actual no lo lo pasa", `CourseInfoBuilder.ts:135-142`) | — | — | — | **I** | Añadir test de contrato country→prompt; cablear el caller del brief |

**Corrección de una falsa alarma durante la investigación:** un análisis intermedio comparó `frozen-hashes.txt` con `sha1sum` crudo y reportó divergencia 8/8. Es un artefacto de método: el registro contiene **hashes blob de Git** (`git hash-object`). Con el método correcto, **8/8 COINCIDEN** (doc 01 §4). El contrato FROZEN está íntegro.

---

## 3. Conteo cuantificado (cómo se calculó y limitaciones)

| Métrica | Valor | Método / limitación |
|---|---|---|
| Archivos .ts analizados en `src/lib/runtime` (sin tests) | **421** | `find` excluyendo `__tests__`/`.bak` |
| Conectados al grafo de `src/app/**` | **229 (54,4%) — ~63.831 LOC** | imports estáticos+dinámicos alcanzables desde rutas montadas; de ellos ~105 núcleo productivo real (course/ + locale + theme + engines + media) y ~124 capa "platform" cargada pero DORMIDA |
| Huérfanos totales (inalcanzables) | **192 (45,6%) — ~27.346 LOC (≈30% del LOC runtime)** | no alcanzables por ningún import; incluye los C y los F |
| Rutas API muertas (`route.ts` fuera de `src/app`) | 25 (+1 archivo vacío) | `find src/lib/runtime -name route.ts` |
| Directorios runtime | 78 | — |
| Cursos demostrados | 21 (100% es; 95% pe) | manifests del ZIP de migración |

**Limitaciones:** el conteo es estático (no ejecución); la frontera B/C depende de si se cuenta el registro-dormido como "conexión"; skills/ excluido por diseño (biblioteca, no producto).

---

## 4. Top 10 huérfanos con mayor valor de recuperación (y qué haría falta)

1. **Fix del país/moneda en delivery** (no es huérfano, es el mayor ROI): FIX-1 del `UNIFIED-INTEGRATION.patch` — 1 archivo, restaura PEN/MXN/etc. en el paquete.
2. **BusinessModules (course/documents/quizzes/presentations):** ya registrados en runtime; basta re-activar la delegación Stage 10 o llamar `executeJob` — requiere DECISIÓN (riesgo documentado de sobrescribir artefactos).
3. **composer/LaboratoryEngine + InteractiveEngine (230 LOC):** labs interactivos (code-editor, prompt-playground, flashcards, drag&drop) que encajan directo en el HTML5 learner package.
4. **certificate/CertificateEngine + teacher/TeacherPack:** cierre comercial del producto (certificado + pack docente) como artefactos allowlist del release.
5. **events/ + subscribers (bus YA instanciado e idle):** emitir eventos por stage → progreso en vivo en el dashboard (hoy polling 4s).
6. **stages/ (cache LRU, métricas, audit, policy):** activar `AI_RUNTIME_ENABLED` o llamar `RuntimeService.execute()` desde `/api/providers/*`.
7. **jobs/JobEngine (shape de progreso 10 stages):** migrar la granularidad al StageJournal (no revivir el engine in-memory).
8. **locale/CountryCatalogExtended (54 países):** selector UI vía `/api/countries` (ruta ya construida sin consumidores) + CountryEngine a extended.
9. **quality/QualityIntelligence + composer/QAPublishEngine:** gate opcional pre-release con salida `qa-report.json`.
10. **course/AutoGapCloser (+tests existentes):** invocar tras CoverageReport/alignment-map siguiendo el patrón del QuizObjectiveIdFixer (`route.ts:888`).

---

## 5. Respuesta directa al mandato (§9)

- **A (integrados):** pipeline course/ core, locale base, theme, engines, media, FROZEN en producción, integraciones H.
- **B (parcialmente conectados):** toda la capa platform runtime (stages/modules/services/manifest/bus/audit) — cargada, dormida por fachadas ausentes y delegación desactivada; CountryCatalogExtended.
- **C (huérfanos):** 192 archivos — composer/, JobEngine, CoursePipeline, AIFactory+Épica 7/8, agents/, ~64 legacy de course/, export/, presentation/, lesson/, marketing/teacher/experience/certificate/checkpoint/assessment/qa, workers/, repository/, quality/, EventRegistry, 25 rutas muertas.
- **D (simulados/mocks):** LocalizationModule (diccionario 5 frases); (fuera de runtime: PPTX/DOCX exporters, finalProject/rubrics del request — ver docs 04/05).
- **E (diseñados no implementados):** fachadas M08/M18/M21.
- **F (reemplazados/desactivados):** builders Épica 8, ExportManager/ZipBuilder legacy, ArtifactRepository, delegación M09, JobEngine in-memory.
- **G (bloqueados por FROZEN):** los 8 archivos (intactos; excepciones solo con autorización del operador — precedente WP2.2).
- **H (integrados recientemente y validados):** WP2.1/2.2/2.3, WP3 (24/24), WP4 (26), WP5 (13), WP6 (16), WP7 (22), F2C, QuizObjectiveIdFixer, Pricing, seguridad delivery + viewer (G1-G6).
- **I (integrados sin validación suficiente):** L15-WIRE-a (sin test propio), CourseInfoBuilder brief-passthrough, y — fuera del repo — los 2 defectos residuales del instalador REPAIR (path-traversal y backup re-hash declarado-no-implementado, ver doc 08 §4).

---

*Continúa en `08_WP3_WP7_F2C_INTEGRACION_ACTUAL.md`.*
