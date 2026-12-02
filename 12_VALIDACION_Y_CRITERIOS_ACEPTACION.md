# 12 — VALIDACIÓN Y CRITERIOS DE ACEPTACIÓN

**Auditoría forense integral AICF V5.2 — 2026-12-02.**
**Gates aplicables a: (A) la propuesta de integración unificada (UNIFIED-INTEGRATION.patch, NO aplicado) y (B) la futura reactivación de DeepSeek (Plano B).**

---

## 1. Gates de aceptación del UNIFIED-INTEGRATION.patch

### G1 — Integridad de aplicación
- [ ] Los 7 archivos del patch quedan con los hashes SHA-256 FINALES registrados en `MANIFEST_SHA256.txt` de este ZIP (sección PATCH-BASE/PATCH-FINAL).
- [ ] `git apply --check` (o instalador transaccional) pasa SIN conflictos sobre el estado actual.
- [ ] Si existe divergencia local en algún archivo objetivo → el instalador se detiene con exit 1 y CERO modificaciones (no-overwrite).

### G2 — Sin daños colaterales (protecciones)
- [ ] FROZEN 8/8: `git hash-object` de los 8 archivos == `MIGRATION-METADATA/frozen-hashes.txt`.
- [ ] `free-only-approval.json` SHA-256 == `f85b3d03c2f005f07efc2e250ee5fde25fbdc2c7289d75cec31eb8ccfe1cc067`.
- [ ] `litellm-config.yaml` SHA-256 == `bdaa6158cd4b68f5095495e9dd7bb2fa61e5b1119bda01f7a93960e2dde9cc52`.
- [ ] `.env`, secretos, historial Git, backups preexistentes: intactos (diff de árbol limitado a los 6+1 archivos del patch).

### G3 — Suite de pruebas (antes/después, MISMA máquina)
- [ ] **ANTES:** registrar pass/fail completos con lista nominal (`bun test 2>&1 | tee before.txt`).
- [ ] **DESPUÉS:** pass ≥ 2445; fallos == 28 − 3 (grupo (e) del pool: `WP1-FreeOnlyRoutingGuard` F9, `F4-FreeOnlyApproval` T7, `F41-GroqIntegration` Test 2 pasan a verde; si `5ER4` P4A/F4-3 estaba entre los 28, también pasa a verde → fallos 28−3 o 28−4, según la población real).
- [ ] La DIFERENCIA de fallos antes/después es EXACTAMENTE el subconjunto esperado (lista nominal obligatoria — cierra el asunto 5 de la entrega anterior).
- [ ] `bun test src/app/api/course/[id]/delivery` → 28/28 sin cambios.
- [ ] LM-1/LM-2 (`F46.3-LessonModel`) SIGUEN falliendo por diseño (esperan DeepSeek explícito; se corrigen solos al reactivar PRIMARY) — no se marcan como regresión.

### G4 — FIX-1 (país/moneda en delivery)
- [ ] Nuevo test (a añadir en la misma sesión, no incluido en el patch para mantenerlo mínimo): construir paquete fixture con `metadata.country = 'pe'` → `localization/locale.json` con `countryCode === 'pe'` y moneda PEN.
- [ ] Tests existentes de `HTML5LearnerPackageBuilder` (usan 'Peru'/'United States') siguen en verde.
- [ ] `scripts/verify-pipeline.ts` con `fixtures/pipeline/` sin regresiones.

### G5 — FIX-3 (pins de pool)
- [ ] Los 4 tests modificados afirman: 5 deployments activos; 4 en grupo `aicf-default` con orders {deepseek:2, gemini:1 w0.5, groq:3, mistral:4}; 1 dedicado `deepseek/deepseek-v4-flash` order 1.
- [ ] `F4-FreeOnlyApproval` T7 contiene 'F4.6.3.1' (marcador vigente del YAML).

