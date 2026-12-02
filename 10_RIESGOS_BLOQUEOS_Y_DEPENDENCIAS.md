# 10 — RIESGOS, BLOQUEOS Y DEPENDENCIAS

**Auditoría forense integral AICF V5.2 — 2026-12-02. Solo lectura.**

---

## 1. Bloqueos formales (requieren decisión/autorización del operador — no del agente)

| ID | Bloqueo | Evidencia | Vía de desbloqueo | Estado |
|---|---|---|---|---|
| **P8** | DeepSeek paid order-2 dentro del pool `aicf-default` (YAML protegido): el router `least-busy` puede seleccionarlo por failover en CUALQUIER llamada al alias, sin autorización de gasto | `NORMATIVA/ENTREGA-30NOV2026.md:149-166`; `FreeOnlyRoutingGuard.ts:66-72`; YAML L2-9 | D1: retirar DeepSeek del grupo (requiere tocar `litellm-config.yaml`, archivo protegido → autorización expresa). Alternativa documentada: aceptar el riesgo por escrito | ABIERTO |
| **P2** | Tarifas oficiales sin evidencia: `tarifas.yaml` no existe (0 referencias) — bloqueante de gobernanza para reactivar el gasto | `NORMATIVA/ENTREGA-30NOV2026.md:143-147` | Aportar tarifas verificadas con URL oficial al crear `spend-authorization.json` | ABIERTO |
| **Resume durable** | CourseWorker.ts FROZEN #7: pipeline lineal, 0 checkpoints, `failed→running` prohibido, ArtifactRegistry sin dedupe | `R5-WP6-RESUME-CHECKPOINT-BLOCKER.md`; doc 03 §7 | Excepción FROZEN autorizada (precedente WP2.2 aditiva) o re-arquitectura fuera del worker (~10 fronteras) | BLOQUEADO |
| **R4 (WP2.2)** | Script del operador fuera del repo | `R4-WP22-FIX-PROPUESTA.md` | El operador aplica su script | PENDIENTE (externo) |
| **Tavily D3 + cuenta** | Etapa 3 y estado de cuenta del proveedor | `docs/TAVILY-GOVERNANCE.md:52-56` | El operador verifica cuenta/cuota | PENDIENTE (externo) |
| **Publicación HTTP** | Cerrada por decisión de producto (publicación manual) | `AGENTS.md:26`; decisión 8 | Ninguna (es diseño) | POR DISEÑO |
| **Canary E2E** | Requiere autorización de gasto vigente (US$0 activo) | `NORMATIVA/ENTREGA-30NOV2026.md:29-31` | Nueva autorización expresa del operador | BLOQUEADO (política) |

---

## 2. Riesgos técnicos encontrados por esta auditoría (ordenados por severidad)

| # | Riesgo | Severidad | Evidencia | Mitigación propuesta |
|---|---|---|---|---|
| 1 | **Path traversal en `apply-changes.sh` del REPAIR** (un CHANGESET manipulado escribe fuera de la raíz con exit 0; PoC reproducido en staging) | Medio | doc 08 §4.4; PoC en `/home/z/audit-staging/sandbox-traversal/` | HARD-4a del `UNIFIED-INTEGRATION.patch` |
| 2 | **Moneda/país perdidos en el paquete delivery** (resolveCountryCode espera nombres, el pipeline escribe ISO-2) — afecta a TODOS los cursos vivos | Medio | doc 06 §2 | FIX-1 del patch |
| 3 | **Pins de pool obsoletos** (4 deployments/'V32' vs YAML real de 5) — 3+ de los 28 fallos; deriva no detectada por el repo | Bajo-Medio | doc 02 §1.4 | FIX-3 del patch |
| 4 | **Backup re-hash declarado-no-implementado** en el instalador (declaración vs código) | Bajo | doc 08 §4.4 | HARD-4b del patch |
| 5 | **`/api/providers/routing/apply` sin autenticación HTTP** (preexistente; PoolMutationGuard protege el YAML pero la ruta es mutable sin login) | Medio | `releases/route.ts:51-54` (referencia) | Endurecer con GenerationAuthGuard (fuera del patch actual: requiere tocar la ruta — propuesta doc 11 §8) |
| 6 | **Fachadas runtime ausentes** (UNPLANNED DEPENDENCY — doc 07 §1): 30% del LOC "vivo" duerme; confusión arquitectónica | Bajo (funcional) / Medio (cognitivo) | `runtime-singleton.ts:63-65` | Decisión A/B/C del doc 07 |
| 7 | **Doble registro de imágenes** (bytes duplicados en disco por curso) | Bajo | doc 05 §3 | Dedupe en CourseWorker… FROZEN → posponer a post-worker o excepción |
| 8 | **Colisión scorm12/scorm2004** → el segundo sobrescribe `course.xml` | Bajo | doc 05 §6 | Mapear a extensiones distintas (CourseWorker FROZEN → en ExportEngine si es posible, o excepción) |
| 9 | **DOCX/PPTX "simulados"** (HTML/JSON con etiqueta de Office) — riesgo de expectativa del cliente final | Bajo-Medio (reputacional) | doc 05 §6 | Renombrar honestamente o integrar generadores reales |
| 10 | **Imágenes de lección no renderizan en el preview del dashboard** (CSP `img-src data:`) — el paquete extraído sí funciona | Bajo (UX del operador) | doc 05 §4 | Servir assets por la ruta preview o data-URI en preview |
| 11 | **`POLLINATIONS_TOKEN` huérfana** | Informativo | doc 05 §2 | Eliminar o consumir |
| 12 | **Cero tests de ImageGenerator/injectImageRefs** | Medio (cobertura) | doc 05 §3 | Añadir suite determinista (proposal doc 12) |
| 13 | **Calibración SA no auditable** (golden-set perdido) | Medio (pedagógico) | doc 04 §4 | Recuperar `experiments/` del operador o re-calibrar |
| 14 | **Contradicción de prompts** (regla "no menciones países" vs bloque MANDATORY de localización) | Bajo | doc 06 §2 | Ajuste de prompt (PromptOrchestrator NO es FROZEN) |
| 15 | **Lista nominal de los 28 fallos ausente** (afirmación sobre verificación) | Bajo (trazabilidad) | doc 08 §4.3 | Exigir anexo en la próxima entrega |
| 16 | **Sesiones BFF en memoria** (reinicie pierde sesiones) | Bajo | `PRUEBAS_Y_LIMITACIONES.md:83-85` | Aceptado por ahora |
| 17 | **Suite no hermética en filesystem** (tests dejan cursos en experiments/) | Bajo | `AGENTS.md:64-68` | Fix defensivo D-08 vigente; limpieza mayor opcional |

