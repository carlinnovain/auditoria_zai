# 05 — ADN DEL PRODUCTO, HTML, IMÁGENES Y VIEWER

**Auditoría forense integral AICF V5.2 — 2026-12-02. Solo lectura.**

---

## 1. ADN del producto (reconstruido de documentos y código — CONFIRMADO)

| Rasgo del ADN | Evidencia documental | Estado |
|---|---|---|
| **Fábrica de cursos Premium vendibles** | "AICF es una fábrica de cursos: dashboard del operador → generación → validación → persistencia → empaquetado → viewer del estudiante (HTML navegable, NUNCA JSON suelto como producto final) → estado visible" (`AGENTS.md:21-23`); "cursos que sean 100% premium (QM) y 100% vendibles" (ADN original citado en docs de época) | IMPLEMENTADO como arquitectura; **sin curso aprobado aún** (ver doc 02) |
| Dashboard = herramienta de producción del operador | Login WP7 → generación → polling jobId cada 4s → aprobaciones WP2.2/2.3 → jobs con resume (`docs/implementation/ESTADO_FINAL_IMPLEMENTACION.md:146-153`) | IMPLEMENTADO |
| Viewer = experiencia del estudiante (NO un LMS alojado) | Paquete HTML5 embebido en iframe sandbox; "el estudiante recibe un curso navegable, no JSON suelto" (`preview/route.ts:4-9`; tests delivery) | IMPLEMENTADO |
| Publicación MANUAL en la web educativa propia del usuario | "Publicación manual PHP/Hostinger: decisión de producto; no automatizar" (`AGENTS.md:26`); publicación HTTP bloqueada 503 (decisión 8, `worklog.md:272`); distribución comercial kill-switch OFF→503 / sin auth→403 | IMPLEMENTADO (bloqueo deliberado) |
| El LLM nunca aprueba | "Gates de calidad Premium + Vendible bajo control de AICF y aprobación del operador. El LLM nunca decide que un curso está aprobado" (`AGENTS.md:24-25`) | IMPLEMENTADO |
| DeepSeek principal / APIs gratuitas de apoyo | "DeepSeek es el proveedor de pago destinado a generar la parte más extensa… Las APIs gratuitas… sirven como apoyo" (`AGENTS.md:30-31`; `PrimaryModelPolicy.ts:7-8`) | IMPLEMENTADO COMO POLÍTICA (pausada bajo FREE_ONLY; reactivable sin código) |
| Materiales complementarios (PDF, etc.) | workbook/teacher-guide + exports (doc §5) | PARCIAL (ver §5) |
| Validación y control de calidad | PremiumQualityGate + QualityGates + ContentQualityGate + CourseQualityGate + PremiumRubric16 + CommercialReadiness + DeliveryPackageValidator | IMPLEMENTADO |
| Empaquetado y entrega | Release B1-B12 + allowlist + ZIP desde snapshot + delivery/ | IMPLEMENTADO |

**Características del ADN: cuáles estaban antes, cuáles se conservan, cuáles se perdieron.** Antes (Eras 1-3): pipeline spec-first, sistema pedagógico, releases, gates — se CONSERVAN (FROZEN 8/8 verificado). Se AÑADIERON (Era 4): jobs durables, sesión BFF, seguridad delivery, viewer integrado, política de modelo auditable. Se PERDIERON físicamente en la migración: `experiments/` (golden-sets, calibraciones, 40 cursos) y los artefactos de corridas históricas.

---

## 2. APIs complementarias (nombres de variables SOLO — ningún valor inspeccionado)

