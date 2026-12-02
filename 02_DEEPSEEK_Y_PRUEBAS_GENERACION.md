# 02 — DEEPSEEK Y PRUEBAS DE GENERACIÓN: historial, jobs, llamadas, fallos y modelo

**Auditoría forense integral AICF V5.2 — 2026-12-02. Solo lectura. US$0/FREE_ONLY respetado: cero llamadas a proveedores durante esta auditoría.**

---

## 1. Arquitectura de enrutamiento ACTUAL (CONFIRMADO en código)

### 1.1 Cadena de resolución

```
caller (etapa) → AIAdapter → ModelResolvingAdapter → LiteLLMAdapter → proxy LiteLLM (alias aicf-default)
```

- `ModelResolvingAdapter` (`src/lib/ai/AIService.ts:160-177`): `model` `undefined/''/'default'` → lee `DEFAULT_MODEL`; si falta → error tipado `MODEL_NOT_FOUND`.
- `LiteLLMAdapter.ts:786`: `model: request.model ?? 'aicf-default'` (default defensivo del body).
- El pool real del alias vive en `litellm-config.yaml` (montado en el contenedor: `docker-compose.yml:123`; imagen **LiteLLM 1.84.0 anclada**, `docker-compose.yml:111`).

### 1.2 Modelo por etapa (hoy)

| Etapa | Archivo:línea | `model` | maxTokens | reasoningEffort |
|---|---|---|---|---|
| Research | `ResearchEngine.ts:73-79` (FROZEN) | `'default'` | 2,048 | — (→ `'none'`) |
| Curriculum | `CurriculumPlanner.ts:202-204` | `'default'` | 8,192 (temp 0.4) | — |
| Curriculum (ruta alt) | `ContentGenerator.ts:251-257` (FROZEN) | `'default'` | 8,192 | — |
| **Lecciones (main)** | `ContentGenerationService.ts:813-814, 965-988` | **`lessonModel`** = política WP4 (hoy `'aicf-default'`; con autorización `'deepseek/deepseek-v4-flash'`) | **24,576** | **`'minimal'`** |
| Lecciones (chunked) | `chunking/LessonChunkGenerator.ts:238-245` | `'aicf-default'` | 8,192/chunk | `'minimal'` |
| Ruta histórica contentGenerator | `ContentGenerator.ts:294-300` (FROZEN) | `'default'` | 4,096 | — |
| Assessment | `AssessmentBuilder.ts:79-91` (FROZEN) | `'default'` | 4,096 | — |
| Quiz | `QuizBuilder.ts:74-86` | `'default'` | 4,096 | — |
| Gates premium | `PremiumQualityGate.ts:364,412/658,682` | `'default'` | 4,096 / 6,144 | — |
| Asesor semántico | `ZAISemanticAssessor.ts:167-173` | `'default'` | 200 | — |
| Otros (slides/guías/ejercicios/planners) | `SlideBuilder.ts:74-86` (8,192), `GuideBuilder.ts:76-88` (6,144), `ExerciseBuilder.ts:74-86` (2,048), `ModulePlanner.ts:65-77`, `LessonPlanner.ts:70-82` | `'default'` | 2,048–8,192 | — |

**Conclusión:** SOLO la ruta main de lecciones pasa `model` explícito. Todo lo demás resuelve `'default'` → `DEFAULT_MODEL` → alias `aicf-default` → pool (Gemini 3.6 Flash order-1 primario).

### 1.3 PrimaryModelPolicy — el mecanismo de decisión (CONFIRMADO)

`src/lib/ai/PrimaryModelPolicy.ts`:

