# Plan de pruebas · Clasificador de leads

Ejecución **manual** (Manual Trigger). Cada caso se ejecuta de un clic: se edita el
campo `mensaje` del nodo **`2. Simular Mensaje Cliente`**, se pulsa **Execute workflow**
y se comprueba en qué nodo termina la ejecución.

> **Importante sobre la credencial:** al importar el workflow, el nodo
> `4. Análisis con Gemini` puede mostrar *Credential not found*. En ese caso abre el
> nodo y vuelve a seleccionar tu credencial **Query Auth**. La credencial debe tener
> un query parameter llamado `key` cuyo valor sea la API key de Google AI Studio.
>
> El nodo `4. Análisis con Gemini` apunta a **`gemini-3.5-flash-lite`**. Comprueba que la
> URL no dice `gemini-2.5-flash-lite`: los modelos 2.5 ya no se sirven a las API keys
> nuevas y la petición devuelve `404 - no longer available to new users`.
>
> El nodo `10. Registrar Lead en CRM` necesita credencial de **Google Sheets** y que
> sustituyas `TU_SPREADSHEET_ID` por el ID real de tu hoja. Si todavía no la tienes
> configurada, **desconecta temporalmente** ese nodo para que la ejecución no se
> detenga al final: todas las rutas (8A / 8B / 8C / 9) son observables antes de él.

---

## Caso 1 · Lead VIP (≥ 25.000 €)

**Entrada** — campo `mensaje` del nodo 2:

```
Hola!
Acabamos de comprar un piso en Madrid de unos 95 metros cuadrados y queremos tirarlo entero ("sí, todo") para hacerlo moderno: cocina abierta y dos baños.
Tenemos unos 45.000 euros de presupuesto y nos gustaría empezar en dos meses.
```

**Salida esperada** — el último nodo antes del CRM es **`8A. Ruta Lead VIP`**:

| Campo | Valor esperado |
|---|---|
| `presupuesto_estimado_eur` | `45000` (número, no string) |
| `tipo_reforma` | `Integral` |
| `metros_cuadrados` | `95` |
| `urgencia` | `Media` |
| `estado_crm` | `VIP_INTEGRAL - Asignar a Arquitecto Senior` |
| `accion_siguiente` | `Llamar en menos de 24h y agendar visita técnica` |

**Qué demuestra:** el caso que rompía la versión 1 (comillas dobles + saltos de línea
dentro del mensaje) ahora pasa de un clic. Es la prueba del bug #1 corregido, gracias
al nodo `3. Construir Petición Gemini`.

- [ ] Verificado

---

## Caso 2 · Lead Estándar (0 < presupuesto < 25.000 €)

**Entrada** — campo `mensaje` del nodo 2:

```
Hola, quiero reformar la cocina de mi piso en Getafe, son unos 12 metros cuadrados. Mi idea es cambiar muebles, encimera y electrodomésticos. Tengo un presupuesto de unos 12.000 euros y me gustaría hacerlo este verano.
```

**Salida esperada** — el último nodo antes del CRM es **`8B. Ruta Lead Estándar`**:

| Campo | Valor esperado |
|---|---|
| `presupuesto_estimado_eur` | `12000` |
| `tipo_reforma` | `Cocina` |
| `metros_cuadrados` | `12` |
| `urgencia` | `Alta` o `Media` (el cliente habla del verano; ambos son aceptables) |
| `estado_crm` | `ESTANDAR - Cola de atención comercial` |
| `accion_siguiente` | `Enviar propuesta comercial en 48h` |

