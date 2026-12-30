---
course_id: kntraitokenfund
lab_id: l002
tracking: true
position: 2
layout: lab
title: "Demostración 2. Construir una línea base en hoja de cálculo: tokens, solicitudes y costos unitarios"
permalink: /lab2/lab2/
duration: "75 minutos"
slug: lab2
lab_number: 2
prev: /lab1/lab1/
next: /lab3/lab3/
---

**Módulo 1. Fundamentos económicos de IA y unidades de medición**

## Objetivo de la demostración:

Al finalizar la demostración, serás capaz de:

- Calcular solicitudes y tokens de entrada y salida mensuales a partir de supuestos de volumen.
- Calcular el costo de entrada, de salida y total con tarifas por millón de tokens.
- Obtener el costo por solicitud, por 1 000 solicitudes y por resultado válido de cada caso.
- Explicar por qué los tokens de salida pesan más por unidad que los de entrada.

**Descripción:** FinOps de Grupo AURA necesita la línea base mensual de los tres casos de IA para el presupuesto de 2027. Los datos de volumen vienen de los dueños de cada producto y las tarifas son las del contrato de ejemplo con el proveedor Alfa. En esta demostración construirás la hoja de línea base con fórmulas trazables, de forma que cualquier cambio en un supuesto recalcule todos los costos. Esta línea base se reutiliza en las demostraciones 3, 6 y 7.

## Objetivo Visual

Actividades de la demostración y su duración:

