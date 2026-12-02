# 11 — PLAN DE INTEGRACIÓN UNIFICADA (propuesta para revisión — NO aplicada)

**Auditoría forense integral AICF V5.2 — 2026-12-02.**
**Esta sección es una PROPUESTA. No se modificó ningún archivo del repositorio. El `UNIFIED-INTEGRATION.patch` adjunto al ZIP es revisable y NO está aplicado.**

---

## 0. Tesis de la propuesta

**SÍ es posible recuperar las capacidades originales y conectarlas con las mejoras posteriores sin reconstruir el proyecto**, mediante una única intervención coordinada de dos planos:

- **Plano A — Cambios de código mínimos y quirúrgicos** (7 archivos, ninguno FROZEN ni protegido): corrigen los defectos objetivos encontrados y alinean los tests con la realidad entregada. Es el `UNIFIED-INTEGRATION.patch` adjunto.
- **Plano B — Decisiones y artefactos del operador (sin código o con archivos NUEVOS):** reactivación de DeepSeek mediante `spend-authorization.json` (mecanismo YA implementado por WP4), decisión D1/P8 sobre el pool, y anexos de evidencia (lista nominal de 28 fallos).

Todo lo demás (resume durable, modalidades pedagógicas faltantes, player de short-answer, wiring de huérfanos) queda **explícitamente fuera** de esta intervención, con su vía propia documentada (§8), para no ampliar el alcance ni tocar FROZEN.

---

## 1. Arquitectura objetivo

La arquitectura objetivo **es la actual**, con cuatro correcciones y una palanca de reactivación:

```
[Dashboard operador] → BFF (sesión WP7) → /api/generate-course (guards WP1)
  → CourseWorker (FROZEN, spec-first)
      research (Tavily) → curriculum (Planner) → learning-design (WP2.2)
      → lessons (PrimaryModelPolicy: PRIMARY→DeepSeek explícito | PAUSED→aicf-default)
      → activities → assessment (MCQ+SA) → quality gates → documents
      → storyboard → images (4 hops+Kroki) → interactive-presentation
      → export → finish (REJECT⇒failed)
  → post-hoc route (persistencia, alignment, fix quiz, re-evaluación)
  → Release B1-B12 (delivery/ + snapshot + ZIP allowlist)
  → Viewer (iframe sandbox) / revisión del operador / publicación MANUAL

Cambios objetivo del plano A:
  1. delivery/ conserva país+moneda reales (FIX-1)
  2. UI honesta con los 10 checks del validador (FIX-2)
  3. tests de pool alineados con el YAML entregado de 5 deployments (FIX-3, 4 suites)
  4. instalador de futuras entregas con contención de rutas + re-hash de backups (HARD-4)

Palanca del plano B (sin código):
  spend-authorization.json vigente ⇒ PRIMARY ⇒ lecciones vuelven a DeepSeek
  explícito CON reserva monetaria fail-closed (mecanismo WP4 ya en producción).
```

**Separaciones preservadas (exigencia del mandato):** generación principal (DeepSeek/alias por política) ∥ tareas complementarias con gratuitos (imágenes: Cloudflare/HF/Horde/Pollinations/Kroki; research: Tavily) ∥ evaluación y validación (gates deterministas + Judge por alias) ∥ composición HTML (determinista) ∥ empaquetado y entrega (release/allowlist).

## 2. Diagrama del pipeline completo (objetivo = actual + FIX-1 en delivery)

Ver diagrama Mermaid en `03_PIPELINE_GENERACION_COMPLETO.md` §4. El único nodo que cambia es `HTML5LearnerPackageBuilder.resolveCountryCode` (acepta ISO-2) → `localization/locale.json` con país/moneda reales.

## 3. Inventario exacto: conservar / recuperar / conectar / corregir

