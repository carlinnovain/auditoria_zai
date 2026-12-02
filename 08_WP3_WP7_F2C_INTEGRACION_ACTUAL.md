# 08 — WP3–WP7 Y F2C: qué se logró integrar realmente + auditoría de las entregas

**Auditoría forense integral AICF V5.2 — 2026-12-02. Solo lectura.**

---

## 1. Verificación paquete por paquete (nombres de WP ≠ finalización demostrada)

| Paquete | Qué declara | Qué está EN CÓDIGO | Tests que lo prueban | Veredicto |
|---|---|---|---|---|
| **WP3** (research/fuentes/límites de procedencia) | Cierre D1-b por encuadre ADN (invariantes fail-closed, research verificable sin Wikipedia, reutilización, trazabilidad) | `ResearchAcquisitionService.ts` (Tavily, perfiles por país, procedencia url/provider/retrievedAt/hash, budget ledger 300/mes 30/job), `WP3-ResearchBoundary` | `WP3-ResearchBoundary.test.ts` — **24/24 PASS** (ejecutado 2 veces: sandbox independiente `PRUEBAS_Y_LIMITACIONES.md:16`) | **INTEGRADO y VALIDADO** |
| **WP4** (spend/ledger) | Plano B de autorización de gasto separado del approval F4.5 | `SpendAuthorization.ts` (spend-authorization.json ausente = US$0, fail-closed), `SpendLedger.ts` (reserva ANTES de la llamada), `LLMCallLedger.ts` (tabla `llm_call_ledger`), `PrimaryModelPolicy.ts` (PRIMARY/PRIMARY_PAID_PAUSED/NOT_PRIMARY_STAGE) | `WP4-SpendAuthorizationAndLedger.test.ts` (26) | **INTEGRADO y VALIDADO** (offline; sin llamada pagada real — correcto bajo US$0) |
| **WP5** (chunking) | Colisión estructural 4096-vs-1500 resuelta | `chunking/LessonChunkGenerator.ts` (4 chunks × 8,192, 13 secciones premiumLesson, 1.200-2.400 palabras ensambladas, gates por chunk), grupos ≤4 módulos si >7 (D-04 calibrado a >7) | `WP5-ChunkingAndGroupPlanning.test.ts` (13); adaptados `5ER3-P1-FallbackIntegrity`, `I1-Completeness` | **INTEGRADO y VALIDADO** |
| **WP6** (jobs durables) | Fix del 409 improve-after-restart | `CourseJobStore.ts` reescrito durable SQLite (API idéntica), `journal/StageJournal.ts` (8 estados), `/api/jobs` + resume con guards | `WP6-DurableJobStore.test.ts` (7), `WP6-JobsApi.test.ts` + child (9+) | **INTEGRADO y VALIDADO** — PERO resume = re-ejecución completa (bloqueo FROZEN, doc 03 §7) |
| **WP7** (sesión/UX) | Login operador + polling real + estado FREE_ONLY visible | `/api/bff/session` (login timing-safe, sesión generation-capable), polling jobId cada 4s, `operator-session.tsx` (route/paused/pausedPolicy/effectiveModel/resumeHint), proxies BFF de aprobaciones WP2.2/2.3, sección Jobs con resume | `bff.test.ts` (13), `WP7-E2E.test.ts` + child (9) | **INTEGRADO y VALIDADO** (E2E offline con mocks) |
| **F2C-REPAIR-002** (T1-T3) | T1 seguridad; T2 affectedModules; T3 resume | T1 guards; T2 `/api/improve` affectedModules derivado del alignmentReport REAL (M1-M7); T3 **NO se implementó continuación durable** — bloqueo técnico documentado con exactitud | `ImproveAffectedModules.test.ts:103`, `F2C-RequestFailed`, `F2C-AdapterRequestFailed`, `F2C-MigrationConcurrency.child`, `R5-WP6-RESUME-CHECKPOINT-BLOCKER.md` | **T1/T2 INTEGRADOS; T3 BLOQUEADO (FROZEN) y documentado honestamente** |
| **ImproveAffectedModules** | Derivación real de módulos afectados | ver T2 arriba | suite propia | **INTEGRADO y VALIDADO** |
| **WP22 / WP23** (históricos Era 3) | Aprobaciones del operador de diseño/blueprint | `LearningDesignBuilder` + rutas GET/POST + `CurriculumBlueprintGate` (12 reasonCodes) + `curriculum-blueprint-approval.json`; **excepción FROZEN #7 CourseWorker c6954a38→37f6878c documentada** (`WP3-CIERRE-FORMAL.md:102-105`) | `WP22-LearningDesign(Approval)`, `WP22-FrozenProtection` (verifica el pin 37f6878c), `WP23-BlueprintApproval`, `WP23-ImproveGate`, `WP21-*` | **INTEGRADOS y VALIDADOS** |
| **Seguridad Jobs API y BFF** | Guards en jobs | `GenerationAuthGuard` en `/api/jobs*` (F2C-REPAIR-002), BFF con sesión | jobs API tests | **INTEGRADO y VALIDADO** |