---

## 3. Contradicciones documentales detectadas (transparencia de la evidencia)

1. **Numeración FROZEN de CourseWorker:** "FROZEN #6" en `docs/F4.6-GATE-C.md:5` vs "#7" en `WP3-CIERRE-FORMAL.md:102`/`AGENTS.md`/frozen-hashes.txt (orden derivado de la lista; el #7 es el vigente).
2. **Gemini 3.6 vs 3.8:** `WP1-P0-SAFETY.md:112` instruye attestar `gemini-3.8-flash`; el YAML vigente y toda la documentación P7-B/P8 usan `gemini-3.6-flash`. Renombrado de modelo o error de época sin errata.
3. **"Curso completo" por era:** la corrida Z.ai sep-24 (55 artefactos, REJECTED) convive con "AICF no ha generado un curso completo end-to-end" (v5.2). Ambas ciertas en su ámbito; ningún doc las reconcilia explícitamente.
4. **Documentos de continuidad ausentes:** `AGENTS.md:8-15` manda leer 4 documentos en `upload/` que no existen (los insumos se procesaron y no se conservaron — `upload/README.md`).
5. **Los 28 fallos no cierran aritméticamente** en la documentación (grupos (a)-(f)=24; (g)-(h) completan sin nombres).
6. **Baselines de fallos entre eras:** v3 oct-2026 "22 fail/2 errors" vs v5.2 "28 fail/1 error" — misma palabra "preexistentes", poblaciones distintas.
7. **Hashes de CourseWorker/ContentGenerator en docs antiguos** (ARCH-DOC:21 documenta `bd487437…` de la era FASE 48) no actualizados tras excepciones — el ARCH-DOC quedó congelado en su fecha.
8. **Conteos de migración:** export 26-nov "1.926" vs migración 29-nov "1.944" vs SHA256SUMS "1.943" — instantáneas distintas sin errata que las vincule.
9. **Redundancia NORMATIVA/ ↔ docs/** (3 duplicados idénticos verificados + addendum en raíz y NORMATIVA/) sin documento maestro que declare cuál rige.
10. **FILE-MANIFEST del REPAIR auto-inconsistente** (self-size y TOTAL — cosmético, doc 08 §4.2).

---

## 4. Riesgos de proceso (para la intervención propuesta)

- **Riesgo de línea de base:** el patch propuesto se generó contra el estado ACTUAL verificado (8 archivos objetivo con hashes conocidos); si el operador tiene cambios locales divergentes, el instalador transaccional los detectará (no-overwrite).
- **Riesgo de CRLF:** los archivos del repo mezclan CRLF/LF; el `UNIFIED-INTEGRATION.patch` preserva el EOL de cada archivo (generado y verificado byte a byte). Aplicarlo con `git apply` respeta los contextos.
- **Riesgo de scope:** el patch es deliberadamente mínimo (7 archivos); todo lo demás quedó fuera con justificación (doc 11 §6).
- **Riesgo de pruebas:** el patch no puede ejecutarse aquí (sin node_modules); su gate de aceptación es ejecutar la suite ANTES/DESPUÉS en el entorno del operador (doc 12).

---

*Continúa en `11_PLAN_INTEGRACION_UNIFICADA.md`.*