| Categoría | Elementos |
|---|---|
| **CONSERVAR (intactos, verificados)** | FROZEN 8/8; `free-only-approval.json`; `litellm-config.yaml`; `.env`/secretos; Git histórico; guards WP1/GenerationAuthGuard/PoolMutationGuard/R-28; pipeline course/ core; releases; PremiumRubric16+CommercialReadiness; WP3-WP7; seguridad delivery 2026-12-02; viewer G1-G6; snapshots/backups |
| **RECUPERAR (del operador, sin tocar código)** | (a) DeepSeek explícito: crear `src/lib/ai/spend-authorization.json` vigente (§7.2); (b) evidencia FASE 28B/golden-set SA de `experiments/`; (c) lista nominal de los 28 fallos como anexo |
| **CONECTAR (fuera de esta intervención, vía documentada)** | BusinessModules Stage 10 (decisión), events/ (progreso vivo), CertificateEngine+TeacherPack (allowlist), CountryCatalogExtended (selector UI), AutoGapCloser (patrón QuizObjectiveIdFixer), ShortAnswerJudge (runtime del alumno — requiere player) |
| **CORREGIR (Plano A — el patch)** | FIX-1 país/moneda delivery; FIX-2 etiqueta 10 checks; FIX-3 pins de pool (4 suites); HARD-4 instalador (2 defectos) |

## 4. Archivos que se modificarían (Plano A — exactamente 6 del repo + 1 instalador)

| Archivo | Cambio | Líneas aprox. |
|---|---|---|
| `src/lib/runtime/course/delivery/HTML5LearnerPackageBuilder.ts` | FIX-1: `resolveCountryCode` acepta ISO-2 minúscula (`/^[a-z]{2}$/`) antes del fallback global; nombres completos siguen por el mapa | +10 |
| `src/components/course-studio/master-productization.tsx` | FIX-2: "Validation Checks (9)" → "(10)" | 1 |
| `src/lib/ai/__tests__/WP1-FreeOnlyRoutingGuard.test.ts` | FIX-3a: F9 pasa a 5 deployments (4 grupo + 1 dedicado), aserciones de order desde el subconjunto del grupo | +12/−2 |
| `src/lib/ai/__tests__/F4-FreeOnlyApproval.test.ts` | FIX-3b: T7 'V32'→'F4.6.3.1' (marcador vigente del YAML) + 5/group-filter | +8/−3 |
| `src/lib/ai/__tests__/F41-GroqIntegration.test.ts` | FIX-3c: Test 2 a 5/group-filter | +7/−1 |
| `src/lib/runtime/course/__tests__/5ER4-TransportQuotas.test.ts` | FIX-3d: dos pins 4→5 con comentarios | +6/−2 |
| `apply-changes.sh` (instalador de FUTURAS entregas — el del REPAIR como base) | HARD-4a: rechazo de rutas absolutas/`..` en CHANGESET.tsv; HARD-4b: TODO_BASES + re-hash del backup contra BASE | +30 |

## 5. Archivos que se crearían

| Archivo | Cuándo | Contenido |
|---|---|---|
| `src/lib/ai/spend-authorization.json` | SOLO cuando el operador autorice el gasto (Plano B) | Documento WP4: provider deepseek, model exacto, stage lessons, presupuesto, tarifas con URL oficial (P2). Su AUSENCIA es el estado NORMAL US$0 |
| Backups `.pre-unified-*` de los 6 archivos | Al aplicar el patch (instalador) | Copia previa verificada por hash |
| Anexo `28-FAILURES-NOMINAL.md` | Próxima entrega | Lista nominal baseline↔candidate (cierra el asunto 5) |

## 6. Archivos que deben permanecer intactos (verificación incluida en el gate)

FROZEN 8/8 (doc 01 §4), `free-only-approval.json` (`f85b3d03…`), `litellm-config.yaml` (`bdaa6158…`), `.env`, secretos, historial Git, `MIGRATION-METADATA/`, `courses/` (evidencia de fallos), todos los backups `.bak-*`/`.pre-repair`, y TODO archivo fuera de la lista del §4. El instalador transaccional (con HARD-4) rechaza tocarlos.

## 7. Dependencias y orden de aplicación

### 7.1 Orden del Plano A (una sola secuencia)