- **Declaración del modelo principal** (L57-63): `PRIMARY_MODEL = { id: 'deepseek/deepseek-v4-flash', provider: 'deepseek', stages: ['lessons'], purpose: 'Generación de cursos y lecciones extensas/laboriosas…' }`.
- `FREE_ALIAS = 'aicf-default'` (L70): "NO es el modelo principal: es el estado EFFECTIVO… mientras la ruta principal pagada esté pausada".
- **Estados** (L76-79): `'PRIMARY'` (autorización vigente → DeepSeek explícito, NUNCA el alias) / `'PRIMARY_PAID_PAUSED'` (sin autorización → alias gratuito) / `'NOT_PRIMARY_STAGE'` (etapa no-lessons).
- **Decisión** (`resolvePrimaryModelRouting`, L118-150): etapa ∉ lessons → NOT_PRIMARY_STAGE; si no, `evaluateSpendAuthorization(...)`; autorizado → PRIMARY; si no → PRIMARY_PAID_PAUSED con `pausedPolicy: 'OPERATOR_DECISION_C_OPTION_B'` y `resumeHint`.
- **Persistencia del estado: NO HAY.** Es stateless: se recalcula en cada llamada desde la presencia/validez de `src/lib/ai/spend-authorization.json` (ruta por defecto, `SpendAuthorization.ts:110-114`). **Ese archivo NO existe** (verificado) → su ausencia ES el estado NORMAL bajo US$0/FREE_ONLY (`SpendAuthorization.ts:106-108`).
- **Visibilidad:** `getPrimaryModelStatus()` → `GET /api/bff/session` (`src/app/api/bff/session/route.ts:44-70`) → UI `operator-session.tsx:207-223`.
- **Reserva monetaria (Plano B)** solo en ruta PRIMARY: `reserveLessonSpend` ANTES del chat (`ContentGenerationService.ts:953-961`), commit al éxito (L1013-1015) o al estimado tras error de transporte (L1006-1008). Bloqueos tipados: `PRIMARY_MODEL_SPEND_BLOCKED`, `COST_NOT_ESTIMABLE`, `SPEND_BUDGET_EXCEEDED`.

### 1.4 El pool real (`litellm-config.yaml`, 64 líneas — PROTEGIDO, intacto)

| # | model_name | model | order | weight | tier |
|---|---|---|---|---|---|
| 1 | aicf-default | `deepseek/deepseek-v4-flash` | 2 | — | **paid** (excepción F4.5) |
| 2 | aicf-default | `gemini/gemini-3.6-flash` | **1** | 0.5 | free |
| 3 | aicf-default | `groq/openai/gpt-oss-20b` | 3 | — | free |
| 4 | aicf-default | `mistral/mistral-small-latest` | 4 | — | free |
| 5 | **`deepseek/deepseek-v4-flash`** (grupo dedicado) | `deepseek/deepseek-v4-flash` | 1 | — | paid — descripción: "F4.6.3.1 - lecciones (DeepSeek, thinking ON). No para assessments." (L43-44) |

Router: `least-busy`, `num_retries: 2`, `timeout: 300`, `allowed_fails: 5`, `cooldown_time: 30`. Todos los deployments con `drop_params: true`.

**Alias `aicf-default` resuelve primariamente a Gemini 3.6 Flash (65K output, sin thinking)**; DeepSeek/Groq/Mistral son failover.

**Hallazgo de deriva (importante):** el YAML tiene **5** deployments activos, pero 4 suites siguen pineando 4 (`WP1-FreeOnlyRoutingGuard.test.ts:229`, `F4-FreeOnlyApproval.test.ts:252,256-257` — además exige la cadena `'V32'` que YA NO existe en el YAML, `F41-GroqIntegration.test.ts:82`, `5ER4-TransportQuotas.test.ts:400,447`). El commit `080748d` (F4.6.3.1) añadió el 5º sin actualizar los pins → parte de los 28 fallos preexistentes (grupo (e) de `PRUEBAS_Y_LIMITACIONES.md:18-27`).

### 1.5 ¿Puede DeepSeek ser invocado HOY? (respuesta a §2.13-14 de la arquitectura prevista)

**Sí, técnicamente, por dos vías — ninguna autorizada bajo FREE_ONLY/US$0:**

