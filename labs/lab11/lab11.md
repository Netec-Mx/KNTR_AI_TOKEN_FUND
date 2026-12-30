---
course_id: kntraitokenfund
lab_id: l011
tracking: true
position: 11
layout: lab
title: "Demostración 11. Caso integrador: optimizar la economía de un servicio de IA"
permalink: /lab11/lab11/
duration: "60 minutos"
slug: lab11
lab_number: 11
prev: /lab10/lab10/
next: /lab12/lab12/
---

**Módulo 6. Decisión integral y preparación conceptual**

## Objetivo de la demostración:

Al finalizar la demostración, serás capaz de:

- Diagnosticar la economía de un servicio de IA en sus tres etapas: producción, consumo y valor.
- Combinar palancas de producción (selección de modelo) y de consumo (contexto y caché) en un mismo cálculo.
- Medir el resultado con indicadores de valor, no solo de costo.
- Recomendar un plan de optimización que considere el efecto rebote.

**Descripción:** AURA Consulta, el asistente interno de conocimiento, cuesta hoy lo mismo en plataforma que en tokens y su tasa de respuestas útiles es de 85 %. Los equipos proponen tres palancas: reordenar los fragmentos recuperados para enviar la mitad de contexto, una caché de respuestas para preguntas frecuentes y un enrutador que envía las consultas simples a Alfa Mini. Con mejores respuestas, se espera que el uso crezca 30 %. En esta demostración integrarás todo lo aprendido para decidir si la optimización mejora la economía del servicio.

## Objetivo Visual

Actividades de la demostración y su duración:

```mermaid
flowchart TD
    I(["Inicio"])
    I --> T1["Tarea 1<br/>Diagnosticar la situación actual<br/>⏱️ 8 min"]
    T1 --> T2["Tarea 2<br/>Aplicar las palancas de producción<br/>⏱️ 12 min"]
    T2 --> T3["Tarea 3<br/>Aplicar las palancas de consumo<br/>⏱️ 15 min"]
    T3 --> T4["Tarea 4<br/>Medir el valor y los indicadores<br/>⏱️ 15 min"]
    T4 --> T5["Tarea 5<br/>Formular la recomendación integral<br/>⏱️ 10 min"]
    T5 --> F(["Tabla antes y después con recomendación integral"])
    classDef t fill:#e8f0fe,stroke:#1f4e79,color:#1f2a44
    classDef f fill:#fff4ce,stroke:#b08900,color:#1f2a44
    class T1,T2,T3,T4,T5 t
    class F f
```

Palancas del caso integrador en las tres etapas:

```mermaid
flowchart TD
    subgraph P["Producción"]
        R["Enrutador por complejidad<br/>50 % a Alfa Mini"]
    end
    subgraph C["Consumo"]
        K["Reordenamiento de fragmentos<br/>5 000 a 2 500 tokens"]
        Q["Caché de respuestas<br/>15 % de las consultas"]
    end
    subgraph V["Valor"]
        U["Respuestas útiles<br/>85 % a 88 %"]
        A["Adopción +30 %<br/>efecto rebote"]
    end
    K --> U
    Q --> U
    R --> U
    U --> A
```

## Duración aproximada:

- 60 minutos.

## Tabla de ayuda:

Utiliza esta información durante la demostración.

| Dato | Valor |
|---|---|
| Caso del curso | Grupo AURA (empresa ficticia de servicios financieros) con tres casos de IA: AURA Atiende, AURA Resume y AURA Consulta |
| Archivo de trabajo | `Demo11_Caso_Integrador.xlsx` |
| Situación actual | 30,000 consultas al mes con Alfa Estándar; costo total USD 1,492.00 |
| Valor de una respuesta útil | USD 3.00 (6 minutos de búsqueda a USD 0.50) |
| Tarifas | Alfa Estándar: 0.80 / 4.00; Alfa Mini: 0.15 / 0.60 USD por millón (entrada / salida) |
| Indicador principal | Costo por respuesta útil y valor por cada dólar gastado |

## Entorno de laboratorio

| Elemento | Detalle |
|---|---|
| Herramienta | Microsoft Excel para Microsoft 365 o Excel 2021 en español. Alternativa: Excel para la web o Google Sheets. |
| Separador de argumentos | Coma (`,`), como en la configuración regional de México. Si tu Excel usa punto y coma (`;`), sustituye cada coma de las fórmulas. |
| Nombres de funciones | Las fórmulas usan los nombres en español. En Excel en inglés: `BUSCARV`=`VLOOKUP`, `SUMA`=`SUM`, `SI`=`IF`, `SUMAR.SI`=`SUMIF`, `CONTAR.SI.CONJUNTO`=`COUNTIFS`, `SUMAPRODUCTO`=`SUMPRODUCT`, `FALSO`=`FALSE`. |
| Datos | Empresa, proveedores, modelos y tarifas ficticios y de ejemplo. No se contratan servicios de IA ni se usan claves de API. |
| Celdas de trabajo | Las celdas con fondo amarillo del libro son las que completas. No cambies los nombres de las hojas, porque las fórmulas los usan. |

