# 01 — BASELINE HISTÓRICO: reconstrucción del sistema original

**Auditoría forense integral AICF V5.2 — 2026-12-02**
**Modo: solo lectura. Ningún archivo del repositorio fue modificado durante la investigación.**

---

## 0. Hallazgo crítico de partida (lectura obligatoria)

El repositorio auditado en `/home/z/my-project/AICF-V5` **no contiene el historial Git citado en el mandato de auditoría**. Verificación directa:

| Commit citado | Descripción recibida | ¿Existe como objeto Git? | Veredicto |
|---|---|---|---|
| `3e50ee0` | 10-nov: DeepSeek V4-Flash como modelo principal | **NO** (`git cat-file -t` → "Not a valid object name") | **NO VERIFICADO** — 0 ocurrencias de la cadena en todo el árbol |
| F4.5 (11-nov) | Autorización histórica de uso pagado de DeepSeek | (no es commit) | **CONFIRMADO** por `src/lib/ai/free-only-approval.json` (approvedAt 2026-11-10, versión "F4.5-2026-11-11") y `docs/P4-FREE-ONLY-APPROVAL-CONTENIDO.md:20-23` |
| `26e96ff` | 14-nov: DeepSeek lecciones / Gemini evaluaciones | **NO** como objeto | **HISTÓRICO REFERENCIADO** — citado textualmente en `src/lib/ai/PrimaryModelPolicy.ts:17` ("F4.6.3 asignaba DeepSeek explícito a lecciones (commit 26e96ff)") y `scripts/f4.6.3-p1b-entrypoint.ts:786-787` |
| `080748d` | 15-nov: `model_name` explícito | **NO** como objeto | **CONFIRMADO POR EFECTO** — `AICF_PLAN_MAESTRO_V2_4_1_ADDENDUM.md:34` ("080748d fix(f4.6.3.1): add deepseek/deepseek-v4-flash model_name to litellm-config.yaml") + el quinto deployment existe físicamente en `litellm-config.yaml:35-44` |
| `ef8b447` | 29-nov: sustitución por `aicf-default` | **NO** como objeto | **CONFIRMADO POR EFECTO Y CITA** — `docs/F4.6.3-P7-B-USO.md:7,53,72`; comentario canónico en `ContentGenerationService.ts:966`; `PrimaryModelPolicy.ts:17-25` |
| `e2f7643200c9...` | HEAD reportado en la última fotografía | **NO** como objeto | **DOCUMENTADO** — `MIGRATION-METADATA/git-head.txt:1` lo registra como HEAD del repositorio real del operador (rama `feat/f2c-repair-002`, `MIGRATION-METADATA/git-branch.txt`) |
| `4309c7d6b547...` | Base de comparación reportada | **NO** como objeto | **NO VERIFICADO** — 0 referencias en todo el árbol y la documentación |

**Estado Git real del entorno auditado** (root del repo: `/home/z/my-project`; AICF-V5 es subdirectorio):

- Rama única `main`, sin tags, sin remote (`git branch -a`, `git tag`).
- Solo 6 commits, todos de 2026-12-01/02, con mensajes UUID de automatización:
  - `69b0ecd` 2026-12-01 13:21 "Initial commit" (solo `.env`, `.gitignore`, `download/README.md`)
  - `f7de053` 2026-12-01 15:15 (import de la migración — 1.944 archivos)
  - `ac3c21d` 2026-12-01 23:34, `34dc0d8` 2026-12-02 00:14, `d23a0fb` 2026-12-02 02:42, `be4711c` 2026-12-02 03:51 (HEAD actual)
- Patrón de commits-UUID ya documentado en la era v3 (`AICF_CURRENT_REAL_ARCHITECTURE_AND_OPERATION.md:16`: "empty automation commit with UUID message — no code change").

**Consecuencia metodológica:** la reconstrucción histórica de este documento NO puede apoyarse en `git log/show/blame` de los commits citados. Se reconstruye con evidencia secundaria verificable: (a) `MIGRATION-METADATA/` (HEAD, rama, 4.898 archivos trackeados, hashes FROZEN), (b) `SHA256SUMS-EXPORT.txt` (1.943 hashes del estado migrado), (c) comentarios de código que citan commits y decisiones con fecha, (d) `worklog.md`, `NORMATIVA/` y `docs/` (cronología declarada), (e) artefactos físicos (`courses/*-failure.json`, `.bak-*`, ZIPs). Toda afirmación se etiqueta: **CONFIRMADO / HISTÓRICO / NO VERIFICADO / PENDIENTE / BLOQUEADO**.

