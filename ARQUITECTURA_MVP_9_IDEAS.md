# Arquitectura propuesta — 9 ideas de negocio AI (MVP sin coste de implementación)

**Documento de referencia:** síntesis de `9_business_ideas.html`, `diagnostico_9_ideas_ai.html` e `implementation_guide.html`.

**Objetivo:** definir una **arquitectura técnica por idea** para un **MVP** validable por ingeniería, priorizando **coste de implementación ~0€** (capas gratuitas: Vercel, Supabase, cuotas de API de desarrollo, datos abiertos, hardware ya disponible del cliente).

**Stack base del equipo (unificado donde tenga sentido):**

| Capa | Tecnología sugerida |
|------|---------------------|
| Frontend / B2B UI | **Next.js** (App Router), **React**, **Tailwind CSS** (SASS solo si el diseño lo exige), despliegue **Vercel** |
| API y orquestación | **Node.js** + **TypeScript** con **Fastify** (preferido por rendimiento/claridad) o **Express** donde el equipo ya tenga plantillas |
| Datos y auth | **Supabase** (Postgres, Auth, Storage, RLS); ficheros en Storage con URLs firmadas |
| ML / visión / pipelines pesados | **Python** (scripts, FastAPI micro-servicios puntuales, YOLOv8, Prophet, pandas) invocados vía cola o HTTP interno |
| Calidad | **Vitest** (frontend/API TS), **Pytest** (Python) |
| Bundling dev | **Vite** para apps o librerías auxiliares si separáis paquetes |

**Principios comunes al MVP:**

1. **Human-in-the-loop** en todo lo que toque decisiones regulatorias, cobertura o cumplimiento.
2. **Un solo tenant o pocos pilotos** al inicio: multi-tenant completo puede esperar.
3. **Colas opcionales:** Supabase Edge Functions + `pg_cron` o un worker Node con BullMQ + Redis gratuito (Railway/Upstash free tier) solo si hace falta async real.
4. **LLM:** APIs con cuota de desarrollo (Anthropic/OpenAI); en demos locales, límites estrictos de tokens.

---

## Índice por vertical