### G6 — HARD-4 (instalador de futuras entregas)
- [ ] PoC de path traversal: CHANGESET con `../escape.txt` → CONFLICTO, exit 1, CERO escrituras.
- [ ] Backup con re-hash: al fallar el hash BASE del backup → FALLO, nada se modifica; en éxito, log "hash BASE verificado".
- [ ] Re-ejecución de `TEST-INSTALLER.sh` (39/39) + 2 escenarios nuevos (traversal + backup corrupto).

---

## 2. Gates de aceptación del Plano B (reactivación DeepSeek) — SOLO con autorización expresa

### B-G0 — Autorización
- [ ] Autorización de gasto VIGENTE y por escrito del operador (la F4.5 de nov-2026 NO es vigente).
- [ ] Decisión D1/P8 tomada (retirar DeepSeek del grupo `aicf-default` del YAML protegido — con autorización para editar el archivo protegido — o aceptación del riesgo de failover por escrito).

### B-G1 — Documento de gasto
- [ ] `src/lib/ai/spend-authorization.json` creado con: provider `deepseek`, model EXACTO `deepseek/deepseek-v4-flash`, stage `lessons`, presupuesto, **tarifas con URL oficial** (P2: `tarifas.yaml` o equivalente verificable).
- [ ] `GET /api/bff/session` muestra `route: 'PRIMARY'`, `paused: false`, `effectiveModel: 'deepseek/deepseek-v4-flash'` (mecanismo WP4 ya testeado — `WP4-SpendAuthorizationAndLedger.test.ts`).

### B-G2 — Canary (E2E real, presupuestado)
- [ ] 1 curso canary con proveedor real; medición de tokens y coste REAL en `llm-budget.db`/ledger.
- [ ] Gates de calidad del canary: `courseQualityStatus` ≠ REJECT; premium score ≥ 90; fallbackPct = 0; cobertura assessment ≥ 50% (gate) y objetivo ≥ 80% (D1).
- [ ] Paquete delivery validado (10 checks PASS) y verificable en el Viewer.
- [ ] SOLO entonces podrá afirmarse "AICF generó un curso completo end-to-end".

### B-G3 — Post-canary pedagógico (opcional, recomendado)
- [ ] Recuperar `experiments/short-answer-calibration/` del repo del operador; re-auditar Judge contra golden-set (±0.20 / subcalificación GOOD) ANTES de cualquier cambio del Judge.

---

## 3. Plan de pruebas completo de la propuesta (matriz)

| Nivel | Prueba | Objetivo | Resultado esperado |
|---|---|---|---|
| Unitaria | `WP1-FreeOnlyRoutingGuard` F9 | Pin de pool 5/4+dedicado | PASS |
| Unitaria | `F4-FreeOnlyApproval` T7/T8 | Marcador F4.6.3.1 + elegibilidad | PASS |
| Unitaria | `F41-GroqIntegration` Test 2/3 | Pool + sin fallbacks | PASS |
| Unitaria | `5ER4-TransportQuotas` T14/P4A-F4-3 | 5 activos dentro del pool aprobado | PASS |
| Unitaria (nueva) | ISO-2 country → delivery | FIX-1 | PASS (locale.json pe/PEN) |
| Unitaria | `HTML5LearnerPackageBuilder` suite existente | Sin regresión nombres completos | 41+ PASS |
| Integración | suite delivery (A-H, G1-G6) | Sin regresión | 28/28 |
| Integración | suite AI completa (`src/lib/ai`) | Sin regresión | PASS |
| Integración | `verify-pipeline.ts` + fixtures (5 casos) | Regresión de gates | PASS |
| E2E offline | `WP7-E2E.child`, `F2C-*`, `DeliveryOriginAndChain` | Sin regresión | PASS |
| E2E offline | `WP22-FrozenProtection` (pin CourseWorker 37f6878c) | FROZEN intacto | PASS |
| Instalador | TEST-INSTALLER 39/39 + traversal + backup-corrupto | HARD-4 | 41/41 |
| E2E real (B2) | canary autorizado | Generación completa con DeepSeek | ver §2 B-G2 |

**Restricción vigente:** todas las pruebas de proveedor con MOCKS bajo US$0/FREE_ONLY. Ninguna llamada real sin autorización (respetado durante toda esta auditoría).

---

