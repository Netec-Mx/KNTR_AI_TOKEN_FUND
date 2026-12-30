---
course_id: kntraitokenfund
lab_id: l008
tracking: true
position: 8
layout: lab
title: "Demostración 8. Crear un tablero de consumo y reglas básicas de showback y alertas"
permalink: /lab8/lab8/
duration: "75 minutos"
slug: lab8
lab_number: 8
prev: /lab7/lab7/
next: /lab9/lab9/
---

**Módulo 4. Eficiencia y gobernanza del consumo de IA**

## Objetivo de la demostración:

Al finalizar la demostración, serás capaz de:

- Calcular el costo de cada registro de consumo a partir de tokens y tarifas.
- Construir un tablero con tabla dinámica y gráfico por área, caso de uso y día.
- Asignar el gasto a cada área (showback) y compararlo con su presupuesto.
- Definir reglas de alerta por presupuesto y por anomalía diaria.

**Descripción:** FinOps de AURA recibe del gateway de IA un registro diario de consumo por área. Hasta ahora el gasto de IA se pagaba de forma centralizada y ninguna área veía cuánto consumía. En esta demostración construirás el tablero de noviembre de 2026, mostrarás a cada área su gasto (showback) frente a su presupuesto y definirás reglas de alerta. El registro sigue la lógica de FOCUS 1.5, la especificación de datos de facturación de la FinOps Foundation ratificada en diciembre de 2026, que agrega propiedades de modelo, dirección de tokens (entrada o salida) y caché.

## Objetivo Visual

Actividades de la demostración y su duración:

```mermaid
flowchart TD
    I(["Inicio"])
    I --> T1["Tarea 1<br/>Calcular el costo de cada registro<br/>⏱️ 10 min"]
    T1 --> T2["Tarea 2<br/>Construir el tablero de consumo<br/>⏱️ 20 min"]
    T2 --> T3["Tarea 3<br/>Calcular el showback por área<br/>⏱️ 15 min"]
    T3 --> T4["Tarea 4<br/>Definir alertas de presupuesto y de anomalía<br/>⏱️ 20 min"]
    T4 --> T5["Tarea 5<br/>Documentar las reglas de showback y alertas<br/>⏱️ 10 min"]
    T5 --> F(["Tablero con showback, presupuestos y alertas"])
    classDef t fill:#e8f0fe,stroke:#1f4e79,color:#1f2a44
    classDef f fill:#fff4ce,stroke:#b08900,color:#1f2a44
    class T1,T2,T3,T4,T5 t
    class F f
```

## Duración aproximada:

- 75 minutos.

## Tabla de ayuda:

Utiliza esta información durante la demostración.

| Dato | Valor |
|---|---|
| Caso del curso | Grupo AURA (empresa ficticia de servicios financieros) con tres casos de IA: AURA Atiende, AURA Resume y AURA Consulta |
| Archivo de trabajo | `Demo08_Tablero_Consumo.xlsx`, hoja `Registro` con 150 filas (30 días × 5 áreas) |
| Costo de un registro | (Tokens de entrada × tarifa de entrada + tokens de salida × tarifa de salida) / 1 000 000 |
| Showback | Mostrar a cada área su gasto sin cobrarlo; chargeback es cobrarlo en su presupuesto |
| Alerta de presupuesto | Advertencia desde 80 % consumido; Crítico desde 100 % |
| Alerta de anomalía | Día con costo mayor que 2 veces el promedio diario del área |
| Comprobación rápida | Gasto total de noviembre: USD 1,189.98 |

## Entorno de laboratorio