1. [Operaciones industriales — visión](#1-operaciones-industriales--visión)
2. [Seguros regulados — documentos y riesgo](#2-seguros-regulados--documentos-y-riesgo)
3. [Energía y sostenibilidad](#3-energía-y-sostenibilidad)
4. [Resumen ejecutivo de priorización](#4-resumen-ejecutivo-de-priorización)

---

## 1. Operaciones industriales — visión

### 1.A VisualQC-as-a-Service (envases F&B) — `mv-a`

**Problema:** inspección visual en línea para relleno, etiqueta, tapa, cuerpos extraños.

**Arquitectura MVP (deep dive):**

```
[Cámara USB / tablet en planta] → captura de frame o vídeo corto
        ↓
[Edge ligero: Python + Ultralytics YOLOv8] inferencia local (Jetson o PC del cliente en piloto)
        ↓
[Opción A sin edge en día 1] Subida de imagen a Supabase Storage → webhook
        ↓
[Worker Python FastAPI] preprocesado + modelo YOLOv8 exportado ONNX/Torch
        ↓
[API Node Fastify] recibe resultado JSON (clases, bbox, confianza), reglas de negocio por SKU
        ↓
[Next.js] dashboard: lotes, alertas, histórico; estado “revisar” si confianza < umbral
```

- **Por qué mix Node + Python:** el equipo domina TS; la inferencia YOLO y fine-tuning viven en Python. Fastify expone `/inspect` que internamente llama al servicio Python (mismo repo monorepo o contenedor aparte en free tier).
- **Datos:** tablas `skus`, `defect_labels`, `inspections` (jsonb con detección), `thresholds` por cliente.
- **MVP sin coste:** una cámara del cliente; entrenamiento en máquina local; Supabase free; Vercel hobby.

**Riesgo (diagnóstico):** no es “SaaS puro”; el MVP debe ser **demo + piloto pagado** con un SKU, no producto multi-línea.

---

### 1.B Inspección textil (LatAm) — `mv-b`

**Problema:** defectos de tela (manchas, rotos, trama, color) en talleres.

**Arquitectura MVP:**

```
[App web Next.js o PWA] captura desde móvil en mesa de luz / muestrario
        ↓
Supabase Storage (imagen)
        ↓
Cola ligera → Python: YOLOv8 o segmentación; dataset few-shot por fábrica
        ↓
Fastify: reglas “defecto crítico vs aviso”
        ↓
Dashboard React: informe por rollo/lote, export CSV
```

- **Diferencial técnico:** dataset por cliente en tablas `samples` + etiquetas; versionado de modelo en carpeta o MLflow ligero (opcional).
- **MVP:** solo **un tipo de defecto** (p. ej. manchas), alineado al documento original.

**Riesgo:** ticket y fragmentación; arquitectura mínima y **partner** (INEXMODA) como canal, no over-engineering multi-tenant.

---

### 1.C Inspección de soldadura y superficie (metal, UE) — `mv-c`

**Problema:** porosidad, grietas, inclusiones; contexto EN/ISO.

**Arquitectura MVP:**

```
[Imagen 2D industrial / cámara fija] → Storage
        ↓
Python: modelo de visión + pipeline de informe (plantillas EN)
        ↓
Fastify: genera PDF de inspección (no “aprobación” automática)
        ↓
Next.js: cola de piezas, firma del inspector humano
```

- **Componente clave:** plantillas de informe (Jinja2/WeasyPrint desde Python o PDF en Node con `pdf-lib` + datos estructurados).
- **Compliance:** rol “inspector” obligatorio; IA como **asistente de captura y borrador**.

**Riesgo (diagnóstico):** ciclo largo y exigencia técnica; MVP = **un tipo de junta soldada** + informe borrador + trazabilidad.

---

## 2. Seguros regulados — documentos y riesgo

### 2.A Inteligencia documental en siniestros marítimos — `ins-a`

**Problema:** PDFs heterogéneos (B/L, survey, notas); extracción y triage.

**Arquitectura MVP (alineada al implementation guide, adaptada al stack):**

```
Next.js (upload PDF, tabla de campos, banderas de cobertura)
        ↓
Fastify POST /claims/upload → Supabase Storage + fila claims(status=pending)
        ↓
Worker: Python FastAPI o script Node:
  - extracción texto: PyMuPDF (pdf-parse en Node como alternativa)
  - clasificación tipo de documento: LLM pequeño o reglas + LLM
  - extracción JSON schema: Anthropic/OpenAI API
        ↓
Postgres: jsonb extracted, confidence, coverage_gap, settlement_draft
        ↓
UI: revisión humana obligatoria antes de “exportar”
```

**Flujo agente (lógico):** Clasificador → Extractor → Validador reglas → Redactor borrador → **Humano**.

**Modelo de datos mínimo:** `orgs`, `claims`, `documents`, `reviews`, auditoría append-only.

**Por qué encaja el diagnóstico:** máximo potencial **agentic** sin hardware; posicionamiento **triage**, no decisión automática (Solvency II / gobernanza).

---

### 2.B Detección de fraude agrícola — `ins-b`

**Problema:** cruce satélite + clima + histórico de siniestros.

**Arquitectura MVP:**

```
Python (local o Functions): sentinelsat / Google Earth Engine API / copernicus open
        ↓
Series NDVI + features (Python pandas)
        ↓
Modelo: baseline RandomForest/XGBoost cuando existan etiquetas; sin labels, solo **anomalía** vs histórico regional
        ↓
Fastify: API “score de consistencia” + explicación textual vía LLM (hechos, no veredicto legal)
        ↓
Next.js: mapa + timeline (Leaflet/maplibre en cliente)
```

**Dependencia crítica:** datos etiquetados; el MVP “sin coste” es **demo pública** (GitHub) + solicitud de partnership (Finagro/Agroseguro) como en el documento — la arquitectura debe permitir **enchufar** un CSV de fraude cuando exista.

**Riesgo (diagnóstico):** ejecutabilidad temprana débil sin datos; la arquitectura es válida pero el **cuello de botella es datos**, no código.

---

### 2.C Cumplimiento de pólizas de crédito comercial — `ins-c`

**Problema:** vigilar límites, declaraciones, primas; hoy en hojas de cálculo.

**Arquitectura MVP:**

```
Ingesta: PDF/Excel de pólizas → Storage
        ↓
LLM + reglas: extracción de condiciones a JSON normalizado
        ↓
Motor de reglas en TypeScript (json-rules-engine o código explícito): deadlines, umbrales
        ↓
Supabase: policies, obligations, events, alerts
        ↓
Next.js: panel de cumplimiento, informes exportables
```

**Integraciones MVP:** correo (Resend free) y CSV manual; sin ERP al inicio.

**Riesgo:** ventas largas y confianza; MVP = **auditoría pagada** con GPT custom + entrega humana, luego SaaS.

---

## 3. Energía y sostenibilidad

### 3.A Optimizador de coste energético (PYME industrial UE) — `en-a`

**Problema:** forecast, despacho recomendado, más adelante demand response.

**Arquitectura MVP:**

```
Ingesta CSV manual (piloto) o API comercializador cuando exista OAuth
        ↓
Timescale en Supabase o Postgres con particiones por `meter_readings(ts, kwh, …)`
        ↓
Python job: Prophet / statsmodels para baseline; anomalías sklearn
        ↓
LLM: narrativa de recomendaciones (ahorro estimado)
        ↓
Fastify: REST + envío informes (n8n self-hosted opcional)
        ↓
Next.js + Recharts: curvas, picos, tarifas (ENTSO-E si aplica)
```

**Orden de complejidad:** primero **informe semanal manual** validado; luego automatización.

**Riesgo:** prometer control automático de cargas; el MVP es **recomendación + reporting**, no SCADA.

---

### 3.B Plataforma CSRD / emisiones (ESRS E1) — `en-b`

**Problema:** recogida de datos y reporting para mid-market UE.

**Arquitectura MVP:**

```
Next.js: wizard multipaso (React Hook Form + Zod)
        ↓
Supabase: companies, activities, emissions_factors_cache
        ↓
Motor cálculo: librería Python pura (factores DEFRA/IPCC/ENTSO-E embebidos versionados)
        ↓
Generación informe: Jinja2 → HTML → WeasyPrint PDF; narrativas LLM desde datos tabulares
        ↓
Stripe (modo test / poco volumen) para kit pagado o SaaS anual
```

**Canal GTM:** tabla `partners` + comisiones manuales al inicio.

**Riesgo:** commoditización; defensa = **vertical** (p. ej. solo food manufacturing) o **white-label** a despachos.

---

### 3.C Gestión energética cadena de frío — `en-c`

**Problema:** energía + restricciones térmicas + deshielo.

**Arquitectura MVP:**

```
Series: kWh + temperatura + eventos puertas (CSV al inicio)
        ↓
Python: modelo de ventanas de deshielo “what-if” + restricciones (límites T)
        ↓
Fastify: API de escenarios (sin control directo de equipo en v1)
        ↓
Next.js: vista por instalación, alertas de desviación térmica
```

**Específico:** tabla `defrost_schedules` simulados vs histórico; reglas de negocio GDP/food safety como checklists en UI.

**Riesgo:** acceso a datos y sensores; MVP con **un almacén piloto** y datos exportados manualmente.

---

## 4. Resumen ejecutivo de priorización

Según el diagnóstico interno:

| Prioridad sugerida | Idea | Motivo breve |
|--------------------|------|----------------|
| 1 | **Marine Cargo Claims (`ins-a`)** | Software puro, alto automatizable, demo clara, encaja Fastify + Supabase + LLM |
| 2 | **Energy Optimizer (`en-a`)** | Ahorro medible; empezar por CSV + informes, no control |
| 3 | **CSRD (`en-b`)** | Urgencia regulatoria; motor Python + PDF + partners |
| 4–6 | VisualQC, Textil, Cold chain | Valor real pero más dependencia de datos físicos o sector |
| 7–9 | Trade credit, Agri fraud, Soldadura | Ticket o datos o complejidad industrial; mejor tras referencia o datos |

---

## Patrón de repositorio recomendado (monorepo MVP)

```
/apps/web          # Next.js + Tailwind (Vercel)
/apps/api          # Fastify + TypeScript (Node, ej. Railway free)
/packages/shared   # Tipos Zod, contratos API
/services/ml       # Python: FastAPI opcional, jobs YOLO/Prophet/PDF
```

- **Tests:** Vitest en `apps/api` y `apps/web`; Pytest en `services/ml`.
- **Secrets:** variables en Vercel / Supabase / `.env` local; nunca en repo.

---

## Coste de implementación (orientativo)

| Concepto | Enfoque MVP |
|----------|----------------|
| Hosting frontend | Vercel hobby |
| DB + Auth + ficheros | Supabase free tier |
| API Node | Railway/Render/Fly free o capa serverless |
| Python ML | Misma máquina del piloto, laptop, o contenedor free |
| LLM | Créditos desarrollo; minimizar tokens con extracción por chunks |
| Datos satélite / clima | APIs públicas gratuitas con límites |

**Nota:** “sin coste” significa **sin gasto fijo de producto** al validar; un piloto puede asumir **coste marginal de API** (decenas de euros) que debe budgetizarse como “experimento”.

---

## Cierre

Este documento fija **una arquitectura coherente por idea** usando el stack acordado (TypeScript/Node/Fastify, React/Next/Vercel, Supabase, Python donde la IA/ML lo exige) y el **MVP mínimo** para que ingeniería pueda **construir y medir** sin despiegues enterprise. La priorización debe seguir **acceso a datos en &lt;30 días** y **piloto cobrable en &lt;60 días**, como recomienda el diagnóstico.

*Generado para el proyecto gorleone — arquitectura de referencia MVP 2026.*
