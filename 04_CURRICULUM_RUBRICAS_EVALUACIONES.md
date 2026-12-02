# 04 — CURRÍCULUM, RÚBRICAS Y EVALUACIONES: arquitectura pedagógica

**Auditoría forense integral AICF V5.2 — 2026-12-02. Solo lectura.**
**Principio auditado: Learning Outcomes → Evidence → Assessment Tasks → Learning Activities → Content.**

---

## 1. Mapa del dominio pedagógico (CONFIRMADO en código)

| Capa | Archivo | Rol |
|---|---|---|
| Outcomes (tipos) | `src/lib/runtime/course/CurriculumSpecification.ts:25-109` | `ObjectiveSpec` (objectiveId, statement, cognitiveOperation, bloomLevel, bloomJustification, knowledgeType, assessability, prerequisiteObjectiveIds); `KnowledgeType` (Anderson-Krathwohl); `AssessmentStrategy` — **8 valores** (L36-44): mcq, short_answer, practical_exercise, project, code_review, case_analysis, design_review, not_directly_assessable |
| Outcomes (generación) | `CurriculumPlanner.ts:1171-1670` (`plan`), `:154-180` (`computeCurriculumShape`), `:447-510` (`normalizeAssessability`), `:512-688` (`normalizeSpec`), `:700-771` (`detectForcedBloom`), `:776-1000` (`validate`) | Backward design por LLM; normalización de IDs/estrategias; gates fail-closed (truncamiento WP1 `:1627-1645`, module-count WP2.1 `:1658-1665`, MIN_OBJECTIVES `:1588`) |
| Evidence (derivación) | `LearningDesignBuilder.ts:45-57` (`STRATEGY_EVIDENCE_MAP`), `:190-233` (`buildOutcome`), `:252-297` (`buildLearningDesign`) | Deriva DETERMINISTAMENTE (sin LLM) outcomes medibles + criterios + evidencia + rúbrica 4 niveles (NOT_MET/IN_DEVELOPMENT/PROFICIENT/ADVANCED, `:70-95`) desde el spec; fail-closed `assertValidSpec` `:100-185` |
| Assessment (política) | `AssessmentModalityPolicy.ts:18,135-239,245-251` | `AssessmentModality = 'MCQ' \| 'SHORT_ANSWER' \| 'UNSUPPORTED'`; política determinista Bloom→modalidad; **EVALUATE/CREATE → SHORT_ANSWER (override)** |
| Assessment (MCQ) | `AssessmentBlueprint.ts:692-784` (`buildAssessmentBlueprint`; objectiveId MANDATORY `:807`), `ContentGenerator.ts:362-541` (FROZEN; regeneración + batching LOTE 5C), `AssessmentValidator.ts:801-899`, `EvaluateStructuralContract.ts` | Blueprint 1-ítem-por-objetivo; downgrade honesto CREATE→EVALUATE (`AssessmentBlueprint.ts:727-733`); validación estructural + evidencia cognitiva (FIX 12-18) |
| Assessment (SHORT_ANSWER) | `ShortAnswerTypes.ts`, `ShortAnswerGenerator.ts` (8 reglas `:68-122`), `ShortAnswerValidator.ts` (GENERIC_PATTERNS `:38-45`, pesos ±0.05 `:47`), `ShortAnswerRegenerator.ts` (MAX_ATTEMPTS=3, etapas GENERATION/STRUCTURAL/COGNITIVE/TRACEABILITY), `ShortAnswerJudge.ts` (**FROZEN FASE 28B** `:2-13`) | Tareas SA con AtomicCriteria ponderadas; juez concept-match + NO_EVIDENCE→NO_CREDIT (`:254-273`) |
| Coverage | `CoverageReport.ts:107-264`, `MultimodalCoverageReport.ts:31-43,168-174,248-606`, `CurriculumSpecification.ts:184-239` (`deriveAssessmentCoveragePlan`) | Plan derivado (1 ítem/objetivo evaluable; 0 si not_directly_assessable); 10 estados planned→…→covered/judged/human_review_required |
| Activities | `ActivityGenerator.ts:20,40-48,116-147` | 5 tipos deterministas (practice/reflection/application/scenario/short_answer) mapeados por Bloom, 1 por objetivo |
| Rúbricas | `RubricSystem.ts:44-160` (8 criterios heurísticos 0-10), `commercial/PremiumRubric16.ts:115-130` (16 dims, pesos=100) + hard gates `:976-1027`, `LearningDesignContract.ts` | Rúbrica pedagógica por objetivo + rúbrica comercial Premium |
| Alineación post-hoc | `AlignmentEngine.ts:21,115-118` (DIRECT/INDIRECT/UNCOVERED), `QuizObjectiveIdFixer.ts` (backfill Jaccard 0.8), `AutoGapCloser.ts:56` (**solo tests**) | Alineación objetivo↔contenido↔evaluación |
| Gates de calidad | `ContentQualityGate.ts` (D1 BLOCKER `:215-226`, D2 BLOCKER, **D3 assessment WARNING** `:245-256`), `CourseQualityGate.ts:83-95` (**assessment coverage ≥50% BLOCKER**), `PremiumQualityGate.ts` (gates A/B/C/F), `PremiumRubric16.ts:963` (uncovered objectives → hard gate) | Bloquean contenido sin alineación |
| Gates de aprobación | `CurriculumBlueprintGate.ts` (WP2.3, 12 reasonCodes), `LearningDesignContract.ts` | El operador aprueba diseño (WP2.2) y blueprint (WP2.3) |
| Legado NO productivo | `AssessmentBuilder.ts` (FROZEN: builder MCQ por módulo + final exam; fallback determinista `correctIndex:0` `:128-149`), `QuizBuilder.ts`, `ExerciseBuilder.ts` — registrados en `RuntimeEngineRegistration.ts:291-293` bajo `AIFactory.ts:57` → `CourseOrchestrator` (vía `pipeline/CoursePipeline.ts`/`jobs/JobEngine.ts`) | **NO** en la ruta CourseWorker (ver doc 07) |

