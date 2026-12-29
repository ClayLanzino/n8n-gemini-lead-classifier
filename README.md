# Clasificador y Enrutador Inteligente de Leads (n8n + Gemini API)
![Repo Views](https://komarev.com/ghpvc/?username=ClayLanzino-jde-modern&color=052FAD&style=for-the-badge&label=REPO+VIEWS)

<img src="https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white" alt="n8n workflow" />
<img src="https://img.shields.io/badge/Google_Gemini-API-4285F4?logo=google&logoColor=white" alt="Google Gemini API" />
<img src="https://img.shields.io/badge/output-JSON_stricto-3C3C3C?logo=json&logoColor=white" alt="JSON estricto" />



Flujo de automatización diseñado para procesar solicitudes de clientes en lenguaje natural (formularios web o mensajes de WhatsApp), extraer entidades clave mediante **Google Gemini (`gemini-3.5-flash-lite`)** en formato JSON estricto y enrutar comercialmente cada oportunidad según reglas de negocio.

> El identificador del modelo es un parámetro de configuración: está en la URL del nodo `4. Análisis con Gemini` (`.../models/<modelo>:generateContent`) y puedes cambiarlo sin tocar el resto del flujo.
>
> ⚠️ **No vuelvas a `gemini-2.5-flash-lite`.** Google limita los modelos 2.5 a las cuentas que ya los usaban: con una API key nueva la petición devuelve `404 - This model models/gemini-2.5-flash-lite is no longer available to new users`. El sustituto oficial es `gemini-3.5-flash-lite`. Ese modelo ignora los valores personalizados de `temperature`/`topK`/`topP`, por eso el body ya no los envía.

## Arquitectura del Flujo

![Ejecución del flujo en n8n](flujo-ejecucion-verde.png)

1. **Ingesta de Datos:** Dos puntos de entrada que producen el mismo payload (`nombre`, `telefono`, `mensaje`):
   * **Prueba manual:** `1. Iniciar Prueba` (Manual Trigger) → `2. Simular Mensaje Cliente` (Set con datos de ejemplo).
   * **Producción — Webhook:** `1B. Webhook Lead` (`POST /webhook/lead-reforma`) → `2B. Datos desde Webhook` (Set que normaliza el `body` recibido).
   Ambas ramas convergen en el nodo de análisis, por lo que el resto del flujo es idéntico.
2. **Construcción de la petición (Code Node):** El prompt y el body se arman como objeto JS y se serializan con `JSON.stringify`, de modo que el mensaje del cliente puede contener comillas, saltos de línea o emojis sin romper el JSON enviado a la API.
3. **Extracción Estructurada con IA (HTTP Request -> Gemini API):** Prompt con `responseMimeType: "application/json"` para garantizar salidas deterministas sin texto adicional. Con **3 reintentos** y salida de error (`continueErrorOutput`) para no perder el lead si la API falla.
4. **Normalización defensiva (JavaScript Code Node):** Parsea el payload de Gemini, valida `finishReason`, elimina bloques markdown, normaliza acentos, fuerza tipos numéricos (`"45.000 €"` → `45000`, `null` → `0`) y enriquece con metadatos del cliente y marca de tiempo ISO.
5. **Reglas de Negocio (IF Nodes):** Evaluación automática en cascada:
   * `6. ¿Presupuesto >= 25k€?` → `presupuesto_estimado_eur >= 25000`
   * `7. ¿Presupuesto informado?` → `presupuesto_estimado_eur > 0`
6. **Enrutamiento CRM (4 ramas):**
   * **8A · Ruta VIP (`VIP_INTEGRAL`):** Proyectos de alto valor asignados a atención prioritaria (visita técnica en menos de 24h).
   * **8B · Ruta Estándar (`ESTANDAR`):** Reformas parciales enviadas a cola comercial general (propuesta en 48h).
   * **8C · Ruta Calificación Humana (`CALIFICACION_HUMANA`):** Leads sin presupuesto declarado; los llama un comercial antes de asignarlos.
   * **9 · Ruta Error (`ERROR`):** Fallo de la API o respuesta no parseable. El lead se registra igualmente para revisión manual, con el motivo en `resumen_tecnico`.
7. **Persistencia en CRM (Google Sheets - Append):** Las 4 ramas convergen en `10. Registrar Lead en CRM`, que añade una fila a la hoja `Leads` con todos los campos normalizados, el `estado_crm` y la `accion_siguiente`.

## Ejemplo de Salida Estructurada

```json
{
  "cliente": "Marta Gómez",
  "telefono": "+34 600 123 456",
  "tipo_reforma": "Integral",
  "metros_cuadrados": 95,
  "presupuesto_estimado_eur": 45000,
  "urgencia": "Alta",
  "resumen_tecnico": "Reforma integral piso 95m2, cocina abierta y dos baños.",
  "fecha_procesamiento": "2026-12-26T02:06:00.000Z",
  "estado_crm": "VIP_INTEGRAL - Asignar a Arquitecto Senior",
  "accion_siguiente": "Llamar en menos de 24h y agendar visita técnica"
}
```

## Cómo probarlo

### Prueba manual (1 clic)
1. Descarga el archivo `workflows/lead-classifier-manual.json` incluido en este repositorio.
2. Impórtalo en cualquier instancia de **n8n** (`Import from File` o pegando el contenido en el lienzo).
3. Configura una credencial tipo **Query Auth** (`Name: key`) con tu API Key de Google AI Studio en el nodo **4. Análisis con Gemini**.
4. Configura en el nodo **10. Registrar Lead en CRM** tu credencial de **Google Sheets** y sustituye `TU_SPREADSHEET_ID` por el ID de tu hoja (pestaña `Leads`) con estas columnas en la fila 1: `cliente`, `telefono`, `tipo_reforma`, `metros_cuadrados`, `presupuesto_estimado_eur`, `urgencia`, `resumen_tecnico`, `fecha_procesamiento`, `estado_crm`, `accion_siguiente`.
5. Haz clic en **Execute** para probar el enrutamiento con un solo clic.

#### Preparar la hoja `Leads` (paso 4)

1. Crea una hoja de cálculo nueva en Google Sheets y renombra la primera pestaña a **`Leads`** (el nodo 10 apunta a ese nombre; si la pestaña se llama distinto, `Could not find sheet`).
2. Selecciona la celda **A1** y pega esta línea (está separada por tabuladores, así que rellena las 10 columnas de una sola vez):

```text
cliente	telefono	tipo_reforma	metros_cuadrados	presupuesto_estimado_eur	urgencia	resumen_tecnico	fecha_procesamiento	estado_crm	accion_siguiente
```

3. Copia el **ID de la hoja** de su URL —el tramo entre `/d/` y `/edit`— y pégalo en el campo *Document ID* del nodo 10 en lugar de `TU_SPREADSHEET_ID`:

```text
https://docs.google.com/spreadsheets/d/1AbC...XYZ/edit   →   1AbC...XYZ
```

> El nodo usa *Mapping Mode = Define Below*: los nombres de la fila 1 deben coincidir **exactamente** (minúsculas y sin acentos) con los del mapeo. Si falta una columna, el nodo falla con `Column ... not found`.
>
> El nodo escribe con **Options → Cell Format → `Let n8n format`** (`cellFormat: RAW`, ya viene así en el JSON). Sin eso, Google Sheets interpreta el teléfono `+34 600 123 456` como si fuera una fórmula y la celda muestra `#ERROR!`.

Los 5 casos de prueba (VIP, Estándar, Calificación humana, ruta de error y webhook) están detallados en [`docs/plan-de-pruebas.md`](docs/plan-de-pruebas.md).

### Prueba con Webhook (entrada real)
1. Activa el workflow (**Active**): el webhook queda publicado en `POST https://<tu-instancia>/webhook/lead-reforma`.
2. Envía el payload del cliente:

```bash
curl -X POST https://<tu-instancia>/webhook/lead-reforma \
  -H "Content-Type: application/json" \
  -d '{
    "nombre": "Marta Gómez",
    "telefono": "+34 600 123 456",
    "mensaje": "Tenemos un piso de 95 m2 en Madrid, queremos reforma integral, presupuesto 45.000 euros."
  }'
```

3. La respuesta HTTP devuelve la salida del último nodo ejecutado (la fila registrada en CRM, con su `estado_crm` = `VIP_INTEGRAL`, `ESTANDAR`, `CALIFICACION_HUMANA` o `ERROR`), porque el webhook está configurado con `responseMode: lastNode`.

> Sin activar el workflow también puedes lanzar el webhook en modo test usando la URL que muestra el nodo **1B. Webhook Lead** (`/webhook-test/lead-reforma`).

## Estructura del repositorio

```
.
├── workflows/
│   └── lead-classifier-manual.json   # workflow de n8n (importable)
├── docs/
│   └── plan-de-pruebas.md            # 5 casos de prueba y registro de evidencias
├── flujo-ejecucion-verde.png          # captura de una ejecución en verde
└── README.md
```
