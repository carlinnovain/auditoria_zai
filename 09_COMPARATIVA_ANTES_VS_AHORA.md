# 09 — COMPARATIVA CUANTITATIVA: ANTES vs. AHORA

**Auditoría forense integral AICF V5.2 — 2026-12-02. Solo lectura.**

---

## 1. Definición de los dos estados comparados (y limitaciones)

- **BASELINE (ANTES):** estado documentado `e2f7643` del operador, materializado en el commit de importación `f7de053` del sandbox (2026-12-01 15:15), íntegro según `SHA256SUMS-EXPORT.txt` (1.943 hashes) y FROZEN 8/8.
- **ESTADO ACTUAL (AHORA):** árbol de trabajo del sandbox = HEAD `be4711c` + cambios sin commit, **que corresponden exactamente al contenido aplicado del REPAIR 20261202** (verificado: los 8 archivos del changeset están en el árbol en el estado FINAL del REPAIR, 8/8 hashes — doc 08 §4.2).

**Limitaciones:** (1) no existe git-ancestro del baseline citado (docs 01) — la comparación es import→actual; (2) el baseline del operador contenía además `experiments/` (2.907 archivos) y 40 cursos que NO viajaron: quedan fuera de esta comparación por ausencia física; (3) los conteos de tests del baseline provienen de la documentación del proyecto (no re-ejecutables aquí sin instalar dependencias en el repo, lo cual está prohibido).

---

## 2. Números duros (verificables en el entorno)

| Indicador | ANTES (f7de053) | AHORA (be4711c + working tree) | Cambio | Cómo se calculó |
|---|---|---|---|---|
| Archivos migrados | 1.944 (`INFORME_DE_ENTREGA.md:21`) | — | — | documentación + git import |
| Archivos con cambio REAL de contenido | — | **68** (25 añadidos + modificados con contenido) | +68 | `git diff --numstat f7de053 HEAD` filtrando 0/0 |
| Archivos "modificados" solo de MODO (permisos) | — | 1.948 (100644→100755) | artefacto del unzip de la migración | `git diff --summary` (mode change) |
| Líneas insertadas/eliminadas (contenido) | — | +8.145 / −424 | — | `git diff --stat` |
| Archivos .ts/.tsx en `AICF-V5/src` | 739 (catálogo del original) | **746** | +7 netos (19 añadidos − baks reemplazos) | `find` vs `MIGRATION-METADATA/git-tracked-files.txt` |
| Archivos de test (`__tests__`) | — | **184** | — | `find` |
| Rutas API montadas (`src/app/api/**/route.ts`) | — | **36** | — | `find` |
| Archivos runtime (`src/lib/runtime`, sin tests) | — | **421** (78 dirs) | — | `find` |
| Conectados al flujo real / huérfanos | — | **229 (54,4%) / 192 (45,6%)** | — | grafo de imports (doc 07 §3) |
| Suite de pruebas (declarado) | 2303 pass / 28 fail / 1 error (pre-WP4) | **2445 pass / 28 fail** (+24 delivery) | +142 pass, 0 fallos nuevos | TEST-REPORT del REPAIR + `INFORME_DE_ENTREGA.md` |
| Generadores / validadores / exportadores (cadena viva) | — | generadores: ContentGenerationService+ContentGenerator, CurriculumPlanner, ResearchAcquisitionService, ActivityGenerator, StoryboardGenerator, ImageGenerator, ShortAnswerGenerator, AssetGenerator; validadores: AssessmentValidator, ShortAnswerValidator, ContentQualityGate, CourseQualityGate, QualityGates, PremiumQualityGate, PremiumRubric16, CommercialReadiness, DeliveryPackageValidator, CurriculumBlueprintGate; exportadores: ExportEngine (12 formatos) + HTML5LearnerPackageBuilder + ZipExporter | — | doc 03 |
| Cursos generados completos en el entorno | 0 | **0** (4 fallos de curriculum 502) | sin cambio | doc 02 §3 |
| FROZEN 8/8 | íntegro | **íntegro (8/8 `git hash-object`)** | sin cambio | doc 01 §4 |
| `free-only-approval.json` / `litellm-config.yaml` | `f85b3d03…` / `bdaa6158…` | idénticos | sin cambio | sha256sum |