| Elemento | Detalle |
|---|---|
| Herramienta | Microsoft Excel para Microsoft 365 o Excel 2021 en español. Alternativa: Excel para la web o Google Sheets. |
| Separador de argumentos | Coma (`,`), como en la configuración regional de México. Si tu Excel usa punto y coma (`;`), sustituye cada coma de las fórmulas. |
| Nombres de funciones | Las fórmulas usan los nombres en español. En Excel en inglés: `BUSCARV`=`VLOOKUP`, `SUMA`=`SUM`, `SI`=`IF`, `SUMAR.SI`=`SUMIF`, `CONTAR.SI.CONJUNTO`=`COUNTIFS`, `SUMAPRODUCTO`=`SUMPRODUCT`, `FALSO`=`FALSE`. |
| Datos | Empresa, proveedores, modelos y tarifas ficticios y de ejemplo. No se contratan servicios de IA ni se usan claves de API. |
| Celdas de trabajo | Las celdas con fondo amarillo del libro son las que completas. No cambies los nombres de las hojas, porque las fórmulas los usan. |

## Recursos

- [Demo08_Tablero_Consumo.xlsx]({{ '/Capitulo04/recursos/Demo08_Tablero_Consumo.xlsx' | relative_url }}): tarifas, registro diario de consumo y presupuestos por área.

## Instrucciones

## Tarea 1. Calcular el costo de cada registro (10 min)

**Objetivo:** Completar la columna H (Costo) de las 150 filas de `Registro` y convertirla en tabla.

**Por qué:** El gateway registra tokens, no dinero; el costo se calcula con la tarifa vigente del modelo.


{% assign tracking_task_id = "t001" %}

- {% include step_label.html id="s001" %} Descargar y abrir [Demo08_Tablero_Consumo.xlsx]({{ '/Capitulo04/recursos/Demo08_Tablero_Consumo.xlsx' | relative_url }}).

- {% include step_label.html id="s002" %} En la hoja `Registro`, escribir las siguientes fórmulas:

```text
H2  =(F2*BUSCARV(D2,Tarifas!$A$2:$E$5,3,FALSO)+G2*BUSCARV(D2,Tarifas!$A$2:$E$5,5,FALSO))/1000000
```

- **Copiar:** hacer doble clic en el controlador de relleno de H2 para copiar hasta H151.

- {% include step_label.html id="s003" %} Seleccionar una celda de los datos y pulsar **Ctrl+T** para convertir el rango en tabla; confirmar **La tabla tiene encabezados**.

- **Comprobar:** la suma de la columna H es USD 1,189.98.

**Al terminar esta tarea debes tener:**

- ✔ Costo calculado en las 150 filas.
- ✔ Datos convertidos en tabla.

---

## Tarea 2. Construir el tablero de consumo (20 min)

**Objetivo:** Crear una hoja `Tablero` con dos tablas dinámicas y un gráfico de costo diario por área.

**Por qué:** Un tablero responde en segundos quién consume, en qué caso de uso y cuándo; es la base de la visibilidad FinOps.


{% assign tracking_task_id = "t002" %}

- {% include step_label.html id="s004" %} Con una celda de la tabla seleccionada, elegir **Insertar > Tabla dinámica > Nueva hoja de cálculo** y renombrar la hoja como `Tablero`.

- **Campos:** Filas = Área; Columnas = Caso de uso; Valores = Suma de Costo (USD).

- {% include step_label.html id="s005" %} Insertar una segunda tabla dinámica en la misma hoja (celda H3) con Filas = Fecha, Columnas = Área y Valores = Suma de Costo (USD).

- **Si Excel agrupa las fechas por mes:** hacer clic derecho en una fecha > **Desagrupar**.

- {% include step_label.html id="s006" %} Con la segunda tabla seleccionada, elegir **Insertar > Gráfico de líneas**.

- **Qué verás:** un pico en la línea de Ventas el 18/11/2026, el día de mayor gasto (USD 62.14 en total).

- {% include step_label.html id="s007" %} Insertar una **Segmentación de datos** por Modelo (**Analizar tabla dinámica > Insertar segmentación de datos**).

**Al terminar esta tarea debes tener:**

