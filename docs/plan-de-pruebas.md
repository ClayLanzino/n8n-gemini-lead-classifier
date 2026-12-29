# Plan de pruebas · Clasificador de leads

Ejecución **manual** (Manual Trigger). Cada caso se ejecuta de un clic: se edita el
campo `mensaje` del nodo **`2. Simular Mensaje Cliente`**, se pulsa **Execute workflow**
y se comprueba en qué nodo termina la ejecución.

> **Importante sobre la credencial:** al importar el workflow, el nodo
> `4. Análisis con Gemini` puede mostrar *Credential not found*. En ese caso abre el
> nodo y vuelve a seleccionar tu credencial **Query Auth**. La credencial debe tener
> un query parameter llamado `key` cuyo valor sea la API key de Google AI Studio.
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
