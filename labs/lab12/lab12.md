---
course_id: kntraitokenfund
lab_id: l012
tracking: true
position: 12
layout: lab
title: "Demostración 12. Presentar y defender un plan económico con KPIs, supuestos y recomendaciones"
permalink: /lab12/lab12/
duration: "72 minutos"
slug: lab12
lab_number: 12
prev: /lab11/lab11/
next: /
---

**Módulo 6. Decisión integral y preparación conceptual**

## Objetivo de la demostración:

Al finalizar la demostración, serás capaz de:

- Estructurar un plan económico de IA de una página con producción, consumo y valor.
- Construir un árbol de KPIs con fórmula, meta, responsable y frecuencia.
- Registrar supuestos críticos y riesgos con su efecto y forma de monitoreo.
- Presentar el plan en 5 minutos y defenderlo ante preguntas tipo examen.

**Descripción:** La dirección de AURA dedicará una sesión a aprobar el plan económico de IA de 2027. Cada participante (o equipo) presentará un plan de una página construido con los resultados de las demostraciones anteriores: línea base, decisión de producción, palancas de consumo, caso de negocio y caso integrador. El instructor actuará como comité y planteará preguntas de defensa similares a las de un examen de fundamentos de tokenomics. Esta demostración no tiene una única respuesta correcta; se evalúa la coherencia entre cifras, supuestos y recomendaciones.

## Objetivo Visual

Actividades de la demostración y su duración:

```mermaid
flowchart TD
    I(["Inicio"])
    I --> T1["Tarea 1<br/>Estructurar el plan económico<br/>⏱️ 10 min"]
    T1 --> T2["Tarea 2<br/>Construir el árbol de KPIs<br/>⏱️ 15 min"]
    T2 --> T3["Tarea 3<br/>Registrar supuestos y riesgos<br/>⏱️ 12 min"]
    T3 --> T4["Tarea 4<br/>Presentar el plan<br/>⏱️ 20 min"]
    T4 --> T5["Tarea 5<br/>Defender el plan con preguntas tipo examen<br/>⏱️ 15 min"]
    T5 --> F(["Plan económico presentado y defendido"])
    classDef t fill:#e8f0fe,stroke:#1f4e79,color:#1f2a44
    classDef f fill:#fff4ce,stroke:#b08900,color:#1f2a44
    class T1,T2,T3,T4,T5 t
    class F f
```

## Duración aproximada:

- 72 minutos.

## Tabla de ayuda:

Utiliza esta información durante la demostración.

| Dato | Valor |
|---|---|
| Caso del curso | Grupo AURA (empresa ficticia de servicios financieros) con tres casos de IA: AURA Atiende, AURA Resume y AURA Consulta |
| Archivo de trabajo | `Demo12_Plan_Economico.xlsx`, hojas `Plan`, `KPIs`, `Supuestos` y `Preguntas` |
| Insumos | Tus libros de las demostraciones 2 a 11 |
| Formato de la presentación | 5 minutos de exposición y 5 minutos de preguntas |
| Niveles del árbol de KPIs | Valor (resultados), Consumo (tokens y eficiencia), Producción (costo y rendimiento) |
| Criterio de evaluación | Coherencia entre cifras, supuestos, riesgos y recomendación |

## Entorno de laboratorio

| Elemento | Detalle |
|---|---|
| Herramienta | Microsoft Excel para Microsoft 365 o Excel 2021 en español. Alternativa: Excel para la web o Google Sheets. |
| Separador de argumentos | Coma (`,`), como en la configuración regional de México. Si tu Excel usa punto y coma (`;`), sustituye cada coma de las fórmulas. |
| Nombres de funciones | Las fórmulas usan los nombres en español. En Excel en inglés: `BUSCARV`=`VLOOKUP`, `SUMA`=`SUM`, `SI`=`IF`, `SUMAR.SI`=`SUMIF`, `CONTAR.SI.CONJUNTO`=`COUNTIFS`, `SUMAPRODUCTO`=`SUMPRODUCT`, `FALSO`=`FALSE`. |
| Datos | Empresa, proveedores, modelos y tarifas ficticios y de ejemplo. No se contratan servicios de IA ni se usan claves de API. |
| Celdas de trabajo | Las celdas con fondo amarillo del libro son las que completas. No cambies los nombres de las hojas, porque las fórmulas los usan. |

## Recursos