**Nota sobre los 28 fallos:** idénticos en cantidad y —según la verificación declarada del REPAIR, con corroboración estática parcial de esta auditoría (pines `0d747f9a` de D1-Grounding/I1-Completeness sobre delivery/route.ts)— en identidad. La lista nominal completa sigue pendiente (doc 08 §4.3-5).

---

## 3. Matriz de capacidades (formato exigido por el mandato)

| Capacidad | Antes (baseline e2f7643) | Ahora | Cambio | Evidencia | Riesgo | Trabajo pendiente |
|---|---|---|---|---|---|---|
| Pipeline spec-first end-to-end | Implementado (cableado) | Implementado + entrega delivery/viewer | Mejora | doc 03 | Nunca ejecutado E2E con proveedor real | Canary con autorización expresa |
| **DeepSeek explícito en lecciones** | **Vigente en código** (F4.6.3: CGS:903 `deepseek/deepseek-v4-flash`) | **Sustituido por política WP4** (PRIMARY_PAID_PAUSED → `aicf-default`) | Modificación deliberada (Opción C / ef8b447) | doc 02 | Grupo dedicado huérfano; P8 failover | Crear `spend-authorization.json` (sin código) cuando el operador autorice |
| Separación lecciones(paid)/resto(free) | Sí (modelo explícito lecciones) | Sí como política, pausada | Degradación temporal documentada | `PrimaryModelPolicy.ts` | Confusión alias-vs-principal | Reactivación + decisión D1/P8 |
| Pool YAML | 4 deployments + dedicado (5 activos) | Ídem (intacto, protegido) | Sin cambio | doc 02 §1.4 | Pins de tests obsoletos (4/V32) → parte de los 28 fallos | FIX-3 del patch propuesto |
| Presupuesto F1 / telemetría F2 | Implementados | Implementados | Sin cambio | docs F1/F2 | — | — |
| Autorización de gasto WP4 | No existía | **NUEVO** (plano separado, fail-closed) | Mejora | doc 08 §1 | — | — |
| Currículum spec-first + gates fail-closed | Implementado | Implementado | Sin cambio | doc 04 | `validate()`/anti-forced-Bloom desconectados | Conectar o eliminar (no FROZEN) |
| MCQ | Implementado | Implementado | Sin cambio | doc 04 §3 | Sin calibración psicométrica | Golden externo |
| SHORT_ANSWER generación | Implementado | Implementado | Sin cambio | doc 04 | — | — |
| SHORT_ANSWER Judge | Implementado (FROZEN 28B) | Implementado PERO NO CONECTADO a runtime del alumno | Sin cambio (huérfano) | doc 04 §4 | Calibración no auditable (golden perdido) | Recuperar experiments/ del operador; ruta runtime |
| PRACTICAL_EXERCISE / PROJECT / DESIGN_REVIEW | Tipo declarativo | Ídem (unsupported honesto) | Sin cambio | doc 04 | Brecha spec↔runtime | Implementación mayor (no en patch) |
| Rúbricas (pedagógica + PremiumRubric16) | Implementadas | Implementadas | Sin cambio | doc 04 | — | — |
| Research con fuentes verificables (WP3) | Boundary + Tavily | + trazabilidad 24/24 | Mejora | doc 08 §1 | Tavily D3/cuenta (externo) | — |
| Imágenes (cadena 4 hops + Kroki + SVG) | Implementado | Implementado | Sin cambio | doc 05 §3 | Doble registro; sin tests | Dedupe + tests |
| HTML autocontenido + quiz + progreso | Implementado (F4B.9) | Implementado | Sin cambio | doc 05 §4 | — | — |
| Short-answer player / interactions | Abstención honesta | Ídem | Sin cambio | doc 05 | — | Player (scope mayor) |
| Viewer + DeliveryPanel | **GET escritor encubierto + sin evidencia UI** (entrega rechazada) | **GET read-only + POST autorizado + viewer probado G1-G6** | **Mejora (corregido)** | doc 08 §4.3 | Etiqueta (9)→(10); imágenes no renderizan en preview por CSP | FIX-2; decisión de producto CSP |
| Releases + allowlist + ZIP desde snapshot | Implementado (F4B.4) | Implementado | Sin cambio | doc 03 §6 | Exports excluidos por diseño | Decisión de producto |
| Exportadores complementarios | 12 formatos | Ídem | Sin cambio | doc 05 §6 | DOCX/PPTX simulados; SCORM colisión; PDF condicionado | Correcciones menores (no FROZEN) |
| Jobs | In-memory WP6-pendiente | **SQLite durable + diario + API con guards** | **Mejora (WP6)** | doc 08 §1 | — | — |
| Resume durable | Pendiente (F2C T3) | **BLOQUEADO por FROZEN #7** (documentado) | Sin avance posible sin excepción | doc 03 §7 | Re-ejecución = coste repetido | Decisión del operador (excepción o re-arquitectura) |
| Sesión/UX operador (WP7) | Login básico | **Login BFF + polling real + estado FREE_ONLY visible + aprobaciones** | **Mejora** | doc 08 §1 | — | — |
| Improve (affectedModules) | Aproximado | Derivado del alignmentReport real | Mejora | doc 08 §1 | — | — |
| Localización es-PE | Implementada | Implementada | Sin cambio | doc 06 | **Moneda/país se pierde en delivery (bug ISO)** | **FIX-1 del patch** |
| Idiomas en/pt/fr/de | Previstos (schema+UI) | Ídem (secciones fijas en español) | Sin cambio | doc 06 | Contrato ≠ capacidad | Scope mayor |
| Países extended (54) | Catálogo + pricing | Ídem | Sin cambio | doc 06 | Selector solo 9 | Exposición UI (propuesta doc 11) |
| Seguridad delivery | GET escritor, Origin débil | **Fail-closed dual (token+Origin), efectos solo en POST autorizado** | **Mejora (corregido)** | doc 08 §4.3 | `/api/providers/routing/apply` sin auth HTTP (preexistente) | Endurecer (propuesta doc 11 §8) |
| Instalador de entregas | apply-changes.sh no transaccional | Transaccional 5 fases + TEST-INSTALLER 39/39 | **Mejora** | doc 08 §4.3-4 | Path traversal + re-hash declarado-no-implementado | **HARD-4 del patch** |
| Evidencia de 28 fallos | Grupos documentados | + metodología y corroboración estática | Mejora parcial | doc 08 §4.3 | Lista nominal ausente | Anexo exigible |
| Huérfanos | ~192+ archivos | Ídem (sin limpieza) | Sin cambio | doc 07 | Carga cognitiva, falsa vitalidad | Plan doc 11 §5 |