- ✔ Tabla por área y caso de uso.
- ✔ Gráfico diario con el pico visible.
- ✔ Segmentación por modelo.

---

## Tarea 3. Calcular el showback por área (15 min)

**Objetivo:** Completar las columnas C, D y F de la hoja `Presupuestos`.

**Por qué:** El showback hace visible el gasto a quien lo genera; es el primer paso para que cada área gestione su consumo.


{% assign tracking_task_id = "t003" %}

- {% include step_label.html id="s008" %} En la hoja `Presupuestos`, escribir las siguientes fórmulas:

```text
C2  =SUMAR.SI(Registro!$B$2:$B$151,A2,Registro!$H$2:$H$151)
D2  =C2/B2
F2  =C2/30
```

- **Copiar:** copiar C2, D2 y F2 hasta la fila 6.

- {% include step_label.html id="s009" %} En la fila 7 (Total):

```text
C7  =SUMA(C2:C6)
D7  =C7/B7
```

- {% include step_label.html id="s010" %} Comprobar: Atención a clientes USD 603.12, Ventas USD 79.26.

- **Qué verás:** Atención a clientes concentra el 50.7 % del gasto.

**Al terminar esta tarea debes tener:**

- ✔ Gasto y % consumido de las cinco áreas.

---

## Tarea 4. Definir alertas de presupuesto y de anomalía (20 min)

**Objetivo:** Completar las columnas E y G de `Presupuestos` y aplicar formato condicional.

**Por qué:** Una alerta temprana permite actuar antes del cierre del mes; la anomalía detecta errores como un agente en bucle.


{% assign tracking_task_id = "t004" %}

- {% include step_label.html id="s011" %} En la hoja `Presupuestos`, escribir las siguientes fórmulas:

```text
E2  =SI(D2>=1,"Crítico",SI(D2>=0.8,"Advertencia","Normal"))
G2  =CONTAR.SI.CONJUNTO(Registro!$B$2:$B$151,A2,Registro!$H$2:$H$151,">"&2*F2)
```

- **Copiar:** copiar E2 y G2 hasta la fila 6.

- {% include step_label.html id="s012" %} Seleccionar D2:D6 y aplicar **Inicio > Formato condicional > Conjuntos de iconos > Semáforo**; después, en **Administrar reglas**, ajustar verde por debajo de 0.8, amarillo de 0.8 a 1 y rojo desde 1.

- **Qué verás:** Ventas en rojo (105.7 %), Legal en amarillo (85.3 %) y las demás áreas en verde.

- {% include step_label.html id="s013" %} En la hoja `Registro`, seleccionar H2:H151 y crear la regla **Formato condicional > Nueva regla > Utilice una fórmula** con la fórmula siguiente y relleno rojo:


```text
Regla  =$H2>2*SUMAR.SI($B$2:$B$151,$B2,$H$2:$H$151)/30
```

- **Qué verás:** una sola fila resaltada: Ventas, 18/11/2026, USD 17.36. El registro muestra 6 veces las solicitudes habituales, coherente con un agente en bucle.

**Al terminar esta tarea debes tener:**

- ✔ Estado de presupuesto por área.
- ✔ Anomalía de Ventas detectada.

---

## Tarea 5. Documentar las reglas de showback y alertas (10 min)

**Objetivo:** Escribir en una hoja `Reglas` las reglas acordadas y las acciones de cada alerta.

**Por qué:** Las reglas deben estar escritas, con responsable y acción, para que el tablero se use igual cada mes.


{% assign tracking_task_id = "t005" %}

- {% include step_label.html id="s014" %} Crear la hoja `Reglas` con las columnas `Regla`, `Condición`, `Acción`, `Responsable` y documentar al menos cuatro reglas.

- **Ejemplo:** *Advertencia de presupuesto: % consumido ≥ 80 % antes del día 20; acción: revisar con el dueño del caso; responsable: FinOps.*