| Variable | Servicio consumidor | Función | Etapa | Estado |
|---|---|---|---|---|
| `DEEPSEEK_API_KEY`, `GEMINI_API_KEY`, `GROQ_API_KEY`, `MISTRAL_API_KEY` | LiteLLM (`litellm-config.yaml:5-38`) vía `LiteLLMAdapter` | Todo el pipeline LLM | Todas | IMPLEMENTADO |
| `TAVILY_API_KEY` | `ResearchAcquisitionService.ts:369` + `TavilyBudgetLedger` (300/mes, 30/job) | Búsqueda/adquisición research | Stage 1 | IMPLEMENTADO |
| `CLOUDFLARE_ACCOUNT_ID` + `CLOUDFLARE_API_TOKEN` | `ImageGenerator.tryCloudflare` (`ImageGenerator.ts:352-369`) | FLUX.1-schnell | Stage 8c | IMPLEMENTADO (requiere ambas; si no, se salta el hop) |
| `STABLE_HORDE_KEY` | `ImageGenerator.tryStableHorde` (`:372-406`) | Stable Diffusión anónimo | 8c | IMPLEMENTADO (opcional) |
| `HF_TOKEN` | `ImageGenerator.tryHuggingFace` (`:409-425`) | FLUX.1-schnell HF | 8c | IMPLEMENTADO |
| `KROKI_SERVER_URL` | `ImageGenerator.renderDiagram` (`:239`); self-hosted en `docker-compose.yml:296-316` | Mermaid→SVG | 8c | IMPLEMENTADO |
| `POLLINATIONS_TOKEN` | **NINGUNO** — `tryPollinations` (`:428-438`) es anónimo y no lee el token | — | — | **HUÉRFANA** (declarada en `env_ejemplo:183` y `.env.example:71`, 0 lecturas) |
| `ZAI_API_KEY` | Catálogo la registra (`ProviderDefinitions.ts:609-611`) pero el ZAIAdapter autentica por SDK, no por la var | GLM fallback histórico | — | NO CONECTADA a la var |
| OPENROUTER/CEREBRAS/COHERE/OPENAI/ANTHROPIC/NVIDIA_NIM/SAMBANOVA/REQUESTY/DEEPINFRA/FIREWORKS/XAI/PERPLEXITY/TOGETHER | Solo catálogo de descubrimiento; ausentes del YAML y del approval | — | — | NO CONECTADAS |
| `FACT_CHECK_ENABLED` | `FactCheckService.ts:117`; WikipediaProvider DESCONECTADO por diseño (`:58-60`) | Fact-check | Gate premium | PARCIAL (sin provider → todo UNVERIFIED, fail-closed) |
| `AICF_TELEMETRY_SINK_TOKEN`, `LLM_BUDGET_DB_PATH`, `AICF_CALL_LEDGER_DB_PATH`, `AICF_GENERATION_AUTH` | Telemetría/presupuesto/auth | Transversal | IMPLEMENTADO |

**Conclusión §6 del mandato:** las APIs gratuitas complementarias de imágenes y research SÍ están conectadas al flujo; hay un grupo de credenciales registradas solo para descubrimiento (sin routing) y una variable huérfana (`POLLINATIONS_TOKEN`).

---

## 3. Imágenes (clasificación honesta)

**Mecanismo (CONFIRMADO):** `ImageGenerator.generateImage` (`:305-341`) implementa una cadena REAL de fallback: Cloudflare Workers AI (FLUX.1-schnell) → Stable Horde anónimo → Hugging Face → Pollinations anónimo → **fallback SVG local determinista** (`MediaGenerator.generateHero/Concept/Icon/Infographic`, `media/MediaGenerator.ts:40-190`). Cualquier proveedor que devuelva >500 bytes se acepta; formato por magic bytes. Los diagramas Mermaid del storyboard se renderizan vía **Kroki** (real, 2 reintentos, fallback SVG con el código como texto, `:238-265`).

**Clasificación por tipo del mandato:**
- Imagen generada por API: **IMPLEMENTADO** (4 hops HTTP reales con código completo).
- Imagen recuperada de fuente / stock: NO EXISTE (no hay recuperación de stock).
- Placeholder: NO genérico — el fallback es SVG temático determinista con título/módulo/locale del slide.
- Recurso simulado: no en imágenes; ver exportadores §5.
- Realmente integrada: SÍ — persistidas en `courses/{id}/`, inyectadas en `lesson-N.md` (`![alt](assets/image-concept-N.ext)`, `CourseWorker.ts:2062-2090`) y en el HTML (`HTML5LearnerPackageBuilder.ts:948-953`, `:1521-1531`); assets copiados a `delivery/assets/` (`:432-437`); slides las llevan como data-URI (`InteractivePresentationEngine.ts:304-316`).

**Huecos forenses:** (1) `POLLINATIONS_TOKEN` huérfana; (2) **doble registro de imágenes** (`image-{type}-{ts36}` interno + `image-concept-{N}` re-registrado, `CourseWorker.ts:1630-1636` → cada imagen existe dos veces en disco); (3) en el `lesson-N.md` de la RAÍZ del curso el ref `assets/…` apunta a un subdirectorio que solo existe dentro de `delivery/`; (4) **cero tests** de `generateBatch`/`renderDiagram`/`tryX`/`injectImageRefs` (exportados "for verification" en `CourseWorker.ts:2023` sin consumidor de test).

---

## 4. HTML interactivo: ¿autocontenido? (CONFIRMADO)

`buildIndexHtml` (`HTML5LearnerPackageBuilder.ts:1107-1704`):