- [Demo12_Plan_Economico.xlsx]({{ '/Capitulo06/recursos/Demo12_Plan_Economico.xlsx' | relative_url }}): plantilla del plan, árbol de KPIs, registro de supuestos y preguntas de defensa.
- Tus libros guardados de las demostraciones 2 a 11.

## Instrucciones

## Tarea 1. Estructurar el plan económico (10 min)

**Objetivo:** Completar las siete secciones de la hoja `Plan` con una o dos frases cada una.

**Por qué:** Un plan de una página obliga a priorizar: la dirección necesita la decisión, la cifra y el supuesto, no todo el detalle.


{% assign tracking_task_id = "t001" %}

- {% include step_label.html id="s001" %} Descargar y abrir [Demo12_Plan_Economico.xlsx]({{ '/Capitulo06/recursos/Demo12_Plan_Economico.xlsx' | relative_url }}) y tus libros de las demostraciones anteriores.

- {% include step_label.html id="s002" %} Completar la columna B de `Plan` con cifras de tus libros.

- **Cifras de referencia:** línea base USD 1,228.80 al mes; ahorro de palancas USD 613.29 al mes; TCA de AURA Atiende USD 134,887.54; ROI año 1 81.6 %.

**Al terminar esta tarea debes tener:**

- ✔ Siete secciones con cifras.

---

## Tarea 2. Construir el árbol de KPIs (15 min)

**Objetivo:** Completar la hoja `KPIs` con seis indicadores: dos de valor, dos de consumo y dos de producción.

**Por qué:** Los KPIs conectan las decisiones con su seguimiento; cada nivel tiene un responsable distinto.


{% assign tracking_task_id = "t002" %}

- {% include step_label.html id="s003" %} Completar las columnas B a G de `KPIs`.

- **Ejemplos:** Valor: costo por resultado válido, ROI. Consumo: tokens por resultado, % de aciertos de caché. Producción: costo por millón de tokens, utilización de capacidad reservada.

- {% include step_label.html id="s004" %} Comprobar que cada KPI tiene fórmula, valor actual tomado de tus libros, meta a 6 meses y responsable.

**Al terminar esta tarea debes tener:**

- ✔ Seis KPIs con fórmula, valor, meta, responsable y frecuencia.

---

## Tarea 3. Registrar supuestos y riesgos (12 min)

**Objetivo:** Completar la hoja `Supuestos` con seis supuestos o riesgos críticos.

**Por qué:** La credibilidad del plan depende de mostrar qué supuestos lo sostienen y cómo se vigilarán.


{% assign tracking_task_id = "t003" %}

- {% include step_label.html id="s005" %} Completar las filas S1 a S6.

- **Incluir al menos:** atribución del beneficio, crecimiento de la demanda, precio por token, tasa de resultados válidos, efecto rebote y capacidad en picos.

- {% include step_label.html id="s006" %} Para cada supuesto, usar tu análisis de sensibilidad (Demostración 6) o la prueba de atribución (Demostración 9) para describir el efecto si cambia.

**Al terminar esta tarea debes tener:**

- ✔ Seis supuestos con efecto y forma de monitoreo.

---

## Tarea 4. Presentar el plan (20 min)

**Objetivo:** Exponer el plan en 5 minutos ante el grupo.

**Por qué:** Defender una recomendación económica frente a Finanzas, Tecnología y Negocio requiere un mensaje breve y respaldado por cifras.


{% assign tracking_task_id = "t004" %}

- {% include step_label.html id="s007" %} Preparar la exposición en este orden: situación, decisión, cifras clave, KPIs, riesgos y petición concreta a la dirección.

- **Formato:** puede presentarse directamente desde la hoja `Plan` o con una diapositiva.

- {% include step_label.html id="s008" %} Exponer en 5 minutos. El resto del grupo anota una pregunta por presentación.

**Al terminar esta tarea debes tener:**

- ✔ Plan presentado en el tiempo asignado.

---

## Tarea 5. Defender el plan con preguntas tipo examen (15 min)

**Objetivo:** Responder al menos tres preguntas de la hoja `Preguntas` con cifras de tu plan.

**Por qué:** Las preguntas repasan los conceptos fundamentales del curso: precio frente a valor, efecto rebote, tokenmaxxing, TCA y atribución.


{% assign tracking_task_id = "t005" %}

- {% include step_label.html id="s009" %} El instructor elige tres preguntas de la hoja `Preguntas`; responder cada una en menos de un minuto.

- **Respuesta modelo para Q2:** que el gasto total suba no es un problema si el costo por resultado válido baja y el valor adicional supera al costo adicional, como en la Demostración 7.