```
PASO 0  Verificación previa: sha256 de los 6 archivos objetivo == estado esperado
        (hashes BASE registrados en el CHANGESET del instalador transaccional).
PASO 1  Backup de los 6 archivos (.pre-unified-<ts>) + re-hash contra BASE (HARD-4b).
PASO 2  Aplicar UNIFIED-INTEGRATION.patch (git apply / instalador).
PASO 3  Verificación de hashes FINALES (los del propio patch, verificados byte a byte
        por esta auditoría: 190 líneas, 7 archivos, aplicable limpio).
PASO 4  bun install (si hace falta) → bun test ANTES/DESPUÉS (gate §11).
PASO 5  Documentar diff de fallos (debe ser: 28 → ~25, solo los 3 del grupo (e);
        LM-1/LM-2 siguen fallando POR DISEÑO hasta reactivar DeepSeek).
```

### 7.2 Orden del Plano B (independiente, sin código)

```
B1. El operador decide D1/P8 (retirar DeepSeek del grupo aicf-default — requiere
    autorización para editar el YAML protegido — o aceptar el riesgo por escrito).
B2. El operador aporta tarifas oficiales (P2) y crea spend-authorization.json
    → WP4 pasa a PRIMARY → lecciones DeepSeek explícito con reserva fail-closed.
B3. (Opcional, pedagógico) recuperar experiments/short-answer-calibration/ del
    repo original y re-auditar el Judge.
```

### 7.3 Dependencias

- FIX-3 no depende de nada (tests contra YAML entregado vigente).
- FIX-1 no depende de nada (helper puro + tests existentes usan nombres completos, siguen pasando).
- HARD-4 aplica al instalador de la PRÓXIMA entrega (no retroactivamente al REPAIR ya auditado).
- B2 depende de B1 (decisión de riesgo) y de P2 (tarifas).

## 8. Migraciones de datos

**NINGUNA.** El patch no cambia schemas, stores ni formatos. `spend-authorization.json` es un archivo nuevo opcional. No hay migración de SQLite (el patch no toca stores).

## 9. Pruebas (resumen — detalle en doc 12)

- **Unitarias:** los 4 tests de pool modificados pasan contra el YAML real (FIX-3); `HTML5LearnerPackageBuilder.test.ts` existente sigue pasendo (nombres completos) — AÑADIR caso ISO-2 (gate).
- **Integración:** suite delivery (28 tests) sin regresión; suite AI completa.
- **E2E (offline, mocks):** `WP7-E2E.child`, `F2C-*`, `DeliveryOriginAndChain` — sin cambios esperados.
- **E2E (real):** SOLO tras B2 y con autorización expresa del operador (canary). Bajo US$0: prohibido.

## 10. Golden sets y validaciones pedagógicas

- Golden-set SHORT_ANSWER: **perdido en la migración** — recuperación del operador (B3) ANTES de cualquier cambio en el Judge (que es FROZEN-de-calibración por acuerdo FASE 28B).
- Fixtures de pipeline existentes (`fixtures/pipeline/`, 5 casos): sin cambios; sirven de regresión para FIX-1 vía `verify-pipeline.ts`.
- Calibración psicométrica MCQ: fuera de alcance (scope mayor, documentado).

## 11. Criterios de aceptación (resumen — detalle en doc 12)

1. Patch aplicado con hashes FINALES verificados (7/7).
2. Suite: pass ≥ 2445; fallos ≤ 25 y la diferencia exacta = {WP1-F9, F4-T7, F41-Test2} (grupo (e)) pasando a verde; LM-1/LM-2 y el resto de los 28 sin cambios.
3. `bun test src/lib/runtime/course/delivery` 28/28.
4. FROZEN 8/8 + protegidos intactos (re-hash).
5. Nuevo test ISO-2 en verde; un paquete fixture con country 'pe' produce `locale.json` con `countryCode:'pe'` y moneda PEN.
6. Instalador endurecido: PoC de traversal rechazado (exit 1, cero escrituras) y backup con hash BASE verificado.

## 12. Plan de backup y rollback

- Backups `.pre-unified-*` de los 6 archivos con re-hash (HARD-4b).
- Rollback: restaurar los 6 desde backups (el instalador ya lo hace ante cualquier fallo de Fase E); los tests modificados no tienen estado.
- El patch es reversible con `git apply -R` (contextos únicos verificados).
- Punto de restauración Git: el árbol actual ya está committeado en el repo del operador (baseline e2f7643+REPAIR); se recomienda tag ANTES de aplicar (operador).

## 13. Riesgos (del plan)