**Qué demuestra:** el nodo `6. ¿Presupuesto >= 25k€?` sale por la rama **false** y el
nodo `7. ¿Presupuesto informado?` sale por la rama **true**. También prueba que
`"12.000 euros"` se convierte en el número `12000` (coerción de tipos, bug #3).

- [ ] Verificado

---

## Caso 3 · Calificación humana (presupuesto no mencionado)

**Entrada** — campo `mensaje` del nodo 2:

```
Hola, queremos reformar el baño del piso. Todavía no tenemos claro cuánto puede costar, nos gustaría que nos orientarais. Podemos hablar por teléfono cuando os venga bien.
```

**Salida esperada** — el último nodo antes del CRM es **`8C. Ruta Calificación Humana`**:

| Campo | Valor esperado |
|---|---|
| `presupuesto_estimado_eur` | `0` |
| `tipo_reforma` | `Bano` |
| `urgencia` | `Baja` |
| `estado_crm` | `CALIFICACION_HUMANA - Sin presupuesto declarado` |
| `accion_siguiente` | `Llamar al cliente para confirmar presupuesto y metros antes de asignar comercial` |

**Qué demuestra:** la tercera rama. Un «quiero reformar» sin presupuesto es el lead
potencialmente más valioso y no debe caer en la cola general. El nodo 5 fuerza `0`
también cuando el modelo devuelve `null`, así que la rama es robusta.

- [ ] Verificado

---

## Caso 4 · Ruta de error (fallo controlado)

**Cómo provocarlo:** abre el nodo `4. Análisis con Gemini` y cambia temporalmente la URL
del modelo por una que no exista (por ejemplo `.../models/modelo-inexistente:generateContent`),
o vacía la API key de la credencial.

**Salida esperada** — la ejecución **no se rompe**; termina en **`9. Ruta Error`**:

| Campo | Valor esperado |
|---|---|
| `estado_crm` | `ERROR - Requiere revisión manual` |
| `accion_siguiente` | `Revisar la ejecución en n8n y reintentar el análisis` |
| `cliente` / `telefono` | Los del lead, recuperados del punto de entrada |
| `resumen_tecnico` | Empieza por `Error en el análisis automático:` |

**Qué demuestra:** el nodo 4 reintenta 3 veces y, al agotar los intentos, desvía el
fallo a la rama de error en lugar de perder el lead. Lo mismo ocurre si Gemini responde
con texto que no es JSON (el nodo 5 tiene `continueErrorOutput`). **Acuérdate de
restaurar la URL buena al terminar.**

- [ ] Verificado

---

## Caso 5 · Entrada por Webhook

Con el workflow **activo**:

```bash
curl -X POST https://<tu-instancia>/webhook/lead-reforma \
  -H "Content-Type: application/json" \
  -d '{
    "nombre": "Marta Gómez",
    "telefono": "+34 600 123 456",
    "mensaje": "Tenemos un piso de 95 m2 en Madrid, queremos reforma integral, presupuesto 45.000 euros."
  }'
```

**Salida esperada:** misma clasificación que el Caso 1 (`VIP_INTEGRAL`) y respuesta HTTP
con la fila registrada en el CRM.

- [ ] Verificado

---

## Problemas frecuentes al ejecutar en n8n

| Síntoma en el canvas | Causa | Cómo se arregla |
|---|---|---|
| Un nodo se ve **gris, con las líneas discontinuas** y la etiqueta `(Deactivated)` | El nodo está **desactivado**: n8n lo salta y pasa los datos tal cual al siguiente. El flujo "funciona" pero el nodo no se ejecuta (p. ej. si es el 4, el nodo 5 recibe la petición en vez de la respuesta de Gemini y todo cae en `9. Ruta Error`) | Clic derecho sobre el nodo → **Activate node** (o selecciónalo y pulsa `D`). Las líneas vuelven a ser continuas |
| Al pulsar **Execute workflow** sale *Waiting for you to call the Test URL* | El workflow tiene **dos disparadores** (manual + webhook) y el botón grande espera al webhook | Pasa el ratón por encima de `1. Iniciar Prueba` y pulsa el **▶** que aparece (o desactiva `1B. Webhook Lead` mientras haces las pruebas manuales) |
| Solo se ejecuta `1. Iniciar Prueba` (✓ y `1 item`) y nada más | Se ha pulsado **▶ sobre un nodo intermedio**: eso ejecuta solo ese paso | Pulsa el **▶ sobre el último nodo** (`10. Registrar Lead en CRM`) para lanzar toda la cadena hasta él |
| El panel izquierdo muestra *The execution failed…* con opciones *Allow once / Deny* | Es el **AI Assistant** de n8n proponiendo cambios al workflow, no una ejecución | Pulsa **Deny** y borra esas conversaciones (clic derecho → Delete): sus "arreglos" rompen el nodo 4 y el 10 |
| El nodo 4 acaba en su rama **Error** y el nodo 5 no llega a ejecutarse, sin mensaje claro | En **Specify Body** quedó `Using Fields Below` con la expresión metida como *Name* de un campo y el *Value* vacío. A Gemini le llega `{"={{ JSON.stringify($json.apiBody) }}":""}` → `400 Bad Request` | Abre el nodo 4 → **Specify Body → `Using JSON`** → pega `={{ JSON.stringify($json.apiBody) }}` en el campo **JSON** (desaparecen los *Body Parameters*). El JSON del repo ya lo trae así (`specifyBody: json` + `jsonBody`) |
| Error `API key not valid` / `400` en el nodo 4 con el cuerpo bien puesto | El interruptor **Send Query Parameters** está activado y añade un `key` vacío que pisa el de la credencial | Desactiva **Send Query Parameters**: la credencial *Query Auth* ya añade `key` por su cuenta. El JSON del repo no lo lleva activado |
| La ejecución se va a **`9. Ruta Error`** (cable verde hacia abajo) y `6`, `7`, `8A`, `8B`, `8C` quedan grises | Falló el nodo 4 (HTTP) **o** el nodo 5 (parseo). El motivo exacto lo escribe el propio nodo 9 en la columna `resumen_tecnico` | Abre `9. Ruta Error` → panel **Output** → lee `resumen_tecnico` (o mira la última fila de la hoja). Ahí pone `Error en el análisis automático: <motivo>`: si es `Request failed with status code 400/403` el fallo está en el nodo 4 (credencial o cuerpo); si es `Gemini no devolvió candidatos` mira `promptFeedback.blockReason`; si es `no es JSON válido`, la respuesta vino con texto extra (el nodo 5 ya descarta las partes `thought` que Gemini puede anteponer al texto) |
| `resumen_tecnico` = `Error en el análisis automático: 404 - This model models/gemini-2.5-flash-lite is no longer available to new users` | Google ha dejado de servir los modelos **2.5** a las claves nuevas (solo las cuentas que ya los usaban). El fallo **no** es de la credencial ni del cuerpo | En la URL del nodo 4 sustituye `gemini-2.5-flash-lite` por **`gemini-3.5-flash-lite`** (es el modelo que usa el JSON del repo). Si cambias de modelo, no envíes `temperature`: 3.5 Flash-Lite ignora los valores personalizados |
| La celda `telefono` de la hoja muestra `#ERROR!` y el resto de la fila sale como `Marta GÃ³mez`, `anÃ¡lisis`… | 1) Con el modo de entrada por defecto (`USER_ENTERED`), Google Sheets interpreta `+34 600 123 456` como una fórmula. 2) Si además ves `Ã³`, el JSON se pegó en n8n con la codificación equivocada (UTF-8 leído como Latin-1) | 1) Nodo 10 → **Options** (abajo del todo, hay que hacer *scroll* dentro de *Parameters*) → botón **Add option** → **Cell Format** → **`Let n8n format`** (valor `RAW`; ya viene en el JSON del repo). Ojo: en el nodo Google Sheets v4.x el campo se llama **Cell Format**, no *Value Input Mode* (ese es del nodo antiguo y esta versión lo ignora). 2) Reimporta el workflow con **Import from File…** desde el archivo, no copiando y pegando el texto |
| `Problem in node '10. Registrar Lead en CRM': At least one value has to be added under 'Values to Send'` | El **Mapping** del nodo 10 quedó vacío (se borra al refrescar la hoja o si lo toca el asistente) | Vuelve a mapear los 10 campos (tabla de abajo) o reimporta el JSON del repo (receta de abajo) |