- **Autocontenido REAL:** CSS 100% inline (tokens compartidos `COURSE_STYLES`); JS vanilla inline (2 `<script>`: datos en `window.__AICF_LESSONS__`/`__AICF_QUIZ__` + IIFE); sin CDN, sin fuentes externas, sin rutas absolutas — verificado por tests ("no http/https///localhost", "no external CDN", `HTML5LearnerPackageBuilder.test.ts:564-599`). Lecciones y quiz INLINEADOS (F4B.9) → funciona en `file://` y en iframe sandbox opaco sin red; `fetch('lessons/lesson-N.html')` queda como fallback.
- **Funciona de verdad:** navegación sidebar con estado completado; carga de lección inline-first; **quiz MCQ interactivo completo** (radios, submit con corrección, explicaciones, score, validación "responde todo", reset); **progreso localStorage** `learner-progress-{courseId}` con try/catch para origen opaco; barra de progreso; Prev/Next y teclado j/k/←/→; rebase de assets; quiz en nav lateral.
- **NO interactivo / abstención honesta:** `interactions/interactions.json` es SIEMPRE `{"interactions": []}`; **short-answer NO tiene player** (solo datos copiados a `assessments/short-answer.json` y enlazados); el player de quiz solo soporta opción múltiple.
- **Accesibilidad:** tokens WCAG AA con ratios documentados, `:focus-visible`, `prefers-reduced-motion`, aria-label/aria-live/role, `.sr-only`, alt siempre, `metadata/accessibility.json`. Suite dedicada 41+ tests incl. determinismo (no Math.random/Date.now).
- **Presentación interactiva** (`InteractivePresentationEngine.ts`): reveal-like autocontenido (←/→/Espacio/Home/End/F/S/N/T, touch, dark/light, notas de orador, print CSS, imágenes data-URI).
- **¿Funciona extraído del paquete y alojado manualmente?** SÍ por diseño (autocontenido, rutas relativas, file://-safe). Verificado por tests de autocontención; **no verificado con un paquete real** porque no existe ningún curso generado en el entorno (ver doc 02).
- **Limitación real del PREVIEW (no del paquete):** la CSP del preview (`img-src data:` + `connect-src 'none'`, `preview/route.ts:61`) hace que las imágenes de lección (`assets/…` relativo a la ruta API) **no rendericen dentro del viewer del dashboard**; solo los slides (data URIs) muestran imágenes ahí. En el paquete extraído todo resuelve. (Diferencia entre preview interno y paquete exportable — distinción pedida en §7 del mandato.)

**Diferenciación pedida:** generación HTML (`ExportEngine`/`HTML5LearnerPackageBuilder`) ≠ preview interno (`/delivery/preview` + CSP) ≠ Viewer del estudiante (iframe sandbox en DeliveryPanel) ≠ paquete exportable (`delivery/` + ZIP allowlist) ≠ publicación manual externa (operador; bloqueada por diseño la automática).

---

## 5. Viewer y DeliveryPanel (CONFIRMADO — con la salvedad de evidencia de la entrega)

- **DeliveryViewer** (`master-productization.tsx:1079-1100`): `<iframe src={/api/course/${courseId}/delivery/preview} sandbox="allow-scripts" loading="lazy">` — URL parametrizada por el curso seleccionado; sandbox **sin** `allow-same-origin`.
- **DeliveryPanel** (`:1173-1258`): carga read-only por BFF GET; rebuild SOLO con botón explícito POST (sesión generation-capable); EmptyState honesto si no hay paquete. `DeliveryPackageDetails` (`:1108-1171`): 4 StatCards, tabla de checks, tabla de archivos, `packageRef` relativo (nunca ruta absoluta), viewer embebido. **Defecto cosmético:** etiqueta "Validation Checks (9)" (`:1119`) pero el validador emite **10** checks (F4B.8 añadió `course_info_valid`).
- **El HTML proviene del paquete real:** `preview/route.ts:43-64` lee `delivery/index.html` del disco y lo sirve con CSP estricta, **nunca reconstruye**; el rebuild vive en `delivery-service.ts:115-152` con gates P22/F4B.4 ANTES del builder.
- **Evidencia de integración (tests reales, no simulados):** `DeliveryIsolated.child.ts:419-486` renderiza estáticamente `DeliveryViewer`+`DeliveryPackageDetails` CON el paquete real construido y verifica: iframe presente, `src === /api/course/{id}/delivery/preview`, `sandbox === 'allow-scripts'` exacto sin same-origin, preview **byte-identical** a `delivery/index.html`, CSP `default-src 'none'` + `frame-ancestors 'self'`, y sonda/hash que sobrevive a los GET (read-only). Aserciones G1-G6 en `DeliveryOriginAndChain.test.ts:317-356`; suite adicional `F4B10-DeliveryPreview.test.ts:91-129`.
- **Contexto de las entregas:** la ENTREGA original 20261202 fue rechazada por falta de esta evidencia; el REPAIR 20261202 la incluye y fue verificada por esta auditoría (doc 08 §4: asunto 4 CORREGIDO).

---

## 6. Exportadores de materiales complementarios (Stage 9, `ExportEngine.exportAll`, 12 formatos)

| Artefacto | Exportador | Qué produce realmente | Veredicto |
|---|---|---|---|
| `course.md` | passthrough | Markdown | IMPLEMENTADO |
| `course.html` | `HTMLExporter` | HTML estático con interacciones data | IMPLEMENTADO |
| `course.html-interactive` | `InteractiveHTMLExporter` (V13) | SPA vanilla con quiz MC/SA/drag-match, score, certificado, localStorage | IMPLEMENTADO (autocontenido; extensión cruda `html-interactive`) |
| `course.docx` | `DOCXExporter` | **HTML con namespaces Office** (Word lo abre), no OOXML real | **SIMULADO** (etiqueta .docx sobre HTML) |
| `course.pdf` | `PDFExporter` | **PDF binario REAL** vía puente Puppeteer `spawnSync` con verificación magic `%PDF-`; fallback honesto a HTML print-ready si no hay Puppeteer | IMPLEMENTADO condicionado (si cae al fallback, el `course.pdf` sería HTML — degradación anunciada en logs) |
| `course.pptx` | `PPTXExporter` | **JSON de estructura de slides** ("consumible por pptxgenjs"), pptxgenjs NO integrado | **SIMULADO** (etiqueta .pptx sobre JSON) |
| `course.xml` (SCORM) | `SCORMExporter` | `imsmanifest.xml` válido 1.2/2004 — **solo el manifest**, nunca el SCO HTML | PARCIAL / NO CONECTADO a LMS; además `scorm12` y `scorm2004` ambos mapean a `course.xml` (`CourseWorker.ts:1704`) → el segundo SOBRESCRIBE al primero |
| `course.xapi` / `course.canvas` | inline ExportEngine | JSON xAPI/Canvas con interacciones reales del quiz | IMPLEMENTADO (formato de datos) |
| `course.moodle` | `MoodleExporter` | XML Moodle | IMPLEMENTADO |
| `workbook.md` / `teacher-guide.md` | `ContentGenerator.generateDocument` (L5) | Markdown **determinista extraído de las lecciones reales** (sin LLM) | IMPLEMENTADO (extracción) |

**¿Llegan al estudiante? NINGUNO de los exports course.\*:** `ReleaseAllowlist.ts:29-30` los EXCLUYE por defecto-deny. El estudiante recibe: `delivery/**` (SPA + assets + quiz + slides), course.md/json, lesson-N.md y datos de assessment. **Bloqueo para PDF/PPTX/DOCX/SCORM al estudiante: decisión de allowlist** (reversible sin tocar FROZEN — el allowlist NO es FROZEN).

---

## 7. Síntesis de clasificaciones (§5 del mandato)

| Área | Clasificación |
|---|---|
| Cadena de imágenes (CF→Horde→HF→Pollinations→SVG) | IMPLEMENTADO (real; SVG determinista como fallback legítimo) |
| Kroki/Mermaid | IMPLEMENTADO (self-hosted en compose) |
| `POLLINATIONS_TOKEN` | HUÉRFANA |
| Inyección de imágenes en lessons/HTML/delivery | IMPLEMENTADO (sin tests unitarios; doble registro en disco) |
| index.html SPA autocontenida + quiz + progreso | IMPLEMENTADO (file://-safe, WCAG AA) |
| Short-answer interactivo / interactions.json | PLACEHOLDER / abstención honesta (solo datos) |
| Viewer + DeliveryPanel + preview CSP | IMPLEMENTADO (integración probada G1-G6) |
| PDF | IMPLEMENTADO condicionado a Puppeteer |
| PPTX / DOCX | SIMULADO |
| SCORM | PARCIAL — NO CONECTADO (manifest sin SCO; colisión scorm12/2004) |
| workbook / teacher-guide | IMPLEMENTADO (determinista) |
| Exports al estudiante vía ZIP release | EXCLUIDOS POR DISEÑO (allowlist) |

---

*Continúa en `06_IDIOMAS_PAISES_LOCALIZACION.md`.*