| Riesgo | Prob. | Mitigación |
|---|---|---|
| Divergencia local del operador en los 6 archivos | Baja | Prevalidación por hash (BASE) — no-overwrite |
| EOL mixto CRLF/LF | ya mitigado | Patch generado preservando EOL por archivo; verificado byte a byte |
| Efecto secundario de FIX-1 (ISO-2 falso positivo, p.ej. 'xx') | Muy baja | Regex estricto 2 letras; catálogo base son ISO-2 reales; 'global' no colisiona; test nuevo lo pinya |
| FIX-3 enmascare un problema del YAML | Baja | El 5º deployment es el grupo dedicado F4.6.3.1 documentado; el test ahora lo AFIRMA explícitamente (dedicated.length===1, order 1) |
| Expectativa de que el patch reactiva DeepSeek | — | Comunicación: NO lo hace (es Plano B, sin código) |

## 14. Estimación de alcance

- Plano A: **7 archivos, ~74 líneas netas, 1 sesión de aplicación + 1 de verificación de suite** (horas, no días). Riesgo bajo.
- Plano B: decisiones del operador (horas de decisión) + creación de 1 archivo JSON con tarifas verificadas.
- Fuera de alcance (documentado, NO incluido): resume durable (excepción FROZEN + re-arquitectura), modalidades pedagógicas faltantes (semanas), player SA (días), wiring de huérfanos (ítem por ítem), endurecimiento de `/api/providers/routing/apply` (recomendado como siguiente paso de seguridad, 1 archivo, con la misma disciplina).

## 15. La única secuencia de integración coordinada

```
FASE 0 (verificación)  →  FASE 1 (backup+prevalidación)  →  FASE 2 (aplicar patch)
→ FASE 3 (hashes finales)  →  FASE 4 (suite antes/después + gates §11)
→ FASE 5 (informe de aplicación + lista nominal 28 fallos como anexo)
→ [PUNTO DE DECISIÓN DEL OPERADOR: B1 (P8/D1) y B2 (spend-authorization.json)]
→ [SOLO TRAS B2: canary autorizado]
```

Una sola intervención de código (FASES 0-5). Las decisiones B1/B2 son palancas sin código y pueden ejecutarse cuando el operador lo decida, sin reabrir el código.

---

## 16. Contenido verificado del UNIFIED-INTEGRATION.patch (adjunto, NO aplicado)

- **190 líneas, 7 archivos**, diffs unificados con rutas relativas a la raíz de AICF-V5 (`a/src/... b/src/...` + `a/apply-changes.sh`).
- Generado preservando el EOL original de cada archivo (CRLF/LF).
- **Verificado por esta auditoría:** `git apply --check` OK sobre el estado actual; aplicado en staging reproduce el estado propuesto **byte a byte**; sintaxis bash OK (`bash -n`); sintaxis TS OK (transpiler Bun, 6/6 archivos).
- Los hashes BASE y FINAL de cada archivo están en el MANIFEST de este ZIP para prevalidación del instalador.

## 17. Qué NO está en el patch y por qué (transparencia total)

| Exclusión | Motivo |
|---|---|
| Reactivar DeepSeek cambiando código | NO HACE FALTA código: PrimaryModelPolicy ya implementa PRIMARY con DeepSeek explícito. Cambiar el código contradiría la decisión Opción C y el mandato ("no sustituyas… sin demostrar el efecto y obtener autorización") |
| Retirar DeepSeek del pool (D1/P8) | `litellm-config.yaml` es PROTEGIDO — requiere autorización expresa del operador |
| Resume durable | CourseWorker.ts FROZEN #7 — requiere excepción autorizada |
| Modalidades pedagógicas faltantes / player SA / wiring de huérfanos | Scope mayor; el mandato pide no ampliar el alcance; vías documentadas en §3 |
| Endurecer `/api/providers/routing/apply` | Válido y recomendado, pero es un 8º archivo de cambio de SEGURIDAD que merece su propio changeset auditado (se documenta como siguiente paso) |
| Colisión scorm / dedupe imágenes | Residen en CourseWorker (FROZEN) o requieren diseño; documentados en doc 10 |

---

*Continúa en `12_VALIDACION_Y_CRITERIOS_ACEPTACION.md`.*
