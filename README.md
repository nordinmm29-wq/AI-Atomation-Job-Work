# 🤖 AI Automation Job Watcher

Workflow n8n que monitoriza automáticamente ofertas de trabajo en automatización e IA desde múltiples plataformas y te envía un resumen diario por email. Elimina el ruido de buscar manualmente y te entrega solo las oportunidades relevantes directamente en tu bandeja de entrada.

---

## ¿Qué hace este workflow?

Dos pipelines independientes corren en paralelo:

**Pipeline 1 — Remote OK / We Work Remotely / Freelancer.com**
Se ejecuta una vez al día a las 9:00 h. Consulta las tres plataformas, filtra las ofertas que coincidan con palabras clave de automatización e IA, elimina duplicados y envía un digest HTML por email.

**Pipeline 2 — Upwork (alertas por email)**
Escucha los emails de alerta de Upwork en tiempo real (polling cada 15 min). Extrae los enlaces de las ofertas contenidos en el HTML del email, elimina duplicados y envía un digest independiente.

Ambos pipelines comparten el mismo historial de URLs vistas (`seenUrls`), por lo que una oferta que apareció en Remote OK y luego llega por alerta de Upwork no se notifica dos veces.

---

## Arquitectura del workflow

```
PIPELINE 1 — Scheduled (9:00 h diarias)
─────────────────────────────────────────────────────────
Schedule Trigger
    ├── Remote OK API ──────► Filter Remote OK ──────┐
    ├── We Work Remotely RSS ► Filter WWR ────────────┼──► Merge ──► Dedup ──► Build HTML ──► Gmail
    └── Freelancer.com RSS ──► Filter Freelancer ────┘

PIPELINE 2 — Email Trigger (cada 15 min)
─────────────────────────────────────────────────────────
Gmail Trigger (sender: upwork.com)
    └──► Extract Upwork Jobs ──► Dedup ──► Build HTML ──► Gmail
```

---

## Palabras clave monitorizadas

| Plataforma | Keywords |
|---|---|
| Remote OK | `n8n`, `automation`, `ai agent`, `agentic`, `workflow`, `make.com`, `zapier`, `openai`, `llm`, `integration`, `rag` |
| We Work Remotely | `n8n`, `automation`, `ai agent`, `agentic`, `workflow`, `openai`, `llm`, `integration`, `rag`, `chatbot` |
| Freelancer.com | `n8n`, `automation`, `ai agent`, `agentic ai`, `workflow automation`, `openai`, `chatgpt integration`, `zapier`, `make.com`, `llm`, `ai chatbot`, `rest api integration`, `hubspot` |
| Upwork | Filtrado por plantilla del email de alerta (regex sobre HTML) |

---

## Nodos del workflow

| Nodo | Tipo | Función |
|---|---|---|
| Schedule Trigger | `scheduleTrigger` | Dispara el pipeline 1 a las 9:00 h |
| Remote OK - Fetch Jobs | `httpRequest` | Consulta la API pública de Remote OK |
| Filter Remote OK | `code` | Filtra por keywords, normaliza estructura |
| We Work Remotely - RSS | `rssFeedRead` | Lee el feed RSS de programación |
| Filter We Work Remotely | `code` | Filtra por keywords, normaliza estructura |
| Freelancer.com - RSS | `rssFeedRead` | Lee el feed RSS global de proyectos |
| Filter Freelancer.com | `code` | Filtro estricto por keywords (feed es global) |
| Merge Job Sources | `merge` | Combina las 3 fuentes en un solo stream (3 inputs) |
| Dedup New Items | `code` | Elimina URLs ya enviadas usando `$getWorkflowStaticData` |
| Build Digest HTML | `code` | Genera tabla HTML con todas las ofertas nuevas |
| Gmail - Send Job Digest | `gmail` | Envía el digest del pipeline 1 |
| Gmail Trigger - Alertas Upwork | `gmailTrigger` | Escucha emails de `upwork.com` |
| Extract Upwork Jobs | `code` | Extrae título + URL de los emails de alerta con regex |
| Dedup Upwork New | `code` | Misma lógica de deduplicación, historial compartido |
| Build Upwork Digest | `code` | Genera tabla HTML con ofertas de Upwork |
| Gmail - Send Upwork Digest | `gmail` | Envía el digest del pipeline 2 |