**Bloqueo expresamente incluido (mandato §10):** **Resume durable** — `CourseWorker.ts` FROZEN #7 (blob `37f6878c…`, verificado). Pipeline lineal monolítico, cero escrituras de checkpoint, `VALID_TRANSITIONS` prohíbe `failed→running`, ArtifactRegistry en memoria sin dedupe. El resume actual es re-ejecución completa con clave nueva, honestamente etiquetada. La continuación durable requiere excepción FROZEN autorizada o re-arquitectura (~10 fronteras). **NO se modificó ningún archivo FROZEN.**

---

## 2. Distingos del mandato (§10)

- **Funcionalidad original conservada:** pipeline spec-first, pedagogía MCQ/SA, releases, gates, FROZEN 8/8 íntegros.
- **Funcionalidad original reemplazada:** builders Épica 8 (por AssessmentBlueprint+ContentGenerator), JobEngine in-memory (por CourseJobStore), ExportManager/ZipBuilder legacy (por exporters+ZipExporter).
- **Funcionalidad nueva (Era 4):** WP4-WP7, ImproveAffectedModules, seguridad delivery, Viewer, política de modelo auditable.
- **Integración efectiva:** WP3 (24/24), WP4 (26), WP5 (13), WP6 (16), WP7 (22), F2C T1/T2.
- **Integración parcial:** resume (re-ejecución), WP3 Etapa 3 Tavily (D3 + cuenta pendientes del operador).
- **Integración simulada:** ninguna en WP3-WP7 (la E2E es offline con mocks, declarado).
- **Aún huérfanos:** ver doc 07 (192 archivos).
- **Trabajo bloqueado:** Resume durable (FROZEN #7), P8 (YAML protegido), P2 (tarifas), R4 (script del operador), Tavily D3.

---

## 3. Evolución de la suite de pruebas (declarada y documentada)

| Momento | Pass/Fail | Fuente |
|---|---|---|
| Baseline pre-WP4 (2026-12-01) | 2303 pass / 4 skip / **28 fail** / 1 error | `INFORME_DE_ENTREGA.md` |
| Post WP4-WP7 | 2370 / 4 / **28** / 1 (0 fallos nuevos, idempotente) | ídem |
| Post entrega integral + repair (2026-12-02, declarado) | 2413 → **2445 pass / 28 fail** (+24 tests delivery nuevos, conjuntos de fallos idénticos) | TEST-REPORT del REPAIR |

Los 28 fallos preexistentes: grupos documentados en `PRUEBAS_Y_LIMITACIONES.md:18-27` — (a) 3 pins hash ContentGenerator; (b) 2 LM-1/LM-2 (esperan DeepSeek explícito, contradicen decisión Opción C — deliberados); (c) 5 PremiumRubric16 (cursos reales ausentes); (d) 7 FASE 32.x fixtures; (e) 3 expectativas del pool (4 deployments — el YAML tiene 5 desde 080748d); (f) 4 LOTE hashes FROZEN obsoletos; (g) R1-R10 route guards child; (h) FASE 30.5B 5.5, 5E-R4 14, P4A/F4-3. **La lista NOMINAL exacta no existe en ningún documento** (los grupos (a)-(f) suman 24; (g)-(h) completan 28 sin nombres).

---

## 4. Auditoría de las entregas ZIP (mandato §12)

### 4.1 Entidades verificadas

| ZIP | SHA-256 | Archivos |
|---|---|---|
| `AICF_V5.2_FINALIZACION_INTEGRAL_ENTREGA_20261202.zip` | `101b057f6e85e3e26e953c6fd8385ebadca79bc5a7f1a9b5a0c25b5efaba4d62` | 13 |
| **`AICF_V5.2_FINALIZACION_INTEGRAL_REPAIR_20261202.zip`** | `fa528efc3e8b4b9cc44f04f95371336fa28831679753e38562a2ed4a8fbde3a1` | 23 |

**El REPAIR SÍ existe** (pregunta expresa del mandato: "si no existe, registra que sigue pendiente" — existe y fue auditado a fondo en staging aislado, sin tocar el repo).

### 4.2 Integridad del REPAIR

- `SHA256SUMS.txt`: **22/22 hashes OK** (auto-excluido como declara el manifest).
- Estructura completa: DELIVERY-REPORT, FILE-MANIFEST, SHA256SUMS, FULL-DIFF.patch, TEST-REPORT, PROTECTED-FILES-REPORT, IMPLEMENTATION-GUIDE, apply-changes.sh, CHANGESET.tsv, TEST-INSTALLER.sh, 5 backups `.pre-repair`, 8 archivos fuente (5 MODIFIED + 3 NEW).
- `CHANGESET.tsv`: hashes BASE = hashes de los backups; FINAL = hashes de los fuentes (coherencia campo a campo).
- **FULL-DIFF.patch: fidelidad 8/8 byte-idéntica** (aplicado sobre el estado previo reconstruido; verificación final de hashes 8/8 OK).
- El REPAIR **se construye SOBRE** la ENTREGA (los 3 fuentes compartidos son byte-idénticos a los backups `.pre-repair`): preserva los cambios válidos, no los descarta.
- Defecto cosmético: `FILE-MANIFEST.txt:9` declara su propio tamaño como 621 B (real 2.500 B) y el TOTAL no cuadra (470.976 vs 469.151 suma vs 471.030 real) — bookkeeping auto-referencial, sin impacto de integridad (el hash del manifest sí cuadra).
- PROTECTED-FILES-REPORT re-verificado INDEPENDIENTEMENTE: FROZEN 8/8 OK (`git hash-object`), `free-only-approval.json` = `f85b3d03…` OK, `litellm-config.yaml` = `bdaa6158…` OK. Escaneo de secretos: limpio. Los 8 archivos del changeset están en el árbol de trabajo EXACTAMENTE en el estado FINAL del REPAIR.

### 4.3 Los 5 asuntos del rechazo — veredictos con evidencia

| # | Asunto | Veredicto | Evidencia clave |
|---|---|---|---|
| 1 | Test `DeliveryOriginAndChain.test.ts` riesgo de borrar curso real (ID fijo + limpieza fuera de tmp aislado) | **CORREGIDO** | Cero `rmSync/unlink/rmdir` en el child; único rmSync del padre sobre su propio `mkdtemp`; `RUN_ID = Date.now()+randomBytes` → IDs únicos `course-f2cr-*`; child con `cwd = ISOLATED_ROOT` que ES la raíz efectiva del `FilesystemCourseStore` (BASE_DIR = `process.cwd()/experiments/fase64/courses`, const de módulo); centinela con deep-hash antes/después (H1); listing del almacén real sin cambios (H2 — trivial en entornos sin experiments/); 4 IDs únicos jamás presentes en el almacén real (H3); igualdad cwd (H4); limpieza limitada a su propio mkdtemp bajo `os.tmpdir()` (H5); abort fail-honest si el fixture preexiste |
| 2 | Ruta `/delivery`: Origin incompleto, sin auth demostrada, rebuild con escritura desde GET | **CORREGIDO** | GET read-only (`readDeliveryStatus` solo lee manifest); rebuild = POST con gates P22 T2 y F4B.4 R2 ANTES del builder + release lock; `authorizeDirectRequest` = GenerationAuthGuard PRIMERO (fail-closed, timing-safe) + Origin cross-origin → 403 incluso con token; rechazo antes de cualquier efecto (GET `:95-97`, POST `:132-135`); Origin ausente ≠ confianza (sin token → 403 siempre; BFF: Origin ausente → 403); regresión R3 §8.7 actualizada |
| 3 | `apply-changes.sh` sin prevalidación/transacción/rollback/no-overwrite/idempotencia | **CORREGIDO (con 2 reservas)** | Fase B prevalida TODO sin escribir (conflicto → exit 1 antes de backups); idempotencia por hash FINAL (no marcadores); no-overwrite divergentes (CONFLICTO + sugerencia diff); NUEVO preexistente distinto → parar; conflicto → cero modificaciones; Fase C backups + `rollback()` que restaura solo lo de esta ejecución y borra solo los NUEVOS de esta ejecución; Fase E verificación final; Fase 0 PROTECTED_EXACT (FROZEN+approval+YAML+.env) y sin git. **Reservas:** (i) el "re-hash del backup contra BASE" que declaran header/DELIVERY-REPORT/IMPLEMENTATION-GUIDE NO está implementado (solo cp); (ii) falta contención de rutas (ver defectos nuevos) |
| 4 | Falta de evidencia de integración visual/funcional del Viewer en DeliveryPanel | **CORREGIDO** | `DeliveryViewer`+`DeliveryPackageDetails` exportados y renderizados con `renderToStaticMarkup` CON el paquete real: G1 iframe presente; G2 src === preview del curso seleccionado; G3 panel con archivos del paquete real; G4 sandbox === 'allow-scripts' exacto, sin same-origin; G5 preview byte-identical + CSP; G6 sonda+hash intactos tras GETs (no auto-rebuild); el panel ya no dispara rebuilds al montar (D2) |
| 5 | Identidad de los 28 fallos baseline vs candidate sin demostrar exhaustivamente | **PARCIALMENTE CORREGIDO** | TEST-REPORT §4: metodología (dos árboles, diff de listas ordenadas vacío, 27 nombres únicos/28 conteos, 20 archivos aislados 405 pass/27 fail en ambos) + tabla de causa raíz por grupos + corroboración estática independiente (los pines `0d747f9a` de D1-Grounding:254 / I1-Completeness:521 sobre delivery/route.ts explican fallos preexistentes inevitables). **FALTA la lista nominal de los 27/28 tests** — sigue siendo una afirmación sobre una verificación, no la verificación empaquetada. Las cifras dinámicas no son re-verificables aquí (sin node_modules y sin permiso de instalar en el repo) |

### 4.4 Defectos NUEVOS encontrados en el propio REPAIR

1. **`apply-changes.sh` — path traversal no validado (medio):** un `CHANGESET.tsv` manipulado con rutas `../` hace escribir fuera de la raíz con exit 0. **PoC reproducido en staging** (creó un archivo fuera del repo simulado). No explotado por el changeset real (las 8 rutas están limpias); el paquete no tiene firma externa. Corrección propuesta: HARD-4a del `UNIFIED-INTEGRATION.patch`.
2. **Backup re-hash declarado pero ausente (bajo):** header `:29-30`, DELIVERY-REPORT §4 e IMPLEMENTATION-GUIDE:71 lo declaran; el código (Fase C) solo hace `cp`. Corrección propuesta: HARD-4b.
3. **FILE-MANIFEST auto-inconsistente (cosmético):** ver 4.2.
4. **(Observación)** H2 trivial en entornos sin `experiments/fase64/courses`; cifras dinámicas no reproducibles sin node_modules.

### 4.5 Veredicto global del REPAIR

**APTO PARA INTEGRACIÓN**, con condiciones: el changeset es íntegro (22/22), fiel (FULL-DIFF 8/8), selectivo (5+3 archivos; FROZEN 8/8, free-only y litellm intactos — re-verificado), corrige efectivamente los asuntos 1, 2 y 3, y aporta evidencia real del 4. Antes de reutilizar el instalador en futuras entregas: parchear contención de rutas e implementar (o retirar la declaración de) el re-hash de backups. Para cerrar el asunto 5 definitivamente: anexar la lista nominal de los 27 nombres/28 conteos.

---

## 5. Sobre la entrega F2C-REPAIR-002 previa

`public/AICF_V5.2_F2C-REPAIR-002_ENTREGA_20261201.zip` existe en el entorno (verificada su presencia; su contenido T1-T3 está descrito en §1). No fue objeto de reclamo en el mandato actual y se mantiene sin cambios.

---

*Continúa en `09_COMPARATIVA_ANTES_VS_AHORA.md`.*
