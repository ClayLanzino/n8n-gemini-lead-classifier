# Clasificador y Enrutador Inteligente de Leads (n8n + Gemini API)

<img src="https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white" alt="n8n workflow" />
<img src="https://img.shields.io/badge/Google_Gemini-API-4285F4?logo=google&logoColor=white" alt="Google Gemini API" />
<img src="https://img.shields.io/badge/output-JSON_stricto-3C3C3C?logo=json&logoColor=white" alt="JSON estricto" />



Flujo de automatización diseñado para procesar solicitudes de clientes en lenguaje natural (formularios web o mensajes de WhatsApp), extraer entidades clave mediante **Google Gemini (`gemini-2.5-flash-lite`)** en formato JSON estricto y enrutar comercialmente cada oportunidad según reglas de negocio.

> El identificador del modelo es un parámetro de configuración: puedes cambiarlo por `gemini-flash-lite-latest` (alias que apunta siempre a la última versión Flash-Lite) o `gemini-2.5-flash` sin tocar el resto del flujo.

## Arquitectura del Flujo

![Ejecución del flujo en n8n](flujo-ejecucion-verde.png)

1. **Ingesta de Datos:** Dos puntos de entrada que producen el mismo payload (`nombre`, `telefono`, `mensaje`):
   * **Prueba manual:** `1. Iniciar Prueba` (Manual Trigger) → `2. Simular Mensaje Cliente` (Set con datos de ejemplo).
   * **Producción — Webhook:** `1B. Webhook Lead` (`POST /webhook/lead-reforma`) → `2B. Datos desde Webhook` (Set que normaliza el `body` recibido).
   Ambas ramas convergen en el nodo de análisis, por lo que el resto del flujo es idéntico.
2. **Extracción Estructurada con IA (HTTP Request -> Gemini API):** Prompt con `responseMimeType: "application/json"` para garantizar salidas deterministas sin texto adicional.
3. **Normalización (JavaScript Code Node):** Parseo del payload de Gemini, enriquecimiento con metadatos del cliente y marca de tiempo ISO.
4. **Regla de Negocio (IF Node):** Evaluación automática de viabilidad comercial (`presupuesto_estimado_eur >= 25000`).
5. **Enrutamiento CRM:**
   * **Ruta VIP (`VIP_INTEGRAL`):** Proyectos de reforma integral de alto valor asignados a atención prioritaria.
   * **Ruta Estándar (`ESTANDAR`):** Reformas parciales enviadas a cola comercial general.
6. **Persistencia en CRM (Google Sheets - Append):** Ambas rutas convergen en `7. Registrar Lead en CRM`, que añade una fila a la hoja `Leads` con todos los campos normalizados más el `estado_crm` asignado.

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
  "estado_crm": "VIP_INTEGRAL - Asignar a Arquitecto Senior"
}
```

## Cómo probarlo

### Prueba manual (1 clic)
1. Descarga el archivo `1. clasificador-leads-reformas-n8n-gemini.json` incluido en este repositorio.
2. Impórtalo en cualquier instancia de **n8n** (`Import from File` o pegando el contenido en el lienzo).
3. Configura una credencial tipo **Query Auth** (`Name: key`) con tu API Key de Google AI Studio en el nodo **3. Análisis con Gemini**.
4. Configura en el nodo **7. Registrar Lead en CRM** tu credencial de **Google Sheets** y sustituye `TU_SPREADSHEET_ID` por el ID de tu hoja (pestaña `Leads`) con estas columnas en la fila 1: `cliente`, `telefono`, `tipo_reforma`, `metros_cuadrados`, `presupuesto_estimado_eur`, `urgencia`, `resumen_tecnico`, `fecha_procesamiento`, `estado_crm`.
5. Haz clic en **Execute** para probar el enrutamiento con un solo clic.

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

3. La respuesta HTTP devuelve la salida del último nodo ejecutado (la fila registrada en CRM, con su `estado_crm` = `VIP_INTEGRAL` o `ESTANDAR`), porque el webhook está configurado con `responseMode: lastNode`.

> Sin activar el workflow también puedes lanzar el webhook en modo test usando la URL que muestra el nodo **1B. Webhook Lead** (`/webhook-test/lead-reforma`).
