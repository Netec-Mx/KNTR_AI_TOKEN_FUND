---
course_id: kntraitokenfund
lab_id: l009
tracking: true
position: 9
layout: lab
title: "Demostración 9. Construir un caso de negocio con TCA, costo por resultado válido y ROI estimado"
permalink: /lab9/lab9/
duration: "75 minutos"
slug: lab9
lab_number: 9
prev: /lab8/lab8/
next: /lab10/lab10/
---

**Módulo 5. Valor económico y retorno de la IA**

## Objetivo de la demostración:

Al finalizar la demostración, serás capaz de:

- Integrar el costo total de la IA (TCA) con costos directos, indirectos, únicos y recurrentes.
- Separar el costo por resultado válido con solo tokens y con TCA.
- Estimar beneficios directos, atribución e intangibles, y calcular ROI y recuperación.
- Reconocer los límites de una estimación de ROI con una prueba de atribución pesimista.

**Descripción:** La dirección de AURA pide un caso de negocio para mantener y ampliar **AURA Atiende** en 2027. El equipo solo había presentado la factura de tokens; Finanzas pide el costo total de la IA (TCA, Total Cost of AI), un concepto que en 2026 impulsan la Tokenomics Foundation de la Linux Foundation y analistas como Forrester, porque los tokens son solo una parte del gasto. En esta demostración construirás el TCA, el costo por resultado válido y el ROI, y probarás qué tan sensible es a la atribución.

## Objetivo Visual

Actividades de la demostración y su duración:

