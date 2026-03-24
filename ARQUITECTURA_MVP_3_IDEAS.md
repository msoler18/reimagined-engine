# Arquitectura MVP — tres productos (visión unificada)

Este documento agrupa **solo las tres ideas seleccionadas** para el MVP. Cada sección tiene **dos lecturas**:

| Audiencia | Qué encontrará |
|-----------|----------------|
| **No técnica** | Problema, valor, flujo de negocio y diagramas sencillos |
| **Técnica** | Sistemas, datos, integraciones y diagramas de arquitectura |

**Stack común acordado:** TypeScript, Node.js (**Fastify**), **React**, **Next.js**, **Vercel**, **Supabase**, **Tailwind**, **Vitest**; **Python** para ML, PDF y jobs pesados cuando aplique.

**Principio transversal:** la IA **asiste**; las decisiones finales (cobertura, dinero, cumplimiento legal) siguen siendo **humanas** en el MVP.

---

## Mapa de las tres ideas

```mermaid
flowchart LR
  subgraph seguros [Seguros marítimos]
    M[Marine Cargo<br/>Document Intelligence]
  end
  subgraph energia [Energía industrial]
    E[Energy Cost Optimizer<br/>PYMEs industriales]
  end
  subgraph sostenibilidad [Sostenibilidad / reporting]
    C[CSRD Energy and Emissions<br/>Reporting Platform]
  end
  M --- Plataforma[Capa común opcional]
  E --- Plataforma
  C --- Plataforma
```

**Cómo se diferencian en una frase:**

| Idea | Entrada típica | Salida típica |
|------|----------------|----------------|
| Marine Cargo | PDFs de siniestro (B/L, informes, notas) | Datos estructurados + borradores para el ajustador |
| Energy Optimizer | Datos de contador / CSV de consumo | Informes de despilfarro + recomendaciones de horarios |
| CSRD | Cuestionario de actividades y energía | Cálculo de emisiones + informe alineado ESRS E1 |

---

## Plataforma compartida (grupo de sistemas)

Tres productos pueden **compartir** la misma base operativa para reducir coste y caos; cada uno añade solo sus módulos específicos.

```mermaid
flowchart TB
  subgraph usuarios [Usuarios]
    U[Usuarios finales / pilotos]
  end

  subgraph presentacion [Presentación]
    WEB[Next.js en Vercel]
  end

  subgraph aplicacion [Aplicación]
    API[API Node + Fastify]
  end

  subgraph datos [Datos y ficheros]
    SB[(Supabase Postgres + Auth + Storage)]
  end

  subgraph inteligencia [Inteligencia de negocio]
    PY[Servicios Python opcionales]
    LLM[API LLM]
  end

  U --> WEB
  WEB --> API
  API --> SB
  API --> PY
  API --> LLM
  PY --> SB
```

| Sistema | Rol | Notas MVP |
|---------|-----|-----------|
| **Next.js (Vercel)** | Interfaz web, subida de archivos, tableros | Un proyecto puede servir tres “áreas” por rutas (`/claims`, `/energy`, `/csrd`) o tres despliegues si preferís aislar. |
| **API Fastify** | Reglas de negocio, permisos, orquestación | Unifica autenticación y evita duplicar lógica. |
| **Supabase** | Usuarios, organizaciones, metadatos, PDFs/CSVs | RLS por `org_id` cuando paséis de un piloto a varios clientes. |
| **Python** | Donde haga falta: series temporales, PDF pesado, pipelines ML | Invocado por la API (HTTP interno o cola), no expuesto a internet directamente. |
| **LLM (API)** | Extracción, clasificación, redacción de borradores | Uso acotado; logs para auditoría. |

---

# Idea 1 — Marine Cargo Claim Document Intelligence

## Para público no técnico

**Problema:** Los siniestros de carga marítima llegan como **muchos PDFs distintos** (conocimiento de embarque, informes de avería, notas del perito). Hoy alguien los lee a mano durante **semanas**.

**Qué hace el producto:** Sube los documentos; el sistema **extrae campos** (valor, puertos, tipo de mercancía, causas, etc.), **señala posibles lagunas de cobertura** y prepara **borradores** para que el ajustador humano revise y cierre.

**Promesa comercial:** No sustituir al ajustador: **acelerar el triage documental** y reducir errores de transcripción.

**Flujo de negocio (simple):**

```mermaid
flowchart LR
  A[Documentos del siniestro] --> B[Sistema ordena y extrae datos]
  B --> C[Revisión humana del ajustador]
  C --> D[Informe y decisión final]
```

## Para público técnico

### Agrupación de subsistemas

| Subsistema | Responsabilidad |
|------------|-----------------|
| **Ingesta** | Upload multipart → Storage; registro `claim` + `document` en Postgres. |
| **Pipeline documental** | Texto desde PDF (PyMuPDF u homólogo) → clasificación de tipo de doc → extracción JSON con esquema por tipo. |
| **Reglas y riesgo** | Comprobaciones deterministas (campos nulos, umbrales) + flags para revisión obligatoria. |
| **Redactor asistido** | LLM genera borrador de liquidación solo si pasan reglas (p. ej. confianza mínima, sin gap crítico sin revisar). |
| **Auditoría** | Log de quién aprobó qué y cuándo. |

