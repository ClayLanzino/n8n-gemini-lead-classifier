# Clasificador y Enrutador Inteligente de Leads (n8n + Gemini API)

<img src="https://komarev.com/ghpvc/?username=ClayLanzino-n8n-gemini-lead-classifier" alt=" Visitas al repositorio" />



Flujo de automatización diseñado para procesar solicitudes de clientes en lenguaje natural (formularios web o mensajes de WhatsApp), extraer entidades clave mediante **Google Gemini (`gemini-3.5-flash-lite`)** en formato JSON estricto y enrutar comercialmente cada oportunidad según reglas de negocio.

## Arquitectura del Flujo

![Ejecución del flujo en n8n](flujo-ejecucion-verde.png)

1. **Ingesta de Datos:** Recepción del mensaje desordenado del cliente (`nombre`, `telefono`, `mensaje`).
2. **Extracción Estructurada con IA (HTTP Request -> Gemini API):** Prompt con `responseMimeType: "application/json"` para garantizar salidas deterministas sin texto adicional.
3. **Normalización (JavaScript Code Node):** Parseo del payload de Gemini, enriquecimiento con metadatos del cliente y marca de tiempo ISO.
4. **Regla de Negocio (IF Node):** Evaluación automática de viabilidad comercial (`presupuesto_estimado_eur >= 25000`).
5. **Enrutamiento CRM:**
   * **Ruta VIP (`VIP_INTEGRAL`):** Proyectos de reforma integral de alto valor asignados a atención prioritaria.
   * **Ruta Estándar (`ESTANDAR`):** Reformas parciales enviadas a cola comercial general.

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
1. Descarga el archivo `1. clasificador-leads-reformas-n8n-gemini.json` incluido en este repositorio.
2. Impórtalo en cualquier instancia de **n8n** (`Import from File` o pegando el contenido en el lienzo).
3. Configura una credencial tipo **Query Auth** (`Name: key`) con tu API Key de Google AI Studio en el nodo **3. Análisis con Gemini**.
4. Haz clic en **Execute** para probar el enrutamiento con un solo clic.