**Existe un doble pipeline:** la ruta de producción real es `/api/generate-course` → CourseWorker (spec-first). En paralelo sobrevive la arquitectura legada "Épica 7/8" (AIFactory/EngineRegistry/CourseOrchestrator + builders FROZEN) que NO es la que produce cursos.

---

## 2. Flujo Outcomes → Evidence → Assessment → Activities → Content (CONFIRMADO)

1. **Outcomes:** brief → guards → `CurriculumPlanner.plan()` produce `CurriculumSpecification` (módulos→lecciones→objetivos con Bloom justificado, knowledgeType, assessability). Fail-closed si null o módulos≠aprobado (`CourseWorker.ts:686-697`).
2. **Evidence (diseño):** `buildLearningDesign(spec)` deriva `learning-design.json`: por objetivo un `LearningOutcome` con `MeasurableCriterion.observableBehavior` + `AchievementEvidence` (mapeada por estrategia, `LearningDesignBuilder.ts:45-57`) + rúbrica 4 niveles. Fail-closed (`CourseWorker.ts:745-760`). Aprobación posterior por API.
3. **Content:** `ContentGenerationService.generateFromSpec` — lecciones desde el spec, con research/evidencia y asesor semántico. Abort si 0 lecciones.
4. **Activities:** `generateActivities({spec, lessons})` → `activities.json` (determinista, 1 actividad/objetivo, success criteria embebidos en texto).
5. **Assessment:** objetivos PRESERVADOS del spec con objectiveId (`CourseWorker.ts:959-979` — ya no re-extraídos del contenido); `applyModalityPolicy` re-enruta por Bloom (EVALUATE→SA aunque el LLM dijera mcq). MCQ: blueprint + batched + validación → `quiz.json`. SA: bucle con regeneración → `short-answer-tasks.json` (judge NO invocado). **No soportadas:** practical_exercise/project/code_review/case_analysis/design_review → `unsupportedObjectives` "pending", NO convertidas a MCQ (`:1198-1203`). Coverage multimodal → `coverage-report.json`.
6. **Gates:** D1/D2 BLOCKER; assessment coverage <50% → BLOCKER → REJECT; fact-check; PremiumRubric16 (uncovered objectives = hard gate).
7. **Post-hoc:** `fixQuizOnDisk` (backfill objectiveId) → rebuild `alignment-map.json` (DIRECT/INDIRECT/UNCOVERED) → Gate C → delivery (quiz.json + short-answer-tasks.json copiados a `assessments/`).