### Diagrama de flujo del pipeline

```mermaid
flowchart TB
  PDF[PDF en Storage] --> TXT[Extracción texto]
  TXT --> CLS[Clasificador tipo documento]
  CLS --> EXT[Extractor schema JSON + confianza]
  EXT --> VAL[Validación + reglas cobertura]
  VAL --> HITL{¿Revisión obligatoria?}
  HITL -->|Sí| UI[Cola revisión UI]
  HITL -->|No| DRAFT[Borrador settlement LLM]
  UI --> DRAFT
  DRAFT --> OUT[Estado final / export]
```

### Diagrama de secuencia (MVP)

```mermaid
sequenceDiagram
  participant U as Usuario
  participant W as Next.js
  participant A as Fastify API
  participant S as Supabase
  participant P as Python pipeline
  participant L as LLM API

  U->>W: Sube PDFs
  W->>A: POST /claims/.../documents
  A->>S: Guarda fichero + metadatos
  A->>P: Procesar documento
  P->>L: Extracción estructurada
  L-->>P: JSON + confidences
  P-->>A: Resultado normalizado
  A->>S: Persiste extracción + flags
  A-->>W: Estado + datos para UI
  U->>W: Aprueba / corrige
  W->>A: POST /claims/.../review
  A->>S: Auditoría + siguiente paso
```

### Modelo de datos (mínimo)

- `organizations`, `users`
- `claims` (estado: `uploaded` → `processing` → `review` → `completed`)
- `documents` (tipo, `storage_path`, hash)
- `extractions` (`jsonb`, `confidence`, `model_version`)
- `reviews` (usuario, correcciones, timestamp)

### MVP fuera de alcance

Integraciones ERP, procesamiento masivo por API pública, decisión automática de indemnización, app móvil nativa.

---

# Idea 2 — AI Energy Cost Optimizer for Industrial SMEs

## Para público no técnico

**Problema:** La factura eléctrica de una fábrica **no explica** cuándo se malgasta energía ni **qué cambiar primero** (picos en hora cara, arranques simultáneos, etc.).

**Qué hace el producto:** Con datos del contador (o un CSV exportado al inicio), el sistema **detecta patrones**, **compara con tarifas** cuando sea posible y entrega **recomendaciones claras** (“desplazar X a franja Y”, “revisar arranque del compresor”). Opción futura: participar en programas de respuesta a la demanda; **en MVP no se controla maquinaria** desde la nube.

**Promesa comercial:** Empezar como **“radiografía de coste y despilfarro”**; escalar a automatización solo con integración acordada.

**Flujo de negocio (simple):**

```mermaid
flowchart LR
  A[Datos de consumo hora a hora] --> B[Análisis y comparación con tarifas]
  B --> C[Recomendaciones priorizadas]
  C --> D[Fábrica decide acciones en planta]
```

## Para público técnico

### Agrupación de subsistemas

| Subsistema | Responsabilidad |
|------------|-----------------|
| **Ingesta de series** | CSV en pilotos; luego conectores OAuth a APIs de comercializadora (por país/proveedor). |
| **Almacén temporal** | Tabla time-series o Timescale en Supabase: `timestamp`, `kwh`, coste estimado, franja tarifaria. |
| **Motor analítico** | Baseline Prophet/statsmodels + anomalías (Z-score / IsolationForest); sin “control” SCADA. |
| **Capa narrativa** | LLM traduce hallazgos numéricos a texto accionable (con límites anti-alucinación: solo datos citados). |
| **Entrega** | Dashboard Next.js + informe PDF/email semanal (n8n/Resend en free tier si aplica). |

### Diagrama de componentes

```mermaid
flowchart TB
  subgraph fuentes [Fuentes de datos]
    CSV[CSV exportado contador]
    API[API comercializadora futura]
  end

  subgraph core [Core producto]
    ING[Ingesta y normalización]
    TS[(Series en Postgres / Timescale)]
    FC[Forecast + anomalías Python]
    NAR[Narrativa LLM opcional]
  end

  subgraph salida [Salida]
    DASH[Dashboard Next.js]
    REP[Informe PDF / email]
  end

  CSV --> ING
  API --> ING
  ING --> TS
  TS --> FC
  FC --> NAR
  NAR --> DASH
  NAR --> REP
  TS --> DASH
```

### Flujo semanal recomendado (MVP)

```mermaid
flowchart LR
  S[Snapshot datos] --> J[Job programado]
  J --> F[Forecast 7d + anomalías 7d]
  F --> R[Ranking de eventos por coste]
  R --> L[LLM: explicación + recomendaciones]
  L --> E[Email / PDF + URL dashboard]
```

### Modelo de datos (mínimo)

- `sites` o `plants` (fábrica piloto)
- `meter_readings` (`ts`, `kwh`, `tariff_zone`, `cost_eur` opcional)
- `recommendations` (`type`, `estimated_saving_eur`, `window`, `status`)
- `dr_events` (opcional, fase 2: solo notificación, no control)