---

## 1. Las cuatro eras del proyecto (cronología maestra reconstruida)

### Era 1 — AICF v3 con Z.ai GLM (≈ sept 2026) — HISTÓRICO

| Hito | Evidencia |
|---|---|
| Infraestructura runtime M08/M18/M21, 18 rutas `/app/api/runtime/*`, CourseWorker/AIFactory | `AICF_CURRENT_REAL_ARCHITECTURE_AND_OPERATION.md:249-257,904` |
| **Corrida real LIVE-VERIFICADA 2026-09-24** — curso "Cloud Security Architecture" (job `mug2gt0x-z2sy`, 3m43s): research+curriculum con **glm-4-air**, contenido con **glm-4-flash** vía `'default'`; 55 artefactos, 11 exports, ZIP 196 KB; resultado **REJECTED** (premiumScore 59 < 90; 75% de lecciones fallback; cobertura assessment 50%). Persistencia **en memoria** → todo perdido al reinicio | `AICF_CURRENT_REAL_ARCHITECTURE_AND_OPERATION.md:5,82,98-157,671-691,981-991` |
| Pérdida FASE 49-63 por `git reset` (dashboard, GeminiAdapter, improve, versioning) y restauración FASE 25A/B/C (47 archivos: course-studio, commercial/PremiumRubric16 1400L, CommercialReadinessScorer, CountryCatalogExtended, delivery/) | `AICF_CURRENT_REAL_ARCHITECTURE_AND_OPERATION.md:299-323,993`; `REGRESSION_RECOVERY_FINAL_REPORT.md:7-32` |

### Era 2 — v3 LOTES (2026-10-20 → 10-26) — HISTÓRICO (worklog verificable)

L15-WIRE (cablear país/scorer/commercialObjective al pipeline), F4B.1 (persistencia binaria + inyección de imágenes), F4B.3 (ZIP tras gates), F4B.4 (sistema de releases con kill-switch; publicación HTTP bloqueada — decisión 8), F4B.5 R3 (visibilidad releases). Baseline de la era: "2258 pass / 22 fail / 2 errors" (`worklog.md:183`). Commits citados en el worklog: `e0ddeca`, `2ed85b5`, `5da2210`, `ba7042b`.

### Era 3 — v5.2 en Windows del operador (nov 2026) — HISTÓRICO con citas cruzadas