> Antes de dar un caso por válido, comprueba que **todos** los nodos del camino son verdes
> y que ninguno tiene el triángulo ⚠️ ni la etiqueta `(Deactivated)`.

### Valores que debe tener el nodo 10 (`Define Below`)

| Columna | Valor |
|---|---|
| `cliente` | `={{ $json.cliente }}` |
| `telefono` | `={{ $json.telefono }}` |
| `tipo_reforma` | `={{ $json.tipo_reforma }}` |
| `metros_cuadrados` | `={{ $json.metros_cuadrados }}` |
| `presupuesto_estimado_eur` | `={{ $json.presupuesto_estimado_eur }}` |
| `urgencia` | `={{ $json.urgencia }}` |
| `resumen_tecnico` | `={{ $json.resumen_tecnico }}` |
| `fecha_procesamiento` | `={{ $json.fecha_procesamiento }}` |
| `estado_crm` | `={{ $json.estado_crm }}` |
| `accion_siguiente` | `={{ $json.accion_siguiente }}` |

No uses **Map Automatically**: el nodo `9. Ruta Error` añade el campo `mensaje_original`,
que no existe como columna en la hoja, y la escritura fallaría.

### Volver a empezar desde el JSON del repo (1 min, lo más fiable)

Si el asistente ha dejado varios nodos tocados, es más rápido reimportar que reparar a mano:

1. En n8n: menú `⋯` del workflow → **Import from File…** (o copia el contenido de
   `workflows/lead-classifier-manual.json` y pégalo con `Ctrl+V` sobre un canvas vacío).
2. Nodo `4. Análisis con Gemini` → **Credential** → selecciona tu **Query Auth account**
   (si el ID coincide se enlaza sola; si no, elígela del desplegable).
3. Nodo `10. Registrar Lead en CRM` → credencial de **Google Sheets** → **Document: By URL**
   → pega la URL de la hoja → **Sheet: `Leads`** → ⟳ en *Mapping*.
4. Borra el workflow viejo para no confundirte con las ejecuciones.

## Cómo capturar la evidencia

Por cada caso, guarda en `docs/evidence/`:

1. La captura del canvas con el camino en verde hasta el nodo final.
2. El output del nodo final: selecciónalo → panel **Output** → *Copy to clipboard* →
   pega en `docs/evidence/caso-N-<rama>.json`.
3. El JSON de la ejecución completa: panel **Logs** → clic en la ejecución → `⋮` →
   **Download**.

## Registro

| Fecha | Caso | Rama alcanzada | Resultado |
|---|---|---|---|
| | 1 · 45 k€ | 8A. Ruta Lead VIP | |
| | 2 · 12 k€ | 8B. Ruta Lead Estándar | |
| | 3 · sin presupuesto | 8C. Ruta Calificación Humana | |
| | 4 · fallo de API | 9. Ruta Error | |
| | 5 · webhook | 8A. Ruta Lead VIP | |