```mermaid
flowchart TD
    I(["Inicio"])
    I --> T1["Tarea 1<br/>Revisar los componentes del costo<br/>⏱️ 10 min"]
    T1 --> T2["Tarea 2<br/>Calcular el TCA<br/>⏱️ 20 min"]
    T2 --> T3["Tarea 3<br/>Estimar los beneficios<br/>⏱️ 15 min"]
    T3 --> T4["Tarea 4<br/>Calcular costo por resultado válido, ROI y recuperación<br/>⏱️ 20 min"]
    T4 --> T5["Tarea 5<br/>Probar los límites de la estimación<br/>⏱️ 10 min"]
    T5 --> F(["Caso de negocio con TCA, ROI y límites documentados"])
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
| Archivo de trabajo | `Demo09_Caso_de_Negocio_TCA.xlsx` |
| TCA | Costos directos (inferencia, plataforma, desarrollo) + indirectos (operación, evaluación, capacitación, revisión humana) |
| Resultado válido | Conversación resuelta sin agente humano y sin reapertura en 48 h |
| Atribución | Parte del beneficio que se debe a la IA y no a otros cambios del proceso |
| ROI | (Beneficio atribuible − TCA) / TCA |
| Recuperación | Costos de única vez / beneficio neto mensual recurrente |

## Entorno de laboratorio

| Elemento | Detalle |
|---|---|
| Herramienta | Microsoft Excel para Microsoft 365 o Excel 2021 en español. Alternativa: Excel para la web o Google Sheets. |
| Separador de argumentos | Coma (`,`), como en la configuración regional de México. Si tu Excel usa punto y coma (`;`), sustituye cada coma de las fórmulas. |
| Nombres de funciones | Las fórmulas usan los nombres en español. En Excel en inglés: `BUSCARV`=`VLOOKUP`, `SUMA`=`SUM`, `SI`=`IF`, `SUMAR.SI`=`SUMIF`, `CONTAR.SI.CONJUNTO`=`COUNTIFS`, `SUMAPRODUCTO`=`SUMPRODUCT`, `FALSO`=`FALSE`. |
| Datos | Empresa, proveedores, modelos y tarifas ficticios y de ejemplo. No se contratan servicios de IA ni se usan claves de API. |
| Celdas de trabajo | Las celdas con fondo amarillo del libro son las que completas. No cambies los nombres de las hojas, porque las fórmulas los usan. |

## Recursos

- [Demo09_Caso_de_Negocio_TCA.xlsx]({{ '/Capitulo05/recursos/Demo09_Caso_de_Negocio_TCA.xlsx' | relative_url }}): componentes del TCA, supuestos de beneficio y hoja de resultados.

## Instrucciones

## Tarea 1. Revisar los componentes del costo (10 min)

**Objetivo:** Clasificar cada componente del TCA en directo o indirecto y en único o recurrente.

**Por qué:** La factura del proveedor no incluye desarrollo, operación ni revisión humana; omitirlos infla el ROI.


{% assign tracking_task_id = "t001" %}

- {% include step_label.html id="s001" %} Descargar y abrir [Demo09_Caso_de_Negocio_TCA.xlsx]({{ '/Capitulo05/recursos/Demo09_Caso_de_Negocio_TCA.xlsx' | relative_url }}).

- {% include step_label.html id="s002" %} Revisar la hoja `Costos`.

- **Qué verás:** la inferencia, con la tarifa optimizada de la Demostración 7, es USD 4,607.54 al año.

**Al terminar esta tarea debes tener:**

- ✔ Componentes del TCA revisados.

---

## Tarea 2. Calcular el TCA (20 min)

**Objetivo:** Completar las primeras cuatro filas de la hoja `Resultado`.

**Por qué:** El TCA es el denominador correcto del ROI; conocer su composición muestra qué palancas existen además de los tokens.


{% assign tracking_task_id = "t002" %}

- {% include step_label.html id="s003" %} En la hoja `Resultado`, escribir las siguientes fórmulas:

```text
B2  =SUMA(Costos!D2:D8)
B3  =SUMAR.SI(Costos!C2:C8,"Única vez",Costos!D2:D8)
B4  =B2-B3
B5  =Costos!D2/B2
```

- {% include step_label.html id="s004" %} Comprobar: TCA USD 134,887.54; los tokens son solo el 3.4 % del TCA.

- **Dato actual:** analistas citados por la Tokenomics Foundation estiman que los tokens representan entre 10 % y 25 % del gasto total de IA en empresas; en servicios de bajo volumen el porcentaje es aún menor.

**Al terminar esta tarea debes tener:**

- ✔ TCA, costos únicos y recurrentes calculados.
- ✔ Peso de los tokens en el TCA.

---

## Tarea 3. Estimar los beneficios (15 min)

**Objetivo:** Completar las filas 6 a 8 de `Resultado` y listar los beneficios intangibles.

**Por qué:** Un caso de negocio honesto separa el beneficio bruto del atribuible y no monetiza lo que no puede medir.


{% assign tracking_task_id = "t003" %}

- {% include step_label.html id="s005" %} En la hoja `Resultado`, escribir las siguientes fórmulas:

```text
B6  =Beneficios!B2*12*Beneficios!B3*Beneficios!B4*Beneficios!B5
B7  =B6*Beneficios!B7
B8  =B7*Beneficios!B8
```

- {% include step_label.html id="s006" %} En la hoja `Beneficios`, debajo de la tabla, escribir tres beneficios intangibles que no se monetizan.

- **Ejemplos:** atención 24/7, menor tiempo de espera, agentes humanos dedicados a casos complejos.

**Al terminar esta tarea debes tener:**

- ✔ Beneficio atribuible de USD 244,944.00.
- ✔ Tres beneficios intangibles listados.

---

## Tarea 4. Calcular costo por resultado válido, ROI y recuperación (20 min)

**Objetivo:** Completar las filas 9 a 14 de `Resultado`.

**Por qué:** Comparar el costo por resultado solo con tokens y con TCA muestra cuánto se subestima el costo real si se mira solo la factura.


{% assign tracking_task_id = "t004" %}

- {% include step_label.html id="s007" %} En la hoja `Resultado`, escribir las siguientes fórmulas:

```text
B9   =Costos!D2/B6
B10  =B2/B6
B11  =(B8-B2)/B2
B12  =(B8-B4)/12
B13  =B3/B12
B14  =(Beneficios!B2*12*Beneficios!B3*Beneficios!B4*Beneficios!B6*Beneficios!B7*Beneficios!B8-B4)/B4
```

- {% include step_label.html id="s008" %} Comprobar: costo por resultado válido USD 0.0135 con solo tokens frente a USD 0.3965 con TCA; ROI año 1 81.6 %; recuperación en 3.9 meses.

- **Importante:** el año 2 no tiene costos únicos y la adopción sube a 90 %, por eso su ROI es mayor.

**Al terminar esta tarea debes tener:**

- ✔ Costo por resultado válido con tokens y con TCA.
- ✔ ROI de los años 1 y 2 y meses de recuperación.

---

## Tarea 5. Probar los límites de la estimación (10 min)

**Objetivo:** Calcular el ROI con atribución pesimista y escribir los límites del caso de negocio.

**Por qué:** El ROI de la IA depende de supuestos difíciles de medir; mostrar el escenario pesimista da credibilidad.


{% assign tracking_task_id = "t005" %}

- {% include step_label.html id="s009" %} Escribir en B15 (etiqueta en A15):

```text
B15  =(B7*Beneficios!B9-B2)/B2
```

- {% include step_label.html id="s010" %} Interpretar: con 30 % de atribución el ROI del año 1 es -9.2 %.

- **Escribir en A17:** dos límites del caso (por ejemplo, atribución estimada y adopción no probada) y cómo se validarán en 90 días.

- {% include step_label.html id="s011" %} Guardar como `Demo09_Caso_de_Negocio_TCA_[INICIALES].xlsx`.

**Al terminar esta tarea debes tener:**

- ✔ ROI pesimista calculado.
- ✔ Límites documentados.

---

### Resultado esperado

TCA del año 1 de AURA Atiende:

| Componente | Tipo | Frecuencia | Costo año 1 |
|---|---|---|---|
| Inferencia (tokens, tarifa optimizada de la Demostración 7) | Directo | Recurrente | USD 4,607.54 |
| Plataforma: gateway de IA, observabilidad y registros | Directo | Recurrente | USD 18,000.00 |
| Desarrollo e integración con el CRM | Directo | Única vez | USD 45,000.00 |
| Operación: 0.5 FTE de ingeniería de IA | Indirecto | Recurrente | USD 30,000.00 |
| Evaluación de calidad, seguridad y pruebas adversarias | Indirecto | Recurrente | USD 12,000.00 |
| Capacitación y gestión del cambio | Indirecto | Única vez | USD 8,000.00 |
| Revisión humana por muestreo (2 % a USD 1.20) | Indirecto | Recurrente | USD 17,280.00 |
| **TCA año 1** |  |  | **USD 134,887.54** |

Indicadores esperados de la hoja `Resultado`:

| Indicador | Valor |
|---|---|
| Costos de única vez | USD 53,000.00 |
| Costos recurrentes | USD 81,887.54 |
| % del TCA que son tokens | 3.4 % |
| Resultados válidos año 1 | 340,200 |
| Beneficio bruto año 1 | USD 408,240.00 |
| Beneficio atribuible año 1 | USD 244,944.00 |
| Costo por resultado válido, solo tokens | USD 0.0135 |
| Costo por resultado válido con TCA | USD 0.3965 |
| ROI año 1 | 81.6 % |
| Beneficio neto mensual recurrente | USD 13,588.04 |
| Recuperación de la inversión | 3.9 meses |
| ROI año 2 | 258.9 % |
| ROI año 1 con atribución pesimista (30 %) | -9.2 % |

**Entregable:** Libro `Demo09_Caso_de_Negocio_TCA_[INICIALES].xlsx` con TCA, beneficios, costo por resultado válido, ROI, recuperación y límites.

## Resumen

- Los tokens son la unidad de facturación; los resultados válidos son la unidad de valor.
- El TCA incluye costos directos e indirectos; en este caso los tokens son menos del 4 % del total.
- El costo por resultado válido con TCA es casi 30 veces el que se obtiene solo con tokens.
- El ROI depende de la adopción, la calidad y la atribución; un caso de negocio sólido muestra el escenario pesimista.

## Solución de problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| ROI de miles por ciento | Se usó el beneficio bruto o solo el costo de tokens | Usar el beneficio atribuible (B8) y el TCA (B2). |
| SUMAR.SI devuelve 0 | El texto `Única vez` no coincide | Copiar el texto exacto desde la columna C de `Costos`. |
| Recuperación negativa | Los costos recurrentes superan al beneficio | Revisar que B12 use el beneficio atribuible y los costos recurrentes. |

## Recursos opcionales y referencias

- [Forrester: Total Cost of AI (TCA), la nueva economía de la IA](https://www.forrester.com/blogs/linux-foundation-analyst-summit-total-cost-of-ai-is-the-new-economics-of-ai/)
- [Linux Foundation: lanzamiento de la Tokenomics Foundation (agosto de 2026)](https://www.linuxfoundation.org/press/linux-foundation-launches-the-tokenomics-foundation-to-define-the-economics-and-roi-of-ai-value)
- [FinOps Foundation: Token Economics, la unidad atómica del valor de la IA](https://finops.org/insights/token-economics-the-atomic-unit-of-ai-value/)
- [FinOps Foundation: FinOps for AI](https://www.finops.org/topic/finops-for-ai/)

---

[⬅ Anterior: Demostración 8]({{ '/lab8/lab8/' | relative_url }}) · [Inicio]({{ '/' | relative_url }}) · [Siguiente: Demostración 10 ➡]({{ '/lab10/lab10/' | relative_url }})