---

## 4. Qué funcionalidades ya no pueden demostrarse en este entorno

1. **Calibración FASE 28B** y golden-set SHORT_ANSWER: los datos están en el repo del operador (`experiments/short-answer-calibration/`), no aquí.
2. **Las corridas históricas** (Z.ai sep-24; 21 E2E oct-2026; canaries F4.6.x): sin artefactos físicos (solo manifests índice y comentarios).
3. **Los 40 cursos completos** del operador: solo catálogo.
4. **La suite completa en ejecución**: sin node_modules en el repo (y la auditoría tiene prohibido instalar); las cifras provienen de los TEST-REPORTs y fueron corroboradas estáticamente donde fue posible.

---

## 5. Conclusión cuantitativa

El delta ANTES→AHORA es **quirúrgico y aditivo**: 68 archivos con cambio real de contenido (de los cuales la mitad son backups/registros de la propia reparación), +142 tests en verde, 0 fallos nuevos, FROZEN y protegidos intactos. **El sistema original NO fue reconstruido ni sustituido: fue envuelto** (WP4-WP7, seguridad delivery, viewer). Las capacidades perdidas o degradadas son exactamente dos y ambas documentadas como decisiones: (1) DeepSeek explícito pausado bajo FREE_ONLY (reactivable sin código), y (2) la evidencia física de las corridas/calibraciones históricas (perdida en la migración, no en el código). El resto de "pérdidas" del inventario son huérfanos que YA estaban huérfanos en el baseline.

---

*Continúa en `10_RIESGOS_BLOQUEOS_Y_DEPENDENCIAS.md`.*