1. **Failover del router (riesgo P8, ABIERTO):** bajo `least-busy` + retries, cualquier llamada al alias puede caer en el deployment DeepSeek order-2 del grupo. `FreeOnlyRoutingGuard.ts:66-72`: "the router may route ANY deployment in that group". Declarado BLOQUEANTE P8 el 2026-11-29 (`NORMATIVA/ENTREGA-30NOV2026.md:149-166`); la vía de desbloqueo D1 (retirar DeepSeek del YAML) sigue pendiente porque el YAML es archivo protegido (`AGENTS.md:53`; `DECISIONES_Y_DISCREPANCIAS.md:63-71`, D-06). El guard NO bloquea DeepSeek porque el approval F4.5 lo incluye como excepción documentada (pins: `WP1-FreeOnlyRoutingGuard.test.ts:119-136`, `F4-FreeOnlyApproval.test.ts:313-327`).
2. **Invocación explícita (design):** crear `spend-authorization.json` vigente reactiva DeepSeek explícito en lecciones + reserva monetaria fail-closed, **sin cambios de código**. La autorización F4.5 **NO** cuenta como autorización de gasto (separación de planos: `SpendAuthorization.ts:28-32`; pin `WP4-SpendAuthorizationAndLedger.test.ts:245-251` S8).

**El grupo dedicado `deepseek/deepseek-v4-flash` está huérfano desde `ef8b447`**: solo se alcanzaba por la asignación explícita de lecciones (`docs/F4.6.3-P7-B-USO.md:72`).

**Coherencia configuración vs. comportamiento:** la configuración declarada (YAML + approval + política WP4 + ausencia de spend-authorization) **coincide** con el comportamiento efectivo del código, con la excepción del riesgo de failover P8 (que es exactamente la divergencia entre "declarado FREE_ONLY" y "router puede tocar paid").

---

## 2. Historia de DeepSeek en la generación (cronología con evidencia)

| # | Evento | Evidencia |
|---|---|---|
| 0 | Era V31 (pre-F4.5): DeepSeek deshabilitado en catálogo — "no free tier available (prepaid only)" | `ProviderDefinitions.ts:294` (cita histórica) |
| 1 | **F4.5 (2026-11-10/11): autorización pagada del operador.** Entrada en el approval: deepseek tier paid, "Operator explicitly authorizes the cost (~$0.05-0.08 USD per course)… Pricing (Vercel AI Gateway): $0.06/M input, $0.18/M output. Course estimate: ~112K input tokens, ~233K output tokens." | `free-only-approval.json:31-37`; re-habilitado en catálogo por "restore path" (`ProviderDefinitions.ts:286-292`) |
| 2 | F4.6 Fix 2 (canary F4.5): 3 intentos main-route contra DeepSeek V4-Flash, TODOS `finishReason='length'` a ~1.2-1.4K palabras — los reasoning tokens de DeepSeek se emiten DENTRO del presupuesto de completion → 12,288 no alcanzaba para reasoning + contrato 1.500-2.000 palabras → maxTokens a **24,576** (~$0.03 extra/curso) | `ContentGenerationService.ts:972-985` |
| 3 | F4.6.1: default global `reasoning_effort: 'none'` — "DeepSeek non-'none' → thinking enabled (consume tokens sin output)… Evidencia: assessment-failure.json canary **mwcgh5kd-grx2**, 9/12 calls contentChars=0 a finishReason='length' con completionTokens=1038/1948" | `LiteLLMAdapter.ts:798` |
| 4 | F4.6.2: `'minimal'` SOLO lecciones (evidencia inversa: canario con 'none' global → lecciones FAILED completeness_exhaustion con stubs `raise NotImplementedError`, job `mwcoz4wq-kvfh`) | `AIAdapter.ts:46-52`; `ContentGenerationService.ts:987`; `LiteLLMAdapter.ts:799` |
| 5 | F4.6.3 (commit `26e96ff`): lecciones piden `'deepseek/deepseek-v4-flash'` EXPLÍCITO; reorder gemini 1 / deepseek 2 | `PrimaryModelPolicy.ts:17`; `scripts/f4.6.3-p1b-entrypoint.ts:786-787` |
| 6 | F4.6.3.1 (commit `080748d`): grupo dedicado `model_name: deepseek/deepseek-v4-flash` añadido al YAML (sin actualizar pins de tests) | `AICF_PLAN_MAESTRO_V2_4_1_ADDENDUM.md:34`; YAML L35-44 |
| 7 | 2026-11-25: 4 intentos reales de generación → 502 red en CurriculumPlanner (ver §3.3) | `courses/*/curriculum-generation-failure.json` |
| 8 | **2026-11-28 — Decisión Opción C del operador:** "No se ejecuta el canary F4.6.3… FREE_ONLY / US$0 se mantiene… No se autoriza DeepSeek paid"; acción B: forzar free-only en `ContentGenerationService.ts:903` | `NORMATIVA/ENTREGA-30NOV2026.md:93-113` |
| 9 | **`ef8b447` (P7+B, 2026-11-29):** `model: 'deepseek/deepseek-v4-flash'` → `'aicf-default'` en CGS:903 | `docs/F4.6.3-P7-B-USO.md:7,53,72`; codificado como política WP4 en `PrimaryModelPolicy.ts:17-25` y `ContentGenerationService.ts:807-811,966` |
| 10 | 2026-11-29: P8 BLOQUEANTE (DeepSeek order-2 en el pool; failover posible) | `NORMATIVA/ENTREGA-30NOV2026.md:149-166,187-193` |
| 11 | 2026-12 (sandbox): WP4 codifica la pausa como política auditable (`OPERATOR_DECISION_C_OPTION_B`); D-03 documenta que los tests LM-1/LM-2 (esperan DeepSeek explícito) quedan como fallos preexistentes deliberados | `DECISIONES_Y_DISCREPANCIAS.md:34-41`; `F46.3-LessonModel.test.ts:195` |