---

## Requisitos

- **n8n** v1.x con nodo `rssFeedRead` v1.1+ y `httpRequest` v4.2+
- **Cuenta Gmail conectada** vía OAuth2 en n8n (credencial `gmailOAuth2`)
- Acceso a internet desde el servidor n8n (Remote OK, WWR, Freelancer y Gmail)
- Alertas de Upwork configuradas en tu cuenta y enviadas a la cuenta Gmail conectada

---

## Configuración inicial

### 1. Importar el workflow
En tu instancia n8n: **Settings → Import workflow** → pega el JSON o sube el archivo.

### 2. Conectar Gmail OAuth2
Abre cualquier nodo de Gmail y selecciona (o crea) tu credencial OAuth2. La misma credencial se usa en los 4 nodos Gmail del workflow.

### 3. Verificar el email de destino
Busca el campo `sendTo` en los nodos **Gmail - Send Job Digest** y **Gmail - Send Upwork Digest** y confirma que el email es correcto:
```
nordinmm28@gmail.com
```

### 4. Configurar alertas de Upwork
En tu cuenta de Upwork, activa las alertas de búsqueda con las keywords relevantes y asegúrate de que se envíen a la misma cuenta Gmail conectada.

### 5. Activar el workflow
Cambia el toggle a **Active**. El pipeline 1 disparará a las 9:00 h del servidor; el pipeline 2 empezará a hacer polling inmediatamente.

---

## Deduplicación

El workflow usa `$getWorkflowStaticData('global')` para mantener un historial persistente de hasta **500 URLs** ya notificadas. Esto significa:

- Si una oferta aparece en varias fuentes el mismo día, solo se notifica una vez.
- El historial sobrevive entre ejecuciones sin necesidad de base de datos externa.
- Cuando se supera el límite de 500 entradas, se descartan las más antiguas automáticamente (`.slice(-500)`).

> ⚠️ Si reseteas el static data del workflow (o lo duplicas), el historial se borra y la próxima ejecución puede enviar ofertas antiguas.

---

## Personalización

**Cambiar la hora del trigger diario**
En el nodo `Schedule Trigger`, modifica `triggerAtHour` (valor `9` = 9:00 h del servidor).

**Añadir o quitar keywords**
Edita el array `keywords` en el nodo `Filter` correspondiente a cada fuente.

**Añadir una nueva fuente (RSS)**
1. Añade un nodo `rssFeedRead` con la URL del feed.
2. Conéctalo a un nodo `code` que filtre y normalice la estructura `{ source, title, company, url, date }`.
3. Conecta la salida al nodo `Merge Job Sources` (aumenta `numberInputs` a 4).

**Añadir Slack además de email**
Conecta la salida de `Dedup New Items` a un nodo `Slack` en paralelo al `Build Digest HTML`.

---

## Notas técnicas

- **Remote OK:** el primer elemento del array de la API es un aviso legal, no una oferta. El nodo `Filter Remote OK` lo descarta comprobando que el objeto tenga campo `position`.
- **Upwork regex:** el nodo `Extract Upwork Jobs` usa un regex sobre el HTML del email. Si Upwork cambia la plantilla de sus emails de alerta, el regex puede dejar de funcionar. En ese caso, inspecciona el campo `.html` del `Gmail Trigger` y ajusta el patrón.
- **Freelancer.com RSS:** el feed es global (todas las categorías), por lo que el filtro de keywords es el único criterio de selección. Se recomienda usar keywords específicas para reducir falsos positivos.

---

## Autor

**Nordin** — Freelance AI Automation & Workflow Developer  
📅 Reserva una sesión: [cal.com/nordin-automation](https://cal.com/nordin-automation)  
💻 GitHub: [github.com/nordinmm29-wq](https://github.com/nordinmm29-wq)