## Recursos

- [Demo11_Caso_Integrador.xlsx]({{ '/Capitulo06/recursos/Demo11_Caso_Integrador.xlsx' | relative_url }}): situación actual, palancas y tabla antes y después.

## Instrucciones

## Tarea 1. Diagnosticar la situación actual (8 min)

**Objetivo:** Completar la columna **Antes** de la hoja `Antes_Despues`.

**Por qué:** Toda optimización parte de un diagnóstico con los mismos indicadores que se usarán después.


{% assign tracking_task_id = "t001" %}

- {% include step_label.html id="s001" %} Descargar y abrir [Demo11_Caso_Integrador.xlsx]({{ '/Capitulo06/recursos/Demo11_Caso_Integrador.xlsx' | relative_url }}).

- {% include step_label.html id="s002" %} En la hoja `Antes_Despues`, escribir las siguientes fórmulas:

```text
B2   =Situacion_Actual!B2
B3   =B2
B4   =B3*((Situacion_Actual!B4+Situacion_Actual!B5)*Tarifas!C3+Situacion_Actual!B6*Tarifas!E3)/1000000
B5   =Situacion_Actual!B8
B6   =B4+B5
B7   =B2*Situacion_Actual!B7
B8   =B6/B7
B9   =B4/B7
B10  =B7*Situacion_Actual!B9
B11  =B10/B6
```

- {% include step_label.html id="s003" %} Comprobar: costo total USD 1,492.00 y costo por respuesta útil USD 0.0585.

**Al terminar esta tarea debes tener:**

- ✔ Columna Antes completa.

---

## Tarea 2. Aplicar las palancas de producción (12 min)

**Objetivo:** Calcular las consultas que llegan al modelo y su reparto entre Alfa Estándar y Alfa Mini.

**Por qué:** El enrutamiento por complejidad es una decisión de producción: cambia qué modelo genera los tokens y a qué precio.


{% assign tracking_task_id = "t002" %}

- {% include step_label.html id="s004" %} En la hoja `Antes_Despues`, escribir las siguientes fórmulas:

```text
C2  =B2*1.3
C3  =C2*(1-0.15)
```

- {% include step_label.html id="s005" %} Calcular en una celda libre (por ejemplo, F3) las consultas para cada modelo: `=C3*0.5`.

- **Qué verás:** 33,150 consultas llegan al modelo, 16,575 a Alfa Estándar y 16,575 a Alfa Mini; 5,850 se responden desde caché.

**Al terminar esta tarea debes tener:**

- ✔ Consultas por modelo calculadas.

---

## Tarea 3. Aplicar las palancas de consumo (15 min)

**Objetivo:** Calcular el costo de tokens y el costo total con las palancas aplicadas.

**Por qué:** El reordenamiento de fragmentos reduce el contexto a la mitad en todas las consultas que llegan al modelo.


{% assign tracking_task_id = "t003" %}

- {% include step_label.html id="s006" %} En la hoja `Antes_Despues`, escribir las siguientes fórmulas:

```text
C4  =C3*0.5*((Situacion_Actual!B4+2500)*Tarifas!C3+Situacion_Actual!B6*Tarifas!E3)/1000000+C3*0.5*((Situacion_Actual!B4+2500)*Tarifas!C4+Situacion_Actual!B6*Tarifas!E4)/1000000
C5  =1400
C6  =C4+C5
```

- {% include step_label.html id="s007" %} Comprobar: costo de tokens USD 85.61 (-55.4 %), costo total USD 1,485.61.

- **Qué verás:** el costo total casi no cambia: la plataforma pesa más que los tokens en este servicio.

**Al terminar esta tarea debes tener:**

- ✔ Costo de tokens y total después de las palancas.

---

## Tarea 4. Medir el valor y los indicadores (15 min)

**Objetivo:** Completar las filas 7 a 11 de la columna **Después** y la columna **Cambio**.

**Por qué:** La optimización se justifica por el valor que genera: más respuestas útiles por un costo similar.


{% assign tracking_task_id = "t004" %}

- {% include step_label.html id="s008" %} En la hoja `Antes_Despues`, escribir las siguientes fórmulas:

```text
C7   =(C2-C3)*0.88+C3*0.5*0.88+C3*0.5*0.86
C8   =C6/C7
C9   =C4/C7
C10  =C7*Situacion_Actual!B9
C11  =C10/C6
```

- {% include step_label.html id="s009" %} En la hoja `Antes_Despues`, escribir las siguientes fórmulas:

```text
D2  =C2/B2-1
```