```mermaid
flowchart TD
    I(["Inicio"])
    I --> T1["Tarea 1<br/>Revisar supuestos y tarifas<br/>⏱️ 10 min"]
    T1 --> T2["Tarea 2<br/>Calcular solicitudes y tokens<br/>⏱️ 15 min"]
    T2 --> T3["Tarea 3<br/>Calcular costos de entrada, salida y total<br/>⏱️ 15 min"]
    T3 --> T4["Tarea 4<br/>Calcular los costos unitarios<br/>⏱️ 20 min"]
    T4 --> T5["Tarea 5<br/>Analizar y documentar la línea base<br/>⏱️ 15 min"]
    T5 --> F(["Línea base mensual con costo por solicitud y por resultado válido"])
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
| Archivo de trabajo | `Demo02_Linea_Base_AURA.xlsx`, hojas `Tarifas`, `Casos` y `Linea_Base` |
| Tarifas de ejemplo (USD por 1 M de tokens) | Alfa Estándar: entrada 0.80, salida 4.00. Alfa Pro: entrada 3.00, salida 15.00 |
| Fórmula del costo | Tokens / 1 000 000 × tarifa por millón |
| Solicitudes de AURA Atiende | 60 000 sesiones × 4 turnos = 240 000 solicitudes (cada turno es una llamada al modelo) |
| Resultado válido | Atiende: conversación resuelta sin agente; Resume: resumen aprobado por Legal; Consulta: respuesta útil |
| Comprobación rápida | Costo total mensual esperado: USD 1,228.80 |

## Entorno de laboratorio

| Elemento | Detalle |
|---|---|
| Herramienta | Microsoft Excel para Microsoft 365 o Excel 2021 en español. Alternativa: Excel para la web o Google Sheets. |
| Separador de argumentos | Coma (`,`), como en la configuración regional de México. Si tu Excel usa punto y coma (`;`), sustituye cada coma de las fórmulas. |
| Nombres de funciones | Las fórmulas usan los nombres en español. En Excel en inglés: `BUSCARV`=`VLOOKUP`, `SUMA`=`SUM`, `SI`=`IF`, `SUMAR.SI`=`SUMIF`, `CONTAR.SI.CONJUNTO`=`COUNTIFS`, `SUMAPRODUCTO`=`SUMPRODUCT`, `FALSO`=`FALSE`. |
| Datos | Empresa, proveedores, modelos y tarifas ficticios y de ejemplo. No se contratan servicios de IA ni se usan claves de API. |
| Celdas de trabajo | Las celdas con fondo amarillo del libro son las que completas. No cambies los nombres de las hojas, porque las fórmulas los usan. |

## Recursos

- [Demo02_Linea_Base_AURA.xlsx]({{ '/Capitulo01/recursos/Demo02_Linea_Base_AURA.xlsx' | relative_url }}): tarifas, supuestos de los casos y hoja de línea base para completar.

## Instrucciones

## Tarea 1. Revisar supuestos y tarifas (10 min)

**Objetivo:** Identificar en el libro los supuestos de volumen, tokens, modelo y tasa de éxito de cada caso.

**Por qué:** Una línea base solo es defendible si cada cifra sale de un supuesto visible; aquí no se escriben números a mano en los cálculos.


{% assign tracking_task_id = "t001" %}

- {% include step_label.html id="s001" %} Descargar y abrir [Demo02_Linea_Base_AURA.xlsx]({{ '/Capitulo01/recursos/Demo02_Linea_Base_AURA.xlsx' | relative_url }}).

- {% include step_label.html id="s002" %} Abrir la hoja `Tarifas` y comprobar que los precios de salida son cinco veces los de entrada en los modelos Alfa.

- **Dato actual:** en los precios publicados por los principales proveedores en 2026, la salida cuesta entre 3 y 8 veces la entrada, y la lectura desde caché tiene descuentos de 75 % a 90 %.

- {% include step_label.html id="s003" %} Abrir la hoja `Casos` y anotar qué representa una unidad de trabajo en cada caso.

- **Qué verás:** AURA Atiende mide sesiones con 4 solicitudes cada una; Resume y Consulta hacen una solicitud por unidad.

**Al terminar esta tarea debes tener:**

- ✔ Tarifas y supuestos revisados.
- ✔ Claro que en AURA Atiende una sesión equivale a 4 solicitudes.

---

## Tarea 2. Calcular solicitudes y tokens (15 min)

**Objetivo:** Completar las columnas B, C y D de `Linea_Base` para los tres casos.

**Por qué:** El volumen de tokens es la base de cualquier factura de IA; separar entrada y salida permite aplicar la tarifa correcta a cada uno.


{% assign tracking_task_id = "t002" %}

- {% include step_label.html id="s004" %} En la hoja `Linea_Base`, escribir las siguientes fórmulas:

```text
B2  =BUSCARV($A2,Casos!$A$2:$J$4,4,FALSO)*BUSCARV($A2,Casos!$A$2:$J$4,5,FALSO)
C2  =B2*BUSCARV($A2,Casos!$A$2:$J$4,6,FALSO)
D2  =B2*BUSCARV($A2,Casos!$A$2:$J$4,7,FALSO)
```

- **Copiar:** seleccionar B2:D2 y arrastrar el controlador de relleno hasta la fila 4.

- {% include step_label.html id="s005" %} Comprobar que AURA Atiende muestre 240,000 solicitudes, 516,000,000 tokens de entrada y 60,000,000 de salida.

- **Si aparece #N/A:** el código de la columna A no coincide con la hoja `Casos`; no modifiques los códigos.

**Al terminar esta tarea debes tener:**

- ✔ Columnas B a D calculadas para UC1, UC2 y UC3.
- ✔ AURA Atiende con 516 millones de tokens de entrada.

---

## Tarea 3. Calcular costos de entrada, salida y total (15 min)

**Objetivo:** Completar las columnas E, F y G con el costo mensual de cada caso.

**Por qué:** El costo depende de la tarifa del modelo asignado a cada caso; la búsqueda anidada toma el modelo de `Casos` y su precio de `Tarifas`.


{% assign tracking_task_id = "t003" %}

- {% include step_label.html id="s006" %} En la hoja `Linea_Base`, escribir las siguientes fórmulas:

```text
E2  =C2/1000000*BUSCARV(BUSCARV($A2,Casos!$A$2:$J$4,8,FALSO),Tarifas!$A$2:$E$5,3,FALSO)
F2  =D2/1000000*BUSCARV(BUSCARV($A2,Casos!$A$2:$J$4,8,FALSO),Tarifas!$A$2:$E$5,5,FALSO)
G2  =E2+F2
```

- **Copiar:** seleccionar E2:G2 y copiar hasta la fila 4.

- {% include step_label.html id="s007" %} En la fila 5 (Total), escribir en B5 la suma y copiarla de C5 a G5:

```text
B5  =SUMA(B2:B4)
```

- **Copiar:** arrastrar B5 hacia la derecha hasta G5.

- {% include step_label.html id="s008" %} Verificar que el total mensual en G5 sea **USD 1,228.80**.

- **Si no ocurre así:** revisar que la columna 3 de `Tarifas` es la entrada y la 5 es la salida.

**Al terminar esta tarea debes tener:**

- ✔ Costo total de USD 1,228.80 al mes.
- ✔ AURA Atiende con USD 652.80, el caso más costoso.

---

## Tarea 4. Calcular los costos unitarios (20 min)

**Objetivo:** Completar las columnas H a L con costo por solicitud, por 1 000 solicitudes, resultados válidos, costo por resultado y peso de la salida.

**Por qué:** El costo total no permite comparar casos de distinto tamaño; los costos unitarios sí, y el costo por resultado válido es el que se conecta con el valor.


{% assign tracking_task_id = "t004" %}

- {% include step_label.html id="s009" %} En la hoja `Linea_Base`, escribir las siguientes fórmulas:

```text
H2  =G2/B2
I2  =H2*1000
J2  =BUSCARV($A2,Casos!$A$2:$J$4,4,FALSO)*BUSCARV($A2,Casos!$A$2:$J$4,9,FALSO)
K2  =G2/J2
L2  =F2/G2
```

- **Copiar:** seleccionar H2:L2 y copiar hasta la fila 4.

- {% include step_label.html id="s010" %} Completar la fila de totales:

```text
H5  =G5/B5
I5  =H5*1000
J5  =SUMA(J2:J4)
K5  =G5/J5
L5  =F5/G5
```

- {% include step_label.html id="s011" %} Aplicar formato de moneda con 6 decimales a H y K (**Inicio > Número > Más formatos de número**).

- **Qué verás:** el costo por resultado válido de AURA Resume (USD 0.0522) es casi 7 veces el de AURA Consulta (USD 0.0075).

**Al terminar esta tarea debes tener:**

- ✔ Costos unitarios de los tres casos.
- ✔ Costo promedio por resultado válido de USD 0.0164.

---

## Tarea 5. Analizar y documentar la línea base (15 min)

**Objetivo:** Registrar tres conclusiones de la línea base y guardar el libro.

**Por qué:** La línea base será el punto de partida de los pronósticos y de las optimizaciones; las conclusiones deben quedar escritas para defenderlas.


{% assign tracking_task_id = "t005" %}

- {% include step_label.html id="s012" %} Responder en una hoja nueva `Conclusiones`: ¿qué caso consume más tokens?, ¿qué caso tiene el mayor costo por resultado?, ¿qué porcentaje del costo es salida?

- **Dato para la discusión:** la salida representa 36.8 % del costo de AURA Atiende aunque solo es 10.4 % de sus tokens.

- {% include step_label.html id="s013" %} Cambiar temporalmente en `Casos` los tokens de entrada de AURA Atiende de 2,150 a 1,450 y observar el nuevo total. Después regresar el valor a 2,150.

- {% include step_label.html id="s014" %} Guardar como `Demo02_Linea_Base_AURA_[INICIALES].xlsx`.

**Al terminar esta tarea debes tener:**

- ✔ Tres conclusiones escritas.
- ✔ Libro guardado; se usará en las demostraciones siguientes.

---

### Resultado esperado

Valores esperados de la hoja `Linea_Base` (USD por mes):

| Caso | Solicitudes | Tokens de entrada | Tokens de salida | Costo de entrada | Costo de salida | Costo total | Costo por solicitud | Costo por resultado válido |
|---|---|---|---|---|---|---|---|---|
| UC1 | 240,000 | 516,000,000 | 60,000,000 | USD 412.80 | USD 240.00 | USD 652.80 | USD 0.002720 | USD 0.015543 |
| UC2 | 8,000 | 96,000,000 | 6,400,000 | USD 288.00 | USD 96.00 | USD 384.00 | USD 0.048000 | USD 0.052174 |
| UC3 | 30,000 | 180,000,000 | 12,000,000 | USD 144.00 | USD 48.00 | USD 192.00 | USD 0.006400 | USD 0.007529 |
| **Total** | 278,000 | 792,000,000 | 78,400,000 | USD 844.80 | USD 384.00 | **USD 1,228.80** | USD 0.004420 | USD 0.016415 |

Resultados válidos por mes: AURA Atiende 42,000, AURA Resume 7,360, AURA Consulta 25,500. El cambio de prueba de la Tarea 5 (1,450 tokens de entrada) baja el total a USD 1,094.40.

**Entregable:** Libro `Demo02_Linea_Base_AURA_[INICIALES].xlsx` con la línea base mensual, costos unitarios y conclusiones.

## Resumen

- Costo = tokens / 1 000 000 × tarifa por millón, calculado por separado para entrada y salida.
- Una sesión de chat genera varias solicitudes; cada turno reenvía el contexto y cuenta como tokens de entrada.
- El costo por solicitud compara eficiencia técnica; el costo por resultado válido conecta el gasto con el valor.
- Una línea base trazable permite recalcular todo al cambiar un supuesto.

## Solución de problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| #N/A en las búsquedas | Código o nombre de modelo distinto entre hojas | Copiar el texto exacto de `Casos` y `Tarifas`; revisar espacios al final. |
| Costos 1 000 000 veces mayores | Falta dividir entre 1 000 000 | Las tarifas son por millón de tokens; revisar E2 y F2. |
| Error en la fórmula al escribirla | Separador de argumentos distinto | Sustituir las comas por punto y coma si tu Excel lo pide. |

## Recursos opcionales y referencias

- [OpenAI: precios de la API](https://openai.com/api/pricing/)
- [Anthropic: precios de la API de Claude](https://docs.anthropic.com/en/docs/about-claude/pricing)
- [Google: precios de la API de Gemini](https://ai.google.dev/gemini-api/docs/pricing)
- [OpenAI Tokenizer: cómo se divide un texto en tokens](https://platform.openai.com/tokenizer)
- [Microsoft: costos de Azure OpenAI con FinOps toolkit y FOCUS](https://techcommunity.microsoft.com/blog/finopsblog/managing-azure-openai-costs-with-the-finops-toolkit-and-focus-turning-tokens-int/4413886)

---

[⬅ Anterior: Demostración 1]({{ '/lab1/lab1/' | relative_url }}) · [Inicio]({{ '/' | relative_url }}) · [Siguiente: Demostración 3 ➡]({{ '/lab3/lab3/' | relative_url }})