### MVP fuera de alcance

Control automático de cargas, integración completa multi-comercializador, participación formal como agregador DR (requiere proceso regulatorio aparte).

---

# Idea 3 — CSRD Energy & Emissions Reporting Platform

## Para público no técnico

**Problema:** Muchas empresas medianas en la UE deben **reportar emisiones y energía** bajo normas CSRD/ESRS; no tienen ni herramientas ni datos centralizados.

**Qué hace el producto:** Guía paso a paso para **introducir datos** (combustibles, electricidad, partes relevantes de alcance 3), **calcula emisiones** con factores públicos versionados y genera un **informe estructurado** alineado con el estándar (p. ej. ESRS E1), con textos de metodología asistidos por IA.

**Promesa comercial:** Reducir el caos de hojas de cálculo; **no sustituye al auditor** en el MVP.

**Flujo de negocio (simple):**

```mermaid
flowchart LR
  A[Datos de actividad y energía] --> B[Cálculo emisiones y huecos]
  B --> C[Borrador informe CSRD-ready]
  C --> D[Revisión interna / asesor]
```

## Para público técnico

### Agrupación de subsistemas

| Subsistema | Responsabilidad |
|------------|-----------------|
| **Wizard de recogida** | Formularios multipaso (React Hook Form + Zod), ayuda contextual. |
| **Motor de cálculo** | Librería **Python pura** (factores IPCC/DEFRA/ENTSO-E embebidos y versionados); tests unitarios obligatorios. |
| **Gestión de calidad de dato** | Flags `measured` / `estimated` / `proxy` por línea de actividad. |
| **Generación de informe** | Jinja2 → HTML → WeasyPrint PDF; secciones narrativas vía LLM **solo** a partir de totales y metadatos ya validados. |
| **Canal partners** | Rol “despacho contable”: ve clientes y comisiones (manual al inicio). |

### Diagrama de flujo end-to-end

```mermaid
flowchart TB
  W[Wizard datos] --> G[Gap checker]
  G -->|Faltan campos| W
  G -->|OK| CAL[Motor emisiones Python]
  CAL --> SUM[Resumen Scope 1/2/3 parcial]
  SUM --> LLM[LLM: narrativas ESRS desde SUM]
  LLM --> PDF[Render PDF WeasyPrint]
  PDF --> REV[Revisión humana]
```

### Diagrama de capas (separación legal/técnica)

```mermaid
flowchart TB
  subgraph presentation [Presentación]
    UI[Next.js]
  end

  subgraph domain [Dominio]
    WZ[Wizard + validación]
    ENG[Motor cálculo determinista]
  end

  subgraph narrative [Narrativa asistida]
    LLM[LLM solo con JSON validado]
  end

  subgraph output [Salida]
    PDF[PDF + trazabilidad factores]
  end

  UI --> WZ
  WZ --> ENG
  ENG --> LLM
  ENG --> PDF
  LLM --> PDF
```

### Modelo de datos (mínimo)

- `companies` (sector, país, año fiscal, `partner_id` opcional)
- `activity_entries` (combustible, kWh, unidades, origen dato)
- `emissions` (scope, categoría, `co2e_tonnes`, `factor_source`, `factor_version`)
- `reports` (`pdf_url`, `status`: `draft` | `final`)

### MVP fuera de alcance

Alcance 3 completo, conexión ERP, módulo de assurance de auditor, multi-idioma completo.

---

## Comparativa rápida de las tres ideas

**Ejes conceptuales (sin diagrama):** *dependencia de datos externos* (muestras de siniestros, medición horaria, inputs del cliente) frente a *complejidad de producto* (pipeline documental vs series temporales vs motor regulado). La tabla siguiente resume el equilibrio.

| Criterio | Marine Cargo | Energy Optimizer | CSRD |
|----------|--------------|------------------|------|
| **Núcleo técnico** | LLM + PDF + reglas | Series temporales + anomalías | Formularios + motor determinista + PDF |
| **Principal riesgo de producto** | Calidad extracción y confianza del sector | Expectativa de “automatizar planta” | Commoditización / competencia |
| **Rol de la IA** | Extracción y redacción asistida | Explicación de hallazgos | Textos de divulgación a partir de números |
| **Humano obligatorio** | Ajustador | Responsable energía / planta | Finanzas / sostenibilidad / asesor |

---

## Cómo presentar este documento

1. **A dirección o negocio:** usar solo las subsecciones **“Para público no técnico”** y el **mapa de las tres ideas**.  
2. **A ingeniería:** las tablas de subsistemas, diagramas Mermaid y modelos de datos mínimos.  
3. **Orden sugerido de pilotos:** Marine Cargo (demo rápida con PDFs) → Energy (CSV real) → CSRD (kit + wizard cuando haya plantilla validada).

---

*Documento unificado: tres productos, una plataforma compartida, dos niveles de lectura. Referencia cruzada con `implementation_guide.html` y el diagnóstico técnico previo.*