**Sobre el commit `3e50ee0` (10-nov, "DeepSeek V4-Flash como modelo principal"): NO VERIFICADO** — 0 ocurrencias de la cadena en el árbol completo (rg, excl. skills). La fecha coincide con la autorización F4.5 (approvedAt 2026-11-10), pero la incorporación como principal está documentada por los hitos 1-5, no por ese commit en particular.

---

## 3. Evidencia de las pruebas de generación (jobs)

### 3.1 Mapa de almacenamiento (dónde DEBERÍA estar la evidencia)

| Store | Ruta declarada | ¿Existe en el sandbox? |
|---|---|---|
| Artefactos de curso | `<cwd>/experiments/fase64/courses/{id}/` (`FilesystemCourseStore.ts:32`) | **NO** (directorio ausente; experiments/ excluido de la migración) |
| Manifests versionados | `Cursos/{id}/versions/v{N}/` | Solo dentro de `download/AICF_V5.2_ENTREGA_INTEGRAL.zip` (21 cursos, SOLO manifests) |
| Jobs durables WP6 | `db/course-jobs.db` (`CourseJobStore.ts:185-189`) | **NO** |
| Presupuesto/telemetría/ledger | `db/llm-budget.db` (`LLMCallLedger.ts:14-17`) | **NO** |
| Diagnósticos centrales | `{dataRoot}/_diagnostics/{jobId}/lesson-generation-failure.json` | **NO** |
| Anillo diagnóstico LLM | Solo memoria (últimas 12 llamadas, `LiteLLMAdapter.ts:547-597`) | Volátil — perdido |
| JobEngine legacy | Solo memoria (`JobEngine.ts:103,111`) | Volátil — perdido |
| dev.log | `/home/z/my-project/dev.log` | Solo arranque Next.js; **0 entradas LLM** (verificado ejecutando `scripts/diagnostics/llm-usage-report.ts` — 100% solo-lectura —: "No se encontró evidencia de llamadas LLM en este log") |

### 3.2 Los dos jobs del mandato

#### `job-mwcxeaab-zxpo` — **NO VERIFICADO (cero evidencia)**