## 4. Evidencia de esta auditoría como línea base de aceptación

Los siguientes valores, verificados hoy, sirven de comparación post-aplicación:

- FROZEN 8/8 (doc 01 §4) — hashes blob listados.
- Protegidos: `f85b3d03…` (approval) / `bdaa6158…` (YAML).
- Árbod de trabajo = estado FINAL del REPAIR 20261202 (8/8 hashes del changeset).
- Suite declarada: 2445 pass / 28 fail (TEST-REPORT REPAIR §4, con flakiness de una invocación documentado).
- `UNIFIED-INTEGRATION.patch`: 190 líneas / 7 archivos / `git apply --check` OK / fidelidad byte a byte verificada / sintaxis bash+TS OK.

---

## 5. Criterio de éxito final de la auditoría (respuestas sin ambigüedad — mandato §16)

1. **¿Cómo generaba AICF un curso antes?** Pipeline spec-first idéntico al actual (doc 03); lo que cambió fue el MODELO de lecciones (DeepSeek explícito F4.6.3 → alias ef8b447).
2. **¿Papel real de DeepSeek?** Proveedor pagado designado para la generación principal (lecciones), pausado bajo FREE_ONLY mediante política WP4 auditable; técnicamente alcanzable hoy solo por failover P8 (no autorizado) (doc 02).
3. **¿Hasta dónde llegaron las pruebas reales?** En v5.2: 4 fallos 502 en la primera etapa (25-nov); canaries parciales documentados en comentarios (lecciones completas una vez, assessments muertos otra); NUNCA un curso completo (declarado oficialmente) (doc 02 §3).
4. **¿Qué partes generaba cada proveedor?** Histórico F4.6.3: DeepSeek=lecciones, Gemini=evaluaciones/vía alias el resto; hoy: todo por alias (Gemini primario); imágenes: gratuitos dedicados (doc 02 §1.2, doc 05).
5. **¿Currículum/rúbricas/evaluaciones?** Doc 04: spec-first con trazabilidad objectiveId; MCQ+SA implementados; 5 modalidades declarativas PENDIENTES; Judge SA desconectado; calibración no auditable.
6. **¿Imágenes?** Cadena real de 4 proveedores gratuitos + Kroki + fallback SVG determinista, integradas al HTML (doc 05 §3).
7. **¿HTML interactivo?** SPA autocontenida real (quiz MCQ funcional, progreso, WCAG AA, file://-safe); SA sin player; preview del dashboard no renderiza imágenes de lección por CSP (doc 05 §4).
8. **¿Idiomas/países?** Demostrado SOLO es-PE (20 cursos históricos, todos REJECT de época); mecanismo de localización real para 5 países; 54 en catálogo; bug de moneda en delivery (doc 06).
9. **¿Huérfanos?** 192 archivos (45,6% del runtime) + capa platform dormida por fachadas ausentes (doc 07).
10. **¿Qué se logró con WP3-WP7/F2C?** Integraciones efectivas con suites (24/24, 26, 13, 16, 22, M1-M7); resume BLOQUEADO por FROZEN (doc 08).
11. **¿Qué sigue huérfano?** Doc 07 §5 (A-I).
12. **¿Cuánto cambió?** Quirúrgico: 68 archivos con contenido real desde el import; +142 tests en verde; 0 fallos nuevos (doc 09).
13. **¿Capacidades perdidas/degradadas/mejoradas?** Perdidas: evidencia física de calibraciones/corridas (migración). Degradadas (deliberadas): DeepSeek explícito (pausa auditable). Mejoradas: seguridad delivery, viewer, jobs durables, sesión, política de gasto (doc 09 §3).
14. **¿Se puede recuperar e integrar?** SÍ, sin reconstruir: plano A (patch quirúrgico propuesto) + plano B (palancas sin código) (doc 11).
15. **¿La intervención más segura?** La secuencia única FASE 0-5 + decisiones B1/B2 (doc 11 §15), con gates de este documento.

---

*Fin de la serie documental. Ver `MANIFEST_SHA256.txt` para hashes de todos los documentos y del patch.*