**Cómo se evita contenido sin alineación pedagógica:** spec obligatorio (abort sin él), D1 BLOCKER de cobertura (fixture `fixtures/pipeline/p15-undercoverage.json` codifica el rechazo a 15% < 80%), hard gate de PremiumRubric16 sobre objetivos sin cubrir y huérfanos (`PremiumRubric16.ts:963,1013-1027`), objectiveId obligatorio en el prompt del blueprint + backfill + aprobaciones WP2.2/WP.2.3 fail-closed.

---

## 3. Tabla por modalidad (las 10 preguntas del mandato)

| Pregunta | **MCQ** | **SHORT_ANSWER** | **PRACTICAL_EXERCISE** | **PROJECT** | **DESIGN_REVIEW** |
|---|---|---|---|---|---|
| 1. ¿Implementación existe? | SÍ — `ContentGenerator.ts:362` + `AssessmentBlueprint.ts:692` | SÍ — Generator/Validator/Judge/Regenerator | **NO** como evaluación: solo enum (`CurriculumSpecification.ts:39`), mapa declarativo (`LearningDesignBuilder.ts:51`) y actividad 'practice' (`ActivityGenerator.ts:20`) | **NO**: enum (`:40`) + mapa declarativo; `certification.finalProject` hardcodeado false (`route.ts:768`); `TeacherPack.ts:47` plantilla sin conexión a objetivos | **NO**: enum (`:43`) + mapa declarativo; **0 ocurrencias** fuera de esos 2 sitios |
| 2. ¿Conectada al pipeline real? | SÍ — `CourseWorker.ts:1069` | SÍ (generación) `:1104-1190`; **Judge NO conectado** (sin ruta runtime para respuestas del alumno; `Fase29RoutingContract.test.ts:86` afirma que no se importa en CourseWorker) | NO — marcada "pending" (`:1198-1203`); policy nunca devuelve UNSUPPORTED (test 6.3: 0/48 combinaciones) | NO | NO |
| 3. ¿Generador/validador/evaluador? | Gen ✓ / Valid ✓ / auto-graduada por definición | Gen ✓ / Valid ✓ / **Evaluador implementado pero muerto en producción** | ✗ / ✗ / ✗ | ✗ / ✗ / ✗ | ✗ / ✗ / ✗ |
| 4. ¿Rúbrica adecuada? | Parcial (correctIndex; PremiumRubric16 peso 8 evalúa el vínculo) | **SÍ, la mejor del sistema**: AtomicCriteria Σ=1.0±0.05; SATISFIED=1.0/PARTIAL=0.5/NOT=0.0 (`ShortAnswerJudge.ts:60-64`); threshold 0.7; human review si margen<0.1 | Declarativa (rúbrica 4 niveles derivada, no calificadora) | Ídem + plantilla TeacherPack no alineada | Ídem declarativa |
| 5. ¿Trazabilidad objectiveId? | SÍ: prompt MANDATORY (`AssessmentBlueprint.ts:807`), validador, backfill post-hoc, alignment-map, huérfanos = hard gate | SÍ: `assessmentId=sa-{objectiveId}`, stage TRACEABILITY | Solo declarativa | Solo declarativa | Solo declarativa |
| 6. ¿Golden dataset? | Inline en tests (caso 16 objetivos en `LOTE5C:142`; adversariales FIX 12-18) | **PERDIDO**: `experiments/short-answer-calibration/golden-set.json` + runs A/B/C figuraban en el git original (`git-tracked-files.txt:2982-2987`) pero NO existen aquí (ni árbol, ni git, ni ZIP) | No | No | No |
| 7. ¿Pruebas deterministas? | SÍ — Fix12-17 (6), LOTE5C, QuizObjectiveIdFixer, EvaluateStructuralContract | SÍ — ModalityPolicy (13), Fase29RoutingContract, Fase29ShortAnswerIntegration, Fase30-5B, Fase30-5C (16 + invariantes) | Solo enrutado ('project routes to unsupported') | Ídem | Ídem |
| 8. ¿Calibrada? | Parcial: umbrales de regeneración calibrados por iteración; **sin calibración psicométrica** (dificultad/discriminación) | **Declarada** "FROZEN FASE 28B calibration" (`ShortAnswerJudge.ts:2-13`) pero **sin evidencia reproducible en este repo** | N/A | N/A | N/A |
| 9. ¿Habilitada en producción? | Cableada, pero **canary E2E real nunca exitoso** | Generación cableada; juicio y flujo del alumno, no | NO — estado terminal `unsupported_modality` honesto | NO | NO |
| 10. ¿Qué falta? | Calibración psicométrica; golden versionado externo; test 5.5 HD1 obsoleto (espera `plannedQuestionCount = mcqObjectives.length` pero el código usa `allSpecObjectives.length` desde L13-FIX-4-B — 1 de los 28 fallos) | Invocar el Judge (ruta runtime del alumno); restaurar golden-set FASE 28B; productor real de submissions/judgments (estados existen, nadie los produce) | Todo: generador/validador/evaluador/rúbrica calificadora/golden/calibración | Todo + conectar finalProject/TeacherPack a objetivos | Todo |