- 0 apariciones de `mwcxeaab` en los 2.679+ archivos del árbol (excl. skills), 0 en el historial Git completo, 0 dentro de ambos ZIPs de migración/entrega.
- Sin job store, sin ledger, sin telemetría, sin dev.log con instrumentación, sin assessment-failure.json.
- Lo único verificable: el ID es plausible del generador `job-${Date.now().toString(36)}-${random}` (`JobEngine.ts:111`); decodifica a 2026-11-12T02:25:32Z (era F4.6.2, 8h después del canario mwcgh5kd).
- El relato recibido ("12 llamadas, todas `finishReason: length`; 7 sin contenido visible, 5 con contenido parcial") **no está documentado en ninguna parte del repo**. El relato MÁS CERCANO es el canario F4.6.2 citado SIN ID en `LiteLLMAdapter.ts:786`: "assessment 12/12 llamadas finishReason='length', mayoría contentChars=0" (y lecciones 3/3 completas, 6.826 palabras — `F46.2-AdapterReasoningEffort.test.ts:23`). **La atribución específica a `mwcxeaab-zxpo` y el desglose 7+5 NO son verificables aquí.**
- La "segunda etapa de investigación con `extra_body` y `thinking: {"type":"disabled"}` mediante endpoint simulado": **NO HAY RASTRO** en el repo (0 ocurrencias de `extra_body` en src/; la solución integrada final fue `reasoning_effort` en el body + `drop_params`, ver §4). NO se puede afirmar que quedó resuelta por ese mecanismo; lo que SÍ está integrado y testeado es el enfoque reasoning_effort.

#### `job-mwcgh5kd-grx2` — **HISTÓRICO (2 líneas de comentario)**

- `LiteLLMAdapter.ts:798`: "Evidencia: assessment-failure.json canary mwcgh5kd-grx2, 9/12 calls contentChars=0 a finishReason='length' con completionTokens=1038/1948".
- `LiteLLMAdapter.ts:786`: contexto F4.6.2 del mismo incidente.
- El archivo `assessment-failure.json` citado **nunca existió en este repo** (buscado por Glob y en el historial Git).

### 3.3 Lo ÚNICO CONFIRMADO como ejecución real con artefacto físico

**4 fallos de curriculum del 2026-11-25** (`courses/course-mwwq{ndis,pdyz,rbu7,ta4y}-*/curriculum-generation-failure.json`, 924 B c/u, committeados):

- Curso `course-mwwqndis-i6cp` (23:12:03Z), `course-mwwqpdyz-oxw0` (23:13:37Z), `course-mwwqrbu7-2qc2` (23:15:07Z), `course-mwwqta4y-n54h` (23:16:38Z).
- Patrón idéntico: etapa CurriculumPlanner, intento 1/1, `transport_error` de red, **HTTP 502** "Unable to connect. Is the computer able to access the url?", duración 27-39 ms, maxTokens 8192, modelo "default", 0 tokens, 0 contenido.
- Interpretación: reintentos humanos ~90s contra un gateway LiteLLM caído. Murieron en la PRIMERA etapa LLM del pipeline. Sin registro del job (no hay course-jobs.db) — solo el artefacto de fallo.

### 3.4 ¿Hubo ALGUNA generación completa de curso? (respuesta a §2 del mandato)

**En la línea v5.2 (LiteLLM): NO — y está DECLARADO OFICIALMENTE:**

- "AICF no ha generado un curso completo end-to-end… No se declara que el proyecto genera cursos. Esa afirmación requiere canary exitoso y no lo hay" (`NORMATIVA/ENTREGA-30NOV2026.md:29-31`).
- "E2E real con proveedores NO ejecutada (US$0 vigente; la E2E entregada es offline con mocks). No se declara que AICF 'generó un curso real'" (`INFORME_DE_ENTREGA.md:84-85`).
- Canary F4.6.3 NO-GO (`NORMATIVA/F4.6.3-READINESS-SPEC.md:6,23`).

**Evidencia histórica de corridas (ninguna pasó los gates):**