| Fecha | Hito | Evidencia |
|---|---|---|
| 2026-11-01 | Restore canónico → **F1 LLMCallBudget** (200 llamadas/job, SQLite) | `docs/F1-LLM-CALL-BUDGET.md:3,10` |
| nov | **F2 telemetría** + **R-28** (LiteLLM **1.84.0 fijada**; guard de escritura del YAML) | `docs/F2-LLM-TELEMETRY.md:1-5,291-400`; `docs/R28-WRITE-GUARD.md` |
| 2026-11-05 | P3-B1/B2 PoolMutationGuard + registro de proveedores | `docs/P3B1-B2-POOL-GUARD-AND-REGISTRATION.md:1-7` |
| 2026-11-06 | **WP1 P0 SAFETY** (auth generación, gates truncamiento, FREE_ONLY fail-closed) | `docs/WP1-P0-SAFETY.md:1-4,88-98` |
| **2026-11-10/11** | **F4.5: autorización pagada de DeepSeek** (~US$0,05-0,08/curso estimado) | `free-only-approval.json:31-37`; `docs/P4-FREE-ONLY-APPROVAL-CONTENIDO.md:20-23`; `docs/continuity/DECISIONES_Y_DISCREPANCIAS.md:52-61` (D-05) |
| nov (F4.6 Fix 2) | maxTokens lecciones 12.288 → **24.576** (canary: 3 intentos DeepSeek con `finishReason='length'` a ~1.2-1.4K palabras) | `ContentGenerationService.ts:972-985` |
| nov (F4.6.1) | `reasoning_effort` default **'none'** (canary `mwcgh5kd-grx2`: 9/12 assessments con contentChars=0) | `LiteLLMAdapter.ts:798` |
| nov (F4.6.2) | `'minimal'` SOLO lecciones | `AIAdapter.ts:46-52`; `F46.2-AdapterReasoningEffort.test.ts:23-27` |
| nov (F4.6.3, commit `26e96ff`) | **DeepSeek explícito para lecciones**; reorder gemini 1 / deepseek 2 | `PrimaryModelPolicy.ts:17`; `scripts/f4.6.3-p1b-entrypoint.ts:786-787` |
| nov (F4.6.3.1, commit `080748d`) | Grupo dedicado `model_name: deepseek/deepseek-v4-flash` en el YAML | `AICF_PLAN_MAESTRO_V2_4_1_ADDENDUM.md:34`; `litellm-config.yaml:35-44` |
| 2026-11-25 23:12-23:16Z | **4 intentos reales de generación fallidos** (502 red en CurriculumPlanner) | `courses/course-mwwq{ndis,pdyz,rbu7,ta4y}-*/curriculum-generation-failure.json` (CONFIRMADO, artefactos en disco) |
| 2026-11-25/26 | WP2.2 (learning design + excepción FROZEN #7 CourseWorker `c6954a38`→`37f6878c`), WP2.3 (blueprint), WP3 boundary | `AICF_PLAN_MAESTRO_V2_4_1_ADDENDUM.md:16-19`; `WP3-CIERRE-FORMAL.md:102-105` |
| **2026-11-28** | **Decisión Opción C del operador**: NO canary, FREE_ONLY/US$0 se mantiene, no DeepSeek paid; plan P7+B (forzar free-only en CGS:903) | `NORMATIVA/ENTREGA-30NOV2026.md:93-113` |
| 2026-11-29 | P1a preflight PASS (HEAD `9fe3384` — **último estado documentado con DeepSeek explícito en CGS:903**); **P7+B / commit `ef8b447`**: `deepseek/deepseek-v4-flash` → `aicf-default` | `F4.6.3-READINESS-SPEC.md:102-178`; `docs/F4.6.3-P7-B-USO.md:3-7,50-59` |
| 2026-11-29 | Auditoría final → **P8 bloqueante**: DeepSeek paid order-2 permanece en el pool `aicf-default` (failover posible sin autorización) | `NORMATIVA/ENTREGA-30NOV2026.md:139-197` |
| 2026-11-30 | **ENTREGA-30NOV2026** (HEAD `f896a39`): declaración oficial de estado | `NORMATIVA/ENTREGA-30NOV2026.md:29-33` |
| 2026-11-29 19:04 | Export de migración: `AICF-MIGRACION-20261129-190419.zip` (1.944 archivos, **SIN `.git`**; rama/HEAD declarados `feat/f2c-repair-002` / `e2f7643`) | `INFORME_DE_ENTREGA.md:18-26`; `MIGRATION-METADATA/*` |

### Era 4 — Sandbox (2026-12-01 → 12-02) — CONFIRMADO (git local verificable)

| Fecha | Hito | Evidencia |
|---|---|---|
| 2026-12-01 | WP3 ejecutado independiente 24/24 PASS; **WP4-WP7 implementados offline** (baseline 2303 pass/28 fail → 2370/28, 0 fallos nuevos); F2C-REPAIR-002 (T1 seguridad, T2 ImproveAffectedModules, T3 bloqueo resume documentado); entrega integral `download/AICF_V5.2_ENTREGA_INTEGRAL.zip` | `docs/continuity/DECISIONES_Y_DISCREPANCIAS.md:27-32`; `INFORME_DE_ENTREGA.md:30-59`; `docs/implementation/R5-WP6-RESUME-CHECKPOINT-BLOCKER.md` |
| 2026-12-02 02:28 | Entrega `AICF_V5.2_FINALIZACION_INTEGRAL_ENTREGA_20261202.zip` (13 archivos) → **auditada y rechazada** (5 asuntos) | Auditoría previa del operador; ZIP presente en `public/` |
| 2026-12-02 03:08-03:51 | Reparación: GET→read-only + POST rebuild, test aislado, viewer, BFF delivery; entrega `AICF_V5.2_FINALIZACION_INTEGRAL_REPAIR_20261202.zip` (23 archivos) y commit `be4711c` | `git show --stat be4711c`; backups `.bak-20261202-030842` en el árbol |

---

## 2. Definición operativa del BASELINE para la comparativa

Por las limitaciones del git local, el **baseline verificable** de esta auditoría es:

> **BASELINE = estado documentado `e2f7643` (rama `feat/f2c-repair-002` del operador), materializado físicamente en el commit de importación `f7de053` del sandbox (2026-12-01 15:15), con integridad certificada por `SHA256SUMS-EXPORT.txt` (1.943 hashes) y `MIGRATION-METADATA/frozen-hashes.txt` (FROZEN 8/8 — re-verificado en esta auditoría: 8/8 coinciden con `git hash-object`).**

El **ESTADO ACTUAL** es el árbol de trabajo del sandbox (HEAD `be4711c` + cambios sin commit, que corresponden exactamente al contenido del REPAIR 20261202 — verificado por el agente de entregas: los 8 archivos del changeset están en el árbol en el estado FINAL del REPAIR, 8/8 hashes).

### Estados clave para la pregunta "¿cuál era el sistema original?"

1. **Último estado fiel ANTERIOR a las modificaciones de routing** (dentro de lo documentado): el rango `26e96ff`→`9fe3384` (era F4.6.3, nov 2026), en el que las lecciones pedían explícitamente `deepseek/deepseek-v4-flash` y el resto del pipeline resolvía `'default'` → pool con Gemini order-1. **El canary de ese estado jamás se ejecutó con éxito** (F4.6.3-READINESS-SPEC: NO-GO; `NORMATIVA/F4.6.3-READINESS-SPEC.md:6,23`). Estado NO PRESENTE como objetos Git aquí — HISTÓRICO.
2. **Último estado con DeepSeek explícito documentado**: `9fe3384` (P1a preflight, 2026-11-29) — HISTÓRICO, citado en `F4.6.3-READINESS-SPEC.md:102-178`.
3. **El cambio de routing**: `ef8b447` (P7+B, 2026-11-29) — CONFIRMADO POR EFECTO (código actual + docs).
4. **Estado migrado al sandbox** (BASELINE de la comparativa): `e2f7643` — DOCUMENTADO.

---

## 3. Qué introdujo cada era (mapa de origen de componentes)

| Componente | Era de origen | Evidencia de introducción |
|---|---|---|
| CourseWorker spec-first, CoursePipeline, AIFactory, módulos runtime M08/M18/M21 | Era 1 (v3) | `AICF_CURRENT_REAL_ARCHITECTURE_AND_OPERATION.md:249-257,904` |
| Dashboard course-studio, commercial/PremiumRubric16+CommercialReadinessScorer, CountryCatalogExtended, delivery/ | Era 1 (restauración FASE 25A/B/C) | `REGRESSION_RECOVERY_FINAL_REPORT.md:13-32` |
| Sistema de releases (ReleaseRegistry/Allowlist/CourseReleaseService/CommercialDistributionGate), publicación bloqueada | Era 2 (F4B.4) | `worklog.md:258-322` |
| L15-WIRE (país→prompt, scorer comercial, manifest comercial) | Era 2 | `worklog.md:106-171` |
| F1 presupuesto, F2 telemetría, R-28, P3-B1/B2, WP1 guards, FreeOnlyRoutingGuard | Era 3 | docs/F1, F2, R28, P3B1, WP1 |
| F4.5 excepción DeepSeek paid + pool 4 deployments | Era 3 | `free-only-approval.json` |
| F4.6.x tokens/thinking + F4.6.3/F4.6.3.1 modelo explícito por etapa | Era 3 | comentarios de código citados en `02_DEEPSEEK` |
| WP2.2/WP2.3 (aprobaciones pedagógicas del operador) + excepción FROZEN #7 | Era 3 (nov 25-26) | `AICF_PLAN_MAESTRO_V2_4_1_ADDENDUM.md:16-17` |
| WP4 SpendAuthorization/SpendLedger/PrimaryModelPolicy, WP5 chunking, WP6 jobs durables SQLite, WP7 sesión BFF, ImproveAffectedModules, seguridad delivery (GET/POST), DeliveryPanel/Viewer | Era 4 (sandbox) | `INFORME_DE_ENTREGA.md:30-59`; commits del sandbox |

---

## 4. Verificaciones de integridad realizadas sobre el baseline (CONFIRMADO)

| Verificación | Resultado |
|---|---|
| FROZEN 8/8 (`git hash-object` vs `MIGRATION-METADATA/frozen-hashes.txt`) | **8/8 COINCIDEN** (PremiumQualityGate `7fc1e5ab…`, AssessmentBuilder `343cca44…`, ResearchEngine `0722c9fc…`, CommercialReadinessScorer `c07447b2…`, PremiumRubric16 `fa0f8568…`, QualityChecks `bd0bb5ea…`, CourseWorker `37f6878c…`, ContentGenerator `ecf171b7…`) |
| `free-only-approval.json` SHA-256 | `f85b3d03c2f005f07efc2e250ee5fde25fbdc2c7289d75cec31eb8ccfe1cc067` — coincide con el pin `F4-FreeOnlyApproval.test.ts:161` |
| `litellm-config.yaml` SHA-256 | `bdaa6158cd4b68f5095495e9dd7bb2fa61e5b1119bda01f7a93960e2dde9cc52` — coincide con PROTECTED-FILES-REPORT del REPAIR |
| Contenido del ZIP REPAIR 20261202 | 23 archivos, 22/22 hashes OK contra su SHA256SUMS.txt (ver `08_WP3_WP7_F2C` §4) |

**Nota de auditoría:** `MIGRATION-METADATA/frozen-hashes.txt` contiene hashes **blob SHA-1 de Git** (formato `git hash-object`), no SHA-256 crudos. Una comparación con `sha1sum` del archivo produce divergencia aparente (falsa alarma registrada y descartada durante esta auditoría; el método correcto es `git hash-object`).

---

## 5. Limitaciones declaradas de esta reconstrucción

1. Los commits `3e50ee0`, `26e96ff`, `080748d`, `ef8b447`, `e2f7643`, `4309c7d` **no son verificables directamente** en este entorno (no existen como objetos). Sus efectos y citas textuales SÍ lo son (columna "Veredicto" de §0).
2. `4309c7d` (base de comparación reportada) no tiene **ninguna** referencia en el árbol: NO VERIFICADO. La comparativa cuantitativa de `09_COMPARATIVA` usa por tanto el baseline `e2f7643`≈`f7de053`.
3. Los directorios `experiments/` (2.907 archivos del repo original, incl. `experiments/short-answer-calibration/` con el golden-set) y los 40 cursos con artefactos completos **no viajaron en la migración** (`MIGRATION-METADATA/git-tracked-files.txt` lista el catálogo; `INFORME_DE_ENTREGA.md:102` documenta la exclusión). Evidencia de calibración pedagógica: NO PRESENTE aquí.
4. Las fechas de los hitos de la Era 3 provienen de la documentación del propio proyecto (worklog/docs); no pueden contrastarse con git en este entorno.

---

## 6. Respuesta a las 7 preguntas del mandato (§1)

1. **Último commit fiel al funcionamiento anterior a las modificaciones de routing**: no verificable como objeto; documentalmente, el rango `26e96ff`→`9fe3384` (lecciones con DeepSeek explícito; canary nunca exitoso). El cambio de routing es `ef8b447` (2026-11-29).
2. **Último estado conocido con lecciones DeepSeek explícito**: `9fe3384` (P1a, 2026-11-29); tras `ef8b447` la política WP4 (PRIMARY_PAID_PAUSED) gobierna el alias.
3. **Commits que introdujeron etapas/servicios/generadores/validadores/exportadores**: ver §3 (mapa por eras); los grandes bloques son FASE 45-65 (Era 1), F4B.x (Era 2), WP1-WP7 (Eras 3-4).
4. **Cambios posteriores que modificaron su funcionamiento**: F4.6.x (tokens/thinking), F4.6.3/F4.6.3.1 (modelo por etapa), Opción C + ef8b447 (alias), WP4-WP7 (persistencia/sesión/jobs), reparación de delivery 2026-12-02.
5. **Archivos reemplazados/eliminados/desinvocados**: `AssessmentBuilder/QuizBuilder/ExerciseBuilder` (vía legacy AIFactory desinvocada), JobEngine/CoursePipeline (huérfanos), JobEngine in-memory reemplazado por CourseJobStore SQLite, GeminiAdapter perdido en el reset FASE 49-63 (Era 1), grupo dedicado DeepSeek huérfano desde ef8b447. Inventario completo en `07_COMPONENTES_HUERFANOS`.
6. **Componentes previos desconectados hoy**: capa runtime completa (módulos/stages/pipeline del runtime dormidos), 192 archivos huérfanos (45,6% de `src/lib/runtime`). Ver doc 07.
7. **Funcionalidades posteriores que mejoraron el producto**: WP1 guards fail-closed, F1/F2 presupuesto/telemetría, sistema de releases F4B.4, WP6 jobs durables, WP7 sesión BFF, seguridad delivery GET/POST + Viewer integrado y probado, WP4 política de modelo principal auditable.

---

*Continúa en `02_DEEPSEEK_Y_PRUEBAS_GENERACION.md`.*