- **Copiar:** copiar D2 hasta D11 y aplicar formato de porcentaje.

- {% include step_label.html id="s010" %} Comprobar: costo por respuesta útil de USD 0.0585 a USD 0.0437; valor de USD 76,500.00 a USD 101,965.50 al mes.

- **Interpretación del rebote:** las consultas suben 30 %, pero el costo total baja ligeramente y el valor sube 33 %: es consumo productivo.

**Al terminar esta tarea debes tener:**

- ✔ Columnas Después y Cambio completas.

---

## Tarea 5. Formular la recomendación integral (10 min)

**Objetivo:** Escribir una recomendación con las palancas, el resultado esperado y los KPIs de seguimiento.

**Por qué:** La decisión integral debe conectar producción, consumo y valor en un mensaje claro para la dirección.


{% assign tracking_task_id = "t005" %}

- {% include step_label.html id="s011" %} Crear la hoja `Recomendacion` con: palancas que se aplican, resultado esperado, tres KPIs con meta y un riesgo.

- **KPIs sugeridos:** costo por respuesta útil, tasa de respuestas útiles, porcentaje de aciertos de caché.

- {% include step_label.html id="s012" %} Guardar como `Demo11_Caso_Integrador_[INICIALES].xlsx`. Este libro se usa en la Demostración 12.

**Al terminar esta tarea debes tener:**

- ✔ Recomendación con KPIs y riesgo.
- ✔ Libro guardado.

---

### Resultado esperado

Valores esperados de la hoja `Antes_Despues`:

| Indicador | Antes | Después | Cambio |
|---|---|---|---|
| Consultas por mes | 30,000 | 39,000 | 30.0 % |
| Consultas que llegan al modelo | 30,000 | 33,150 | 10.5 % |
| Costo de tokens (USD/mes) | USD 192.00 | USD 85.61 | -55.4 % |
| Costo fijo (USD/mes) | USD 1,300.00 | USD 1,400.00 | 7.7 % |
| Costo total (USD/mes) | USD 1,492.00 | USD 1,485.61 | -0.4 % |
| Respuestas útiles por mes | 25,500 | 33,988.5 | 33.3 % |
| Costo por respuesta útil | USD 0.0585 | USD 0.0437 | -25.3 % |
| Costo de tokens por respuesta útil | USD 0.0075 | USD 0.0025 | -66.5 % |
| Valor generado (USD/mes) | USD 76,500.00 | USD 101,965.50 | 33.3 % |
| Valor por cada dólar gastado | 51.3 | 68.6 | 33.9 % |

Recomendación esperada: aplicar las tres palancas. Aunque el uso crece 30 % por el efecto rebote, el costo total se mantiene, el costo de tokens por respuesta útil baja 67 % y el valor generado sube 33 %. Vigilar la tasa de respuestas útiles de Alfa Mini para que el enrutador no degrade la calidad.

**Entregable:** Libro `Demo11_Caso_Integrador_[INICIALES].xlsx` con el diagnóstico, la tabla antes y después y la recomendación integral.

## Resumen

- Producción, consumo y valor son interdependientes: una palanca de producción (enrutador) cambia la calidad y el valor.
- En servicios con plataforma fija, bajar el costo de tokens no basta; el indicador que decide es el costo por resultado.
- El efecto rebote es positivo cuando el consumo adicional produce resultados útiles.
- Una recomendación integral incluye palancas, resultado esperado, KPIs y el riesgo principal.

## Solución de problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| El costo de tokens después es mayor que antes | No se aplicaron los 2 500 tokens de contexto | Usar `Situacion_Actual!B4+2500` en lugar de B4+B5. |
| Las respuestas útiles bajan | Se aplicó la tasa de 86 % a todas las consultas | Solo las consultas de Alfa Mini usan 86 %; caché y Alfa Estándar usan 88 %. |
| La columna Cambio muestra decimales | Falta formato de porcentaje | Seleccionar D2:D11 y aplicar **Inicio > Estilo porcentual**. |

## Recursos opcionales y referencias

- [FinOps Foundation: Token Economics, la unidad atómica del valor de la IA](https://finops.org/insights/token-economics-the-atomic-unit-of-ai-value/)
- [Linux Foundation: lanzamiento de la Tokenomics Foundation (agosto de 2026)](https://www.linuxfoundation.org/press/linux-foundation-launches-the-tokenomics-foundation-to-define-the-economics-and-roi-of-ai-value)
- [Anthropic: almacenamiento en caché de prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [Artificial Analysis: comparativa independiente de precio, velocidad y latencia de modelos](https://artificialanalysis.ai/)

---

[⬅ Anterior: Demostración 10]({{ '/lab10/lab10/' | relative_url }}) · [Inicio]({{ '/' | relative_url }}) · [Siguiente: Demostración 12 ➡]({{ '/lab12/lab12/' | relative_url }})