| Corrida | Resultado | Estado de la evidencia |
|---|---|---|
| **2026-09-24 (era Z.ai, glm-4-air/flash)** — job `mug2gt0x-z2sy` | 55 artefactos, 11 exports, ZIP 196 KB; **REJECTED** (premiumScore 59<90; 75% lecciones fallback; cobertura 50%); persistencia IN-MEMORY → perdido | HISTÓRICO documentado (`AICF_CURRENT_REAL_ARCHITECTURE_AND_OPERATION.md:98-157,981-991`); sin artefactos aquí |
| **21 cursos E2E (oct-2026, manifests en el ZIP de migración)** | `generationMode: GENERATED`, `fallbackPct: 0`, qualityScore 77-89, wordCount 1.898-16.066 — PERO **`courseQualityStatus: REJECT` en 20/21** (1 UNKNOWN). Los archivos listados (lesson-*.md, quiz.json, course.html, ZIP) NO viajaron: solo el índice | CONFIRMADO (manifests dentro de `download/AICF_V5.2_ENTREGA_INTEGRAL.zip`; hashes en `SHA256SUMS-EXPORT.txt:58-1884`) |
| **40 cursos con artefactos completos** (repo del operador, `experiments/fase64/courses/`, ~2.331 archivos, sep-oct 2026) | Sin evidencia de que alguno pasara los gates | SOLO CATÁLOGO (`MIGRATION-METADATA/git-tracked-files.txt`); NO PRESENTE aquí |
| 4× curriculum 502 (25-nov) | Fallo primera etapa | CONFIRMADO (artefactos en disco) |
| Canaries F4.6.x (11-12 nov, mwcgh5kd/mwcoz4wq) | Lecciones OK 6.826 palabras (F4.6.1) o assessments 9/12 muertos (F4.6.2) — NUNCA curso completo | HISTÓRICO (comentarios de código) |

**¿Paquete HTML resultante de pruebas reales? NO VERIFICADO / NO PRESENTE** — no existe ningún `delivery/`, `index.html` de curso o ZIP de curso en el entorno. El ZIP de 196 KB de 2026-09-24 y los `course.html` de los 21 E2E son solo referencias históricas.

**¿Se validó la calidad del contenido?** SÍ estructuralmente (gates ejecutándose y RECHAZANDO — la corrida Z.ai fue honestamente rechazada), pero **no hay evidencia de un curso APROBADO**.

**¿Se midió el coste real? NO.** No hay `llm-budget.db` ni ledger con tokens. `docs/P5-CONTROL-COSTE.md:22,47-51`: no existe tope monetario US$ ejecutable (solo 200 llamadas lógicas/job + estimación DeepSeek ~US$0,05-0,08/curso). Los únicos tokens reales citados son los del canario (1038/1948).

---

## 4. thinking / reasoning_effort / extra_body / LiteLLM 1.84.0 (respuesta a §2 de "investiga también…")

- **Campo:** `ChatRequest.reasoningEffort?: 'minimal' | 'none'` (`AIAdapter.ts:52`).
- **Mapeo:** `LiteLLMAdapter.ts:799` — `reasoning_effort: request.reasoningEffort ?? 'none'`. La clave SIEMPRE viaja en el body (pin `F46.2-AdapterReasoningEffort.test.ts` RE-4; default 'none' pineado en `F2-AdapterMetadata.test.ts:136-137`).
- **`drop_params: true`** (YAML, por deployment y global) — el workaround para proveedores sin soporte: "`'minimal'` caps the thinking; drop_params: true silently discards the key on providers without support (groq, mistral)" (`LiteLLMAdapter.ts:793-797`).
- **`extra_body`: NO SE USA** — 0 ocurrencias en src/. El passthrough es directo en el body.
- **El problema histórico de `thinking`/reasoning de DeepSeek quedó ATENDIDO por diseño integrado:** (a) default 'none' global (F4.6.1, evidencia mwcgh5kd), (b) 'minimal' solo lecciones (F4.6.2), (c) maxTokens 24,576 para el presupuesto de reasoning (F4.6 Fix 2), (d) gate WP1: `finishReason` de límite de tokens es evidencia AUTORITATIVA de truncamiento y un candidato así NUNCA se acepta (`AIAdapter.ts:100-105`; `ContentGenerationService.ts:1020-1045`). La vía `extra_body`/`thinking: disabled` con endpoint simulado NO está integrada ni documentada en el repo — NO VERIFICADO.
- **Otros puntos 1.84.0 manejados en código:** extracción del cooldown del router ("Try again in 60s", `LiteLLMAdapter.ts:362-378`), propagación de `body.metadata` a `kwargs.metadata` (L803-805), firmas de hooks del callback Python verificadas contra 1.84.0 (`aicf_callbacks/telemetry.py:14-25`), eliminación de credenciales server-side en `/model/info` (`LiteLLMAdminClient.ts:28-35`), fixes de schema Prisma (`docker-compose.yml:31,57,137`).
- **Relacionado (F4.1):** gpt-oss-120b era REASONING y quemaba los 4,096 tokens → swap a gpt-oss-20b (`F41-GroqIntegration.test.ts:22-29`).