- {% include step_label.html id="s010" %} Escribir en la columna C de `Preguntas` una respuesta breve para las seis preguntas y guardar como `Demo12_Plan_Economico_[INICIALES].xlsx`.

**Al terminar esta tarea debes tener:**

- ✔ Tres preguntas respondidas en vivo.
- ✔ Seis respuestas escritas y libro guardado.

---

### Resultado esperado

Ejemplo de árbol de KPIs coherente con las demostraciones anteriores:

| Nivel | KPI | Valor actual | Meta a 6 meses | Responsable |
|---|---|---|---|---|
| Valor | Costo por conversación resuelta (AURA Atiende) | USD 0.0165 | USD 0.0091 | Producto |
| Valor | ROI anual de AURA Atiende | 81.6 % | Mayor que 50 % con atribución medida | Finanzas |
| Consumo | Tokens de entrada por turno (AURA Atiende) | 2,150 | 1,450 | Arquitectura |
| Consumo | % de aciertos de caché (AURA Consulta) | 0 % | 15 % | Arquitectura |
| Producción | Costo combinado por millón de tokens (AURA Atiende) | USD 1.1333 | Revisión trimestral con la matriz de la Demostración 3 | Compras de TI |
| Producción | Utilización de la capacidad reservada | 58.2 % | Mayor que 55 % | TI - Plataforma |

Respuestas modelo de las preguntas de defensa:

| Pregunta | Idea central de la respuesta |
|---|---|
| Q1. Precio por token 50 % menor | La recomendación cambia poco si los tokens son una parte pequeña del TCA; se recalcula el ROI y la matriz de producción. |
| Q2. Gasto total mayor tras la eficiencia | Es efecto rebote; es aceptable si baja el costo por resultado válido y el valor adicional supera al costo adicional. |
| Q3. Modelo más barato | El costo por resultado válido incluye revisión y retrabajo; un modelo barato con menos calidad puede costar más (Demostración 10). |
| Q4. Frenar el tokenmaxxing | Costo por resultado válido o tokens por resultado: si el volumen sube sin más resultados, se frena. |
| Q5. Validar la atribución | Grupo de control o despliegue escalonado durante 90 días y comparación de contactos humanos evitados. |
| Q6. TCA fuera de la factura | Desarrollo, operación, evaluación, capacitación y revisión humana. |

**Entregable:** Libro `Demo12_Plan_Economico_[INICIALES].xlsx` con el plan de una página, el árbol de KPIs, el registro de supuestos y las respuestas de defensa, más la presentación realizada.

## Resumen

- Un plan económico de IA conecta producción, consumo y valor con cifras trazables.
- Los KPIs se organizan por nivel y cada uno tiene fórmula, meta, responsable y frecuencia.
- Los supuestos críticos se registran con su efecto y su forma de monitoreo.
- La defensa se apoya en conceptos fundamentales: costo por resultado, TCA, efecto rebote, tokenmaxxing y atribución.

## Solución de problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| No hay tiempo para completar todo | Se busca detalle en lugar de síntesis | Priorizar las secciones 2, 4 y 7 del plan y los KPIs de valor. |
| Cifras distintas entre libros | Se usaron versiones intermedias de los libros | Tomar los valores de la sección Resultado esperado de cada demostración. |
| Respuestas sin cifras | Se responde solo con conceptos | Citar al menos una cifra de tu plan en cada respuesta. |

## Recursos opcionales y referencias

- [Linux Foundation: lanzamiento de la Tokenomics Foundation (agosto de 2026)](https://www.linuxfoundation.org/press/linux-foundation-launches-the-tokenomics-foundation-to-define-the-economics-and-roi-of-ai-value)
- [FinOps Foundation: FinOps for AI](https://www.finops.org/topic/finops-for-ai/)
- [Forrester: Total Cost of AI (TCA), la nueva economía de la IA](https://www.forrester.com/blogs/linux-foundation-analyst-summit-total-cost-of-ai-is-the-new-economics-of-ai/)
- [FinOps Foundation: FOCUS 1.5, facturación de modelos de IA (diciembre de 2026)](https://www.finops.org/insights/introducing-focus-1-5/)
- [IBM: ¿qué es el tokenmaxxing? (2026)](https://www.ibm.com/think/topics/tokenmaxxing)

---

[⬅ Anterior: Demostración 11]({{ '/lab11/lab11/' | relative_url }}) · [Inicio]({{ '/' | relative_url }})
