# 06 — IDIOMAS, PAÍSES Y LOCALIZACIÓN INTERNACIONAL: capacidades reales

**Auditoría forense integral AICF V5.2 — 2026-12-02. Solo lectura.**
**Criterio del mandato: no basta un selector en el dashboard; se audita el recorrido completo hasta el contenido final.**

---

## 1. Catálogos (CONFIRMADO)

| Fuente | Países | Idiomas/locales | Consumidores reales |
|---|---|---|---|
| `src/lib/runtime/locale/CountryCatalog.ts` (base) | **9**: pe, mx, ar, cl, co, br, es, us, global | 8 locales (es-PE/MX/AR/CL/CO/ES, pt-BR, en-US) | Dashboard (`generate.tsx:880`), CountryEngine, HTML5LearnerPackageBuilder |
| `src/lib/runtime/locale/CountryCatalogExtended.ts` | **+45 = 54 total** | +45 locales (ja-JP, ko-KR, zh-CN/HK/TW, ar-EG/AE/SA, he-IL, hi-IN… — 25 idiomas) | SOLO 2: `PricingRecommendationEngine.ts:25-28` y `/api/countries/route.ts:35-40` (API **sin consumidor de UI**) |
| `modules/localization/LocalizationModule.ts` | n/a | SUPPORTED_LOCALES = en, es, fr, de, pt, ja, zh | **Ninguno en producción** — diccionario de 5 frases con fallback `[translate:text]` (huérfano, doc 07) |
| UI `generate.tsx` | selector single-select **solo los 9 base** (`:880`, requerido `:387`) | `<Select>` con 5 idiomas: en, es, pt, fr, de (`:843-848`) | — |
| `generateSchema` | `country: z.string().max(64).default('global')` (`route.ts:208`) | `locale: z.enum(['en','es','pt','fr','de']).default('en')` (`:207`) | — |

**Datos por país** (`CountryEntry`, `CountryCatalog.ts:6-23`): moneda (código/símbolo/formatLocale), legislación (nombre+URL+topic: p.ej. Ley 29733/SBS para pe), empresas locales (Credicorp, Alicorp…), terminología, casos reales (Yape/Plin), ejemplos, ejercicios, datasets (INEI, datosabiertos), estadísticas 2024, referencias, `culturalAdaptation`. **No hay campo separado de "instituciones" ni "contexto educativo"** (se reduce a culturalAdaptation, 2 strings/país).

---

## 2. Recorrido COMPLETO del país/idioma por el pipeline (dónde se USA y dónde se IGNORA)

```
UI: locale (5 idiomas) + country (9, single-select) + pricing{amount,currency,country}
 └─ POST /api/bff/generate-course → /api/generate-course (schema :203-253)
     └─ CourseWorker.run()
         ├─ S1 Research: perfiles regulatorios por país SOLO pe/mx/co/cl/ar
         │   (SOURCE_PROFILES 'regulatory-pe' sbs.gob.pe… ResearchAcquisitionService.ts:128-141;
         │    clasificación regex ley/SBS/BCRA/CNBC… :150-160; país AUTORITATIVO :186)     ✅ USA
         ├─ S3 AgentCoordinator.coordinate({topic, locale…}) :580-591                    ⚠ country NO se pasa
         ├─ S3c AssetGenerator.generateAll({locale}) :607-611                             ⚠ solo locale
         ├─ S4a CurriculumPlanner.plan: prompt "Locale: es" :368-370 y
         │   "Country: pe" :372-373 — UNA LÍNEA; el catálogo NO llega al planner          ⚠ mínimo
         ├─ S4b premiumLesson: bloque "## LOCALIZATION REQUIREMENTS (MANDATORY)"
         │   (PromptOrchestrator.ts:83): pe→SBS/Ley 29733; mx→LFPDPPP; cl→19.628/21.719;
         │   co→Ley 1581; ar→25.326 + "case study from the target country"               ✅ USA (5 países)
         │   ⚠ CONTRADICCIÓN documentada: regla 1 "Do NOT mention countries…" vs bloque
         │   MANDATORY (worklog.md:78 "Punto B — CONFIRMADO")
         │   ⚠ secciones obligatorias SIEMPRE en español ("## Bienvenida"…) aunque locale=en
         ├─ Quiz/ShortAnswer: locale/expectedLanguage                                     ⚠ solo idioma
         ├─ S8 Documentos (workbook/teacher-guide): builders DETERMINISTAS EN
         │   ESPAÑOL FIJO (ContentGenerator.ts:938-990)                                  ❌ locale ignorado
         ├─ S8b Storyboard: countryEngine.buildContext(country) → LocaleContext
         │   COMPLETO (terminología/empresas/casos por país SÍ llegan) :1566-1593        ✅ USA
         ├─ S8c Imágenes: buildContext(country) :1612-1613                               ✅ USA
         ├─ Pricing: recommendPrice({country}) — 21 países, base calibrada PEN 199…      ✅ USA
         └─ Manifest final: {locale, country} (ISO-2 minúscula: 'pe')
 └─ Delivery (HTML5LearnerPackageBuilder):
     ⚠⚠ **BUG CRÍTICO CONFIRMADO**: el course.json del pipeline lleva
     metadata.country='pe' (ISO), pero resolveCountryCode() espera NOMBRE COMPLETO
     ('Peru' — COUNTRY_NAME_TO_CODE :103-156 NO contiene 'pe'). locale 'es' no tiene
     región → fallback 'global' (:827-845) → localization/locale.json SIEMPRE sale
     country="Global", currency USD/$/en-US (:854-883, :484-488). LA MONEDA LOCAL SE
     PIERDE EN EL PAQUETE para todos los cursos vivos. Los tests usan 'Peru'/
     'United States' (test:181,822) → el bug pasa inadvertido.
```