---

## 5. Gestión de tokens, límites, respuestas parciales, errores y reintentos (respuesta a §2.8-11)

- **maxTokens por ruta:** lecciones main 24,576; chunked 8,192/chunk (3 intentos/chunk, `LessonChunkGenerator.ts:176-178,244`); histórica contentGenerator 4,096; curriculum 8,192; assessment 4,096; gates 4,096/6,144; research 2,048; asesor 200.
- **finishReason 'length':** predicado `isTokenLimitFinishReason` (`AIAdapter.ts:100-105`) — "AUTHORITATIVE truncation evidence… can NEVER be accepted as a complete artifact". Gate WP1 (`ContentGenerationService.ts:1020-1045`): rechazo ANTES de cualquier heurística y regeneración DENTRO del mismo bucle acotado; nunca ruta alternativa ni post-parcheo.
- **Reintentos acotados:** `MAX_COMPLETENESS_ATTEMPTS = 3` (L880); feedback de truncamiento sanitizado fijo (L115-120); agotamiento → error tipado "failing safely instead of accepting an incomplete lesson" (L1133-1141) → **abort fail-closed del curso**: `lessons: [] + generationMode 'FAILED'` (L589-600) → CourseWorker aborta `no_lessons_generated` ANTES de assessment/packaging (`CourseWorker.ts:798`).
- **Anti-validez de parciales:** rechazo de fallback templates pre/post-aceptación (L1100-1108, L1155-1163); gate de completitud con `blockingCompletenessDefects` (L1111-1124); ruta chunked valida TODAS las secciones + ensamblaje 1.200-2.400 palabras (`LessonChunkGenerator.ts:210-215`) con `CHUNK_TRUNCATION_EXHAUSTED`/`ASSEMBLY_WORD_COUNT_OUT_OF_RANGE` fail-closed.
- **Transporte:** LiteLLM es la ÚNICA capa de retry (adapter = 1 HTTP por chat, `LiteLLMAdapter.ts:32-43`); cooldown gate cliente scope GATEWAY (L732-783); pacing 12s entre lecciones (RPM 5 de Gemini, `ContentGenerationService.ts:444`).
- **Ensamblaje:** las lecciones se ensamblan desde el spec (objetivos por lección) + research + knowledge base + veredictos del asesor semántico (SUPPORTED/PARTIAL/UNSUPPORTED/CONTRADICTED/ABSTAIN, presupuesto 3/lección 10/curso, `ZAISemanticAssessor.ts:26-28`); `course.md` se compone de las lecciones reales.
- **Telemetría por lección:** `{attempts, promptTokens, completionTokens, model, n9Retries, n9Failures}` (L155-168,379-389) + diagnóstico durable `lesson-generation-failure.json` con sizing exacto de prompts, provider/model HTTP, Retry-After, LiteLLM call id (L460-570).

---

## 6. Variables de entorno relacionadas con IA (SOLO nombres — ningún valor inspeccionado)