---

## 4. Calibración SHORT_ANSWER: hallazgos

**Lo que se reporta históricamente (según el propio código):**
- "FROZEN from the FASE 28B calibration. The system prompt and the scoring rules in computeOverall() and enforceEvidenceRule() MUST NOT be modified. Any change requires a re-calibration experiment (FASE 28B protocol)" (`ShortAnswerJudge.ts:2-13`; ídem `ShortAnswerTypes.ts:20-22`).
- Constantes congeladas: `TEMPERATURE=0.2`, `STATUS_SCORE {S:1.0, P:0.5, N:0.0}`, `BORDERLINE_MARGIN=0.1`, tolerancia pesos ±0.05, `successThreshold=0.7`.

**Lo que existe:** lo anterior + tests deterministas del juez (NO_EVIDENCE→NO_CREDIT, unidad funcional `:254-328`).

**Lo que NO existe (verificado con búsqueda exhaustiva):**
- **Cero ocurrencias** de "10/20", "±0.20", "subcalificación" o cualquier métrica cuantitativa del juez. El reporte histórico de ~10/20 respuestas en ±0.20 y la subcalificación de respuestas GOOD **NO ESTÁ DOCUMENTADO en ninguna parte del repo**.
- `experiments/short-answer-calibration/` (golden-set.json, fix28c-run-A/B/C.json, run-stability.ts — `git-tracked-files.txt:2982-2987`) y `experiments/short-answer-e2e/` **no están presentes** (ni árbol, ni los 6 commits del sandbox, ni el ZIP de entrega).

**Conclusión:** la "calibración FASE 28B" es una **afirmación de procedencia sin evidencia reproducible en este repositorio** (clasificación: SIMULADO/documental). El juez está congelado sobre una calibración cuyos datos no pueden auditarse aquí. **NO se marca SHORT_ANSWER como calibrada ni productiva.**

---

## 5. Lagunas clasificadas