---

## 3. Idiomas de CONTENIDO: evidencia real

- **Definición:** enum de 5 (schema+UI); `Language: {{language}}` en premiumLesson; PERO las secciones obligatorias del template están hardcodeadas en español y workbook/teacher-guide son deterministas en español.
- **Evidencia de cursos generados (manifests del ZIP de migración, 21 cursos oct-2026):** **21/21 con `"locale": "es"`; 20 con `"country": "pe"`, 1 `"global"`; todos `courseQualityStatus: REJECT`** (de la época). **Cero cursos en en/pt/fr/de; cero en países ≠ pe/global.**
- **Perú como referencia:** objetivo comercial de ejemplo "…fintech peruana que cumpla con la SBS" (`route.ts:216`); caso "Una fintech peruana…" en premiumLesson; perfil regulatory-pe; tests S1 con `country:'PE'` y "Compliance normativo SBS" (`S1-Acquisition.test.ts:149,208`); fixture delivery con `country:'Peru'`.

**Conclusión:** existe **localización REAL (no solo traducción)** para el par es-PE: legislación (SBS/Ley 29733), fuentes (sbs.gob.pe, INEI), casos (Yape/Plin), moneda (PEN), terminología. Para mx/ar/cl/co existe el mismo mecanismo (legislación + perfiles research) pero **sin demostración**. Para el resto: SOLO catálogo/pricing.

---

## 4. Matriz países × idiomas × capacidades (DEMOSTRADO vs PREVISTO)

| País | Catálogo | Selector UI | Research perfiles | Planner | premiumLesson legislación | Storyboard/Img LocaleContext | Pricing local | Delivery moneda | DEMOSTRADO (curso) |
|---|---|---|---|---|---|---|---|---|---|
| **pe** | ✅ 9-base | ✅ | ✅ SBS | ✅ | ✅ SBS/29733 | ✅ | ✅ PEN 199 | ⚠ roto→USD | ✅ **20 cursos es** |
| mx | ✅ | ✅ | ✅ | ✅ línea | ✅ LFPDPPP | ✅ | ✅ MXN 499 | ⚠→USD | ❌ |
| ar | ✅ | ✅ | ✅ BCRA | ✅ línea | ✅ 25.326 | ✅ | ✅ ARS 8.999 | ⚠→USD | ❌ |
| cl | ✅ | ✅ | ✅ CMF | ✅ línea | ✅ 19.628/21.719 | ✅ | ✅ CLP 19.900 | ⚠→USD | ❌ |
| co | ✅ | ✅ | ✅ SFC | ✅ línea | ✅ 1581 | ✅ | ✅ COP 99.900 | ⚠→USD | ❌ |
| br | ✅ | ✅ | ❌ | ✅ línea | ❌ | ✅ | ✅ BRL 199 | ⚠→USD | ❌ |
| es | ✅ | ✅ | ❌ | ✅ línea | ❌ | ✅ | ✅ EUR 99 | ⚠→USD | ❌ |
| us | ✅ | ✅ | ❌ | ✅ línea | ❌ | ✅ | ✅ USD 99 | ⚠ (ok por azar) | ❌ |
| global | ✅ | ✅ | ✅ open | ✅ | ➖ Global | ✅ | ✅ | ⚠ (ok) | ✅ 1 curso es |
| +45 extended (jp, kr, cn, in, de, fr, it, gb, ca, au, za, sa, ae, il, eg, sg, th, vn,…) | ✅ extended | ❌ | ❌ | ❌ | ❌ | ❌* | ✅ base calibrada / ⚠ fallback USD 99 | ❌* | ❌ |

\* El LocaleContext de storyboard/imágenes cae al catálogo BASE (9) para los 45 extendidos (`CountryEngine.ts:4,27` importa de CountryCatalog, no del Extended) → también degradan a global ahí.

**Idiomas:** es = DEMOSTRADO. en/pt/fr/de = PREVISTO (schema+UI) sin soporte real de plantillas (secciones fijas en español; docs en español). ja/zh y resto = SOLO metadatos del catálogo.

**Adaptación internacional (legislación/instituciones/fuentes/terminología/moneda/datos/casos/economía/contexto):** existe como MECANISMO real (LocaleContext + perfiles research + prompt regulatorio + pricing calibrado) **demostrado únicamente para es-PE**; el mandato de "curso de Perú como referencia para adaptar a otros países" es viable para mx/ar/cl/co sin cambios estructurales (mismo mecanismo) y requiere trabajo para el resto (perfiles research, bloques de prompt, selector extended, fix de moneda en delivery).

---

## 5. Hallazgo accionable de mayor ROI

El bug ISO-vs-nombre de `resolveCountryCode` (`HTML5LearnerPackageBuilder.ts:827-845`) degrada TODOS los cursos vivos a Global/USD en `localization/locale.json` del paquete. Corrección quirúrgica propuesta en `UNIFIED-INTEGRATION.patch` (FIX-1): aceptar ISO-2 minúscula directamente. No toca FROZEN; los nombres completos siguen resolviendo por el mapa existente.

---

*Continúa en `07_COMPONENTES_HUERFANOS_Y_CABLEADO.md`.*