**Credenciales de proveedores:** `GEMINI_API_KEY`, `GOOGLE_API_KEY`, `GROQ_API_KEY`, `DEEPSEEK_API_KEY`, `MISTRAL_API_KEY`, `COHERE_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `OPENROUTER_API_KEY`, `CEREBRAS_API_KEY`, `NVIDIA_NIM_API_KEY`(+`_BASE_URL`), `SAMBANOVA_API_KEY`, `REQUESTY_API_KEY`, `DEEPINFRA_API_KEY`, `FIREWORKS_API_KEY`, `XAI_API_KEY`, `PERPLEXITY_API_KEY`, `TOGETHER_API_KEY`, `ZAI_API_KEY`, `HF_TOKEN`.

**Gateway LiteLLM:** `LITELLM_BASE_URL`, `LITELLM_API_KEY`, `LITELLM_MASTER_KEY`, `LITELLM_TIMEOUT_MS` (=300000), `LITELLM_PORT`, `LITELLM_SALT_KEY`, `LITELLM_DB_USER/_DB_PASSWORD/_DB_NAME`, `LITELLM_UI_USER/_UI_PASSWORD`.

**Política routing/FREE_ONLY/gasto:** `DEFAULT_MODEL`, `AICF_FREE_ONLY_PROVIDERS`, `AICF_FREE_ONLY_APPROVAL_PATH`, `AICF_LITELLM_CONFIG_PATH`, `AICF_SPEND_AUTHORIZATION_PATH`, `AICF_AUTO_DISCOVERY_ENABLED`, `AICF_AUTO_DISCOVERY_INTERVAL_MINUTES`, `AICF_AUTO_UPDATE_LITELLM`, `AI_RUNTIME_ENABLED`.

**Presupuesto/telemetría/auth:** `LLM_BUDGET_DB_PATH`, `AICF_CALL_LEDGER_DB_PATH`, `AICF_TELEMETRY_SINK_TOKEN`, `AICF_TELEMETRY_DRAIN_TIMEOUT_MS`, `AICF_GENERATION_AUTH`.

**Investigación/imágenes:** `TAVILY_API_KEY`, `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_API_TOKEN`, `HF_TOKEN`, `STABLE_HORDE_KEY`, `POLLINATIONS_TOKEN` (huérfana — ver doc 05), `KROKI_SERVER_URL`.

---

## 7. Síntesis de respuestas (sección 2 del mandato)

1. **¿Qué servicio invocaba DeepSeek?** La ruta main de lecciones: `ContentGenerationService.generateFromSpec` → chat con `lessonModel` (hoy alias; con autorización, `deepseek/deepseek-v4-flash`). Ninguna otra etapa lo pide explícito.
2. **Entradas:** spec curricular (objetivos por lección) + research.json + knowledge-base + veredictos del asesor semántico + locale/país.
3. **Instrucciones:** prompt `premiumLesson` de `PromptOrchestrator.ts:80-85` (secciones obligatorias Bienvenida/Contacto/FAQ/Accesibilidad; 1.500-2.000 palabras; localización regulatoria por país; marcadores de evidencia [URL]).
4. **División del trabajo:** curso→módulos→lecciones desde el spec; 1 lección = 1 llamada main (o 4 chunks de 8,192 en ruta chunked); assessments por batches (LOTE 5C).
5. **Etapas con DeepSeek (histórico F4.6.3):** solo lecciones. Hoy: ninguna explícita.
6. **Etapas con Gemini/otros:** todas las demás vía alias (Gemini order-1; Groq/Mistral failover; DeepSeek order-2 = riesgo P8).
7. **Modelo por producto:** currículum/contenido/evaluaciones/rúbricas/actividades — ver tabla §1.2 (actividades son deterministas; rúbricas deterministas/comerciales; PremiumRubric16 no usa LLM).
8. **Parámetros:** temp 0.4 curriculum; maxTokens por tabla; reasoningEffort minimal (lecciones)/none (resto); drop_params.
9. **Tokens/límites/reintentos:** §5.
10. **Ensamblaje:** §5.
11. **Anti-incompleto:** gate WP1 finishReason + completitud + fail-closed de curso.
12. **Qué cambió con `aicf-default`:** lecciones dejaron de pedir DeepSeek explícito; el grupo dedicado quedó huérfano; el pipeline entero ya usaba 'default'→alias, así que el efecto neto fue confinar TODO el tráfico al pool free (con DeepSeek failover P8).
13. **¿Qué puede seleccionar el router?** Cualquier deployment del grupo `aicf-default` (least-busy) — incluido DeepSeek paid por failover (P8). El grupo dedicado solo con string exacto (nadie lo pide hoy).
14. **¿Configuración = comportamiento?** Sí, con la excepción documentada P8.

---

*Continúa en `03_PIPELINE_GENERACION_COMPLETO.md`.*