| Hallazgo | Clasificación | Evidencia |
|---|---|---|
| MCQ end-to-end (spec→blueprint→generación→validación→quiz→alineación) | **IMPLEMENTADO** (cableado; E2E real pendiente de canary autorizado) | `CourseWorker.ts:1046-1087`, route `:889+` |
| SHORT_ANSWER generación + regeneración acotada | **IMPLEMENTADO** | `CourseWorker.ts:1104-1190`, `ShortAnswerRegenerator.ts:118-273` |
| SHORT_ANSWER Judge | **IMPLEMENTADO PERO NO CONECTADO** (código completo, sin invocador runtime; artefacto declara `judgeInvoked:false`) | `ShortAnswerJudge.ts:333`, `CourseWorker.ts:1167-1168` |
| Calibración FASE 28B / golden-set SA | **SIMULADO** (banner FROZEN sin datos en el repo; experimentos perdidos en la migración) | `ShortAnswerJudge.ts:2-13`; catálogo `git-tracked-files.txt:2982-3007` |
| PRACTICAL_EXERCISE / PROJECT / DESIGN_REVIEW (+code_review, case_analysis) | **PENDIENTE** (tipo en spec + evidencia declarativa + estado terminal unsupported honesto; el LearningDesign declara evidencia para ellos pero el sistema nunca la genera ni evalúa — objetivos permanentemente `unsupported_modality` sin gate que lo bloquee) | `CurriculumSpecification.ts:39-43`; `MultimodalCoverageReport.ts:168-174`; `CourseWorker.ts:1198-1203` |
| `CurriculumPlanner.validate()` (deep validation anti-Bloom-forzado) | **NO CONECTADO** — `plan()` nunca la llama y ningún archivo la importa; la validación Zod del worker es superficial (solo títulos); el deep-validation efectivo lo hace `LearningDesignBuilder.assertValidSpec` | `CurriculumPlanner.ts:776-1000` sin callers; `CourseWorker.ts:164-174` |
| Anti-verb-inflation (`forcedBloomDetected`) | **NO CONECTADO** (solo vive en `CurriculumPlanner.ts:700-771`) | grep `forcedBloom` → solo el planner |
| Actividades prácticas genuinas | **DEGRADADO** — plantillas deterministas ("CLASS C decorative placeholder" según el propio audit FASE 32.1; el detector mejoró, el generador sigue siendo plantilla) | `Fase32-1-ProductAcceptance.test.ts:96-111`; `ActivityGenerator.ts:50-103` |
| Builders Épica 8 (AssessmentBuilder/QuizBuilder/ExerciseBuilder) | **NO CONECTADO** a la ruta real (solo AIFactory legada); su fallback tiene `correctIndex:0` | `AssessmentBuilder.ts:128-149`; `RuntimeEngineRegistration.ts:291-293` |
| `AutoGapCloser` | **NO CONECTADO** — test-only | `route.ts:37,889` |
| `finalProject`/`rubrics` del request | **SIMULADO** — se aceptan y propagan como metadato sin efecto pedagógico | `route.ts:765-768`; `CourseWorker.ts:1814` |
| Gates de cobertura | **IMPLEMENTADO** — D1/D2 BLOCKER + <50% BLOCKER + PremiumRubric16 hard gates + fixtures de regresión (5 casos) | `CourseQualityGate.ts:83-95`; `fixtures/pipeline/`; `scripts/verify-pipeline.ts` |
| Un objetivo sin evaluación | Consecuencia: D3 WARNING (no bloquea) + fila planned/failed en coverage; si ≥50% sin evaluación → REJECT | `ContentQualityGate.ts:245-256` |
| Tests pedagógicos | ~60 suites; suite global 2370→2445 pass / 28 fail preexistentes documentados | `docs/implementation/PRUEBAS_Y_LIMITACIONES.md:12-37` |

**Riesgo pedagógico residual principal:** la brecha spec↔runtime (el planner puede prometer modalidades que nunca se evalúan), el juez SA congelado sobre calibración no auditable, y `validate()`/anti-forced-Bloom desconectados.

---

*Continúa en `05_ADN_HTML_IMAGENES_VIEWER.md`.*