- {% include step_label.html id="s015" %} Guardar como `Demo08_Tablero_Consumo_[INICIALES].xlsx`.

**Al terminar esta tarea debes tener:**

- ✔ Cuatro reglas documentadas.
- ✔ Libro guardado.

---

### Resultado esperado

Valores esperados de la hoja `Presupuestos` (noviembre de 2026):

| Área | Presupuesto | Gasto | % consumido | Estado | Promedio diario | Días con anomalía |
|---|---|---|---|---|---|---|
| Atención a clientes | USD 800.00 | USD 603.12 | 75.4 % | Normal | USD 20.10 | 0 |
| Legal | USD 480.00 | USD 409.44 | 85.3 % | Advertencia | USD 13.65 | 0 |
| Ventas | USD 75.00 | USD 79.26 | 105.7 % | Crítico | USD 2.64 | 1 |
| Operaciones | USD 80.00 | USD 57.12 | 71.4 % | Normal | USD 1.90 | 0 |
| Recursos Humanos | USD 55.00 | USD 41.04 | 74.6 % | Normal | USD 1.37 | 0 |
| **Total** | USD 1,490.00 | **USD 1,189.98** | 79.9 % |  |  | 1 |

Gasto por caso de uso: UC1 USD 603.12, UC2 USD 409.44, UC3 USD 177.41. Anomalía: Ventas el 18/11/2026 con USD 17.36, frente a un promedio diario de USD 2.64.

**Entregable:** Libro `Demo08_Tablero_Consumo_[INICIALES].xlsx` con el tablero, el showback por área, las alertas y la hoja de reglas.

## Resumen

- El registro de consumo en tokens se convierte en costo con la tarifa vigente de cada modelo.
- El tablero debe responder quién consume, en qué caso de uso, con qué modelo y cuándo.
- El showback asigna el gasto a cada área sin cobrarlo; es la base para presupuestos y, después, para chargeback.
- Las alertas combinan umbrales de presupuesto con detección de anomalías diarias.

## Solución de problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| La suma del costo no coincide | Faltan filas en la columna H | Copiar la fórmula hasta H151 con doble clic en el controlador de relleno. |
| La tabla dinámica no muestra fechas por día | Excel agrupó las fechas | Clic derecho en una fecha > Desagrupar. |
| La regla de formato resalta todas las filas | Referencias sin `$` en la regla | Usar `$H2` y `$B2` (columna fija, fila relativa). |

## Recursos opcionales y referencias

- [FinOps Foundation: FOCUS 1.5, facturación de modelos de IA (diciembre de 2026)](https://www.finops.org/insights/introducing-focus-1-5/)
- [FinOps Foundation: asignación de costos, showback y chargeback](https://www.finops.org/framework/capabilities/allocation/)
- [FinOps Foundation: gestión de anomalías](https://www.finops.org/framework/capabilities/anomaly-management/)
- [Microsoft: costos de Azure OpenAI con FinOps toolkit y FOCUS](https://techcommunity.microsoft.com/blog/finopsblog/managing-azure-openai-costs-with-the-finops-toolkit-and-focus-turning-tokens-int/4413886)
- [Microsoft: crear una tabla dinámica en Excel](https://support.microsoft.com/es-es/office/crear-una-tabla-din%C3%A1mica-para-analizar-datos-de-una-hoja-de-c%C3%A1lculo-a9a84538-bfe9-40a9-a8e9-f99134456576)
- [Microsoft: usar formato condicional en Excel](https://support.microsoft.com/es-es/office/usar-formato-condicional-para-resaltar-informaci%C3%B3n-en-excel-fed60dfa-1d3f-4e13-9ecb-f1951ff89d7f)

---

[⬅ Anterior: Demostración 7]({{ '/lab7/lab7/' | relative_url }}) · [Inicio]({{ '/' | relative_url }}) · [Siguiente: Demostración 9 ➡]({{ '/lab9/lab9/' | relative_url }})
