---
course_id: kntraitokenfund
lab_id: l010
tracking: true
position: 10
layout: lab
title: "Demostración 10. Comparar dos soluciones con costo, calidad, beneficio y riesgo"
permalink: /lab10/lab10/
duration: "75 minutos"
slug: lab10
lab_number: 10
prev: /lab9/lab9/
next: /lab11/lab11/
---

**Módulo 5. Valor económico y retorno de la IA**

## Objetivo de la demostración:

Al finalizar la demostración, serás capaz de:

- Calcular el costo total por resultado válido de dos soluciones, incluida la revisión humana y el retrabajo.
- Comparar el beneficio de cada solución frente al proceso manual.
- Evaluar riesgos con probabilidad e impacto.
- Decidir con una matriz ponderada y explicar por qué el modelo más barato no siempre es la solución más barata.

**Descripción:** Legal de AURA debe elegir cómo resumir 8,000 contratos al mes: **A**, Alfa Pro por lotes con una revisión rápida de 4 minutos, o **B**, Alfa Estándar por lotes con una plantilla de extracción, más barato en tokens pero con menor tasa de resúmenes válidos y una revisión de 6 minutos. Cada resumen no válido requiere 20 minutos de retrabajo de un abogado. En esta demostración compararás las dos soluciones con costo, calidad, beneficio y riesgo.

## Objetivo Visual

Actividades de la demostración y su duración:

```mermaid
flowchart TD
    I(["Inicio"])
    I --> T1["Tarea 1<br/>Revisar las soluciones y los supuestos<br/>⏱️ 10 min"]
    T1 --> T2["Tarea 2<br/>Calcular el costo total por resumen válido<br/>⏱️ 20 min"]
    T2 --> T3["Tarea 3<br/>Calcular el beneficio frente al proceso manual<br/>⏱️ 15 min"]
    T3 --> T4["Tarea 4<br/>Evaluar los riesgos<br/>⏱️ 15 min"]
    T4 --> T5["Tarea 5<br/>Decidir con la matriz ponderada<br/>⏱️ 15 min"]
    T5 --> F(["Solución elegida con matriz de decisión"])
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
| Archivo de trabajo | `Demo10_Comparacion_Soluciones.xlsx` |
| Costo total | Tokens + revisión humana + retrabajo de los resúmenes no válidos |
| Costo del minuto de abogado | USD 1.00 |
| Proceso manual | 45 minutos por contrato |
| Puntaje de riesgo | Probabilidad (1-5) × impacto (1-5); menor es mejor |
| Pesos de la decisión | Costo 30 %, calidad 30 %, beneficio 25 %, riesgo 15 % |

## Entorno de laboratorio

| Elemento | Detalle |
|---|---|
| Herramienta | Microsoft Excel para Microsoft 365 o Excel 2021 en español. Alternativa: Excel para la web o Google Sheets. |
| Separador de argumentos | Coma (`,`), como en la configuración regional de México. Si tu Excel usa punto y coma (`;`), sustituye cada coma de las fórmulas. |
| Nombres de funciones | Las fórmulas usan los nombres en español. En Excel en inglés: `BUSCARV`=`VLOOKUP`, `SUMA`=`SUM`, `SI`=`IF`, `SUMAR.SI`=`SUMIF`, `CONTAR.SI.CONJUNTO`=`COUNTIFS`, `SUMAPRODUCTO`=`SUMPRODUCT`, `FALSO`=`FALSE`. |
| Datos | Empresa, proveedores, modelos y tarifas ficticios y de ejemplo. No se contratan servicios de IA ni se usan claves de API. |
| Celdas de trabajo | Las celdas con fondo amarillo del libro son las que completas. No cambies los nombres de las hojas, porque las fórmulas los usan. |

## Recursos

- [Demo10_Comparacion_Soluciones.xlsx]({{ '/Capitulo05/recursos/Demo10_Comparacion_Soluciones.xlsx' | relative_url }}): supuestos, tarifas, soluciones, riesgos y matriz de decisión.

## Instrucciones

## Tarea 1. Revisar las soluciones y los supuestos (10 min)

**Objetivo:** Identificar las diferencias de modelo, calidad y revisión entre A y B.

**Por qué:** La calidad cambia el costo total: cada resumen no válido se paga con tiempo de abogado, que cuesta mucho más que los tokens.


{% assign tracking_task_id = "t001" %}

- {% include step_label.html id="s001" %} Descargar y abrir [Demo10_Comparacion_Soluciones.xlsx]({{ '/Capitulo05/recursos/Demo10_Comparacion_Soluciones.xlsx' | relative_url }}).

- {% include step_label.html id="s002" %} Revisar las hojas `Supuestos` y `Soluciones` y anotar qué solución esperas que gane antes de calcular.

**Al terminar esta tarea debes tener:**

- ✔ Hipótesis inicial anotada.

---

## Tarea 2. Calcular el costo total por resumen válido (20 min)

**Objetivo:** Completar las columnas F a L de la hoja `Soluciones`.

**Por qué:** El costo por resultado válido es la unidad que permite comparar soluciones con distinta calidad.


{% assign tracking_task_id = "t002" %}

- {% include step_label.html id="s003" %} En la hoja `Soluciones`, escribir las siguientes fórmulas:

```text
F2  =(Supuestos!$B$6*BUSCARV(C2,Tarifas!$A$2:$E$5,3,FALSO)+Supuestos!$B$7*BUSCARV(C2,Tarifas!$A$2:$E$5,5,FALSO))/1000000*(1-Supuestos!$B$8)
G2  =F2*Supuestos!$B$2
H2  =Supuestos!$B$2*E2*Supuestos!$B$3
I2  =Supuestos!$B$2*(1-D2)*Supuestos!$B$4*Supuestos!$B$3
J2  =G2+H2+I2
K2  =Supuestos!$B$2*D2
L2  =J2/K2
```

- **Copiar:** seleccionar F2:L2 y copiar a la fila 3.

- {% include step_label.html id="s004" %} Comprobar: A cuesta USD 6.11 por resumen válido y B USD 10.96.

- **Qué verás:** B gasta 73 % menos en tokens, pero los tokens son menos del 1 % del costo total; la revisión y el retrabajo deciden.

**Al terminar esta tarea debes tener:**

- ✔ Costo total y por resumen válido de A y B.

---

## Tarea 3. Calcular el beneficio frente al proceso manual (15 min)

**Objetivo:** Completar la columna M de `Soluciones`.

**Por qué:** El beneficio se mide contra la alternativa real: el resumen manual de 45 minutos.


{% assign tracking_task_id = "t003" %}

- {% include step_label.html id="s005" %} En la hoja `Soluciones`, escribir las siguientes fórmulas:

```text
M2  =Supuestos!$B$2*Supuestos!$B$5*Supuestos!$B$3-J2
```

- **Copiar:** copiar M2 a M3.

- {% include step_label.html id="s006" %} Comprobar: el proceso manual costaría USD 360,000.00 al mes; A ahorra USD 315,008.00 y B USD 286,348.80.

**Al terminar esta tarea debes tener:**

- ✔ Ahorro mensual de cada solución.

---

## Tarea 4. Evaluar los riesgos (15 min)

**Objetivo:** Completar los puntajes de riesgo de la hoja `Riesgos`.

**Por qué:** Una solución más barata puede ser inaceptable si su riesgo legal o de datos es alto.


{% assign tracking_task_id = "t004" %}

- {% include step_label.html id="s007" %} En la hoja `Riesgos`, escribir las siguientes fórmulas:

```text
D2  =B2*C2
G2  =E2*F2
```

- **Copiar:** copiar D2 y G2 hasta la fila 5.

- {% include step_label.html id="s008" %} Calcular los totales en la fila 6:

```text
D6  =SUMA(D2:D5)
G6  =SUMA(G2:G5)
```

- {% include step_label.html id="s009" %} Comprobar: riesgo total A = 31, B = 27.

- **Qué verás:** B tiene menor riesgo total porque usa un modelo disponible en la región y con dos proveedores, pero mayor riesgo de error en cláusulas críticas.

**Al terminar esta tarea debes tener:**

- ✔ Puntaje de riesgo de A y B.

---

## Tarea 5. Decidir con la matriz ponderada (15 min)

**Objetivo:** Completar la hoja `Decision` y escribir la recomendación.

**Por qué:** La matriz integra los cuatro criterios con pesos acordados y hace explícita la decisión.


{% assign tracking_task_id = "t005" %}

- {% include step_label.html id="s010" %} En la hoja `Decision`, escribir las siguientes fórmulas:

```text
C2  =MIN(Soluciones!$L$2:$L$3)/Soluciones!L2*100
D2  =MIN(Soluciones!$L$2:$L$3)/Soluciones!L3*100
C3  =Soluciones!D2/MAX(Soluciones!$D$2:$D$3)*100
D3  =Soluciones!D3/MAX(Soluciones!$D$2:$D$3)*100
C4  =Soluciones!M2/MAX(Soluciones!$M$2:$M$3)*100
D4  =Soluciones!M3/MAX(Soluciones!$M$2:$M$3)*100
C5  =MIN(Riesgos!$D$6,Riesgos!$G$6)/Riesgos!D6*100
D5  =MIN(Riesgos!$D$6,Riesgos!$G$6)/Riesgos!G6*100
C6  =SUMAPRODUCTO($B$2:$B$5,C2:C5)
D6  =SUMAPRODUCTO($B$2:$B$5,D2:D5)
```

- {% include step_label.html id="s011" %} Comprobar: A obtiene 98.1 puntos y B 81.8.

- **Escribir en A9:** la solución recomendada, el motivo principal y una medida para reducir su mayor riesgo.

- {% include step_label.html id="s012" %} Guardar como `Demo10_Comparacion_Soluciones_[INICIALES].xlsx`.

**Al terminar esta tarea debes tener:**

- ✔ Matriz de decisión completa.
- ✔ Recomendación con medida de mitigación.

---

### Resultado esperado

Valores esperados de la hoja `Soluciones` (USD por mes):

| Solución | Tokens por contrato | Tokens al mes | Revisión | Retrabajo | Costo total | Resúmenes válidos | Costo por válido | Ahorro frente a manual |
|---|---|---|---|---|---|---|---|---|
| A | USD 0.0240 | USD 192.00 | USD 32,000.00 | USD 12,800.00 | USD 44,992.00 | 7,360 | USD 6.11 | USD 315,008.00 |
| B | USD 0.0064 | USD 51.20 | USD 48,000.00 | USD 25,600.00 | USD 73,651.20 | 6,720 | USD 10.96 | USD 286,348.80 |

Riesgo total: A 31, B 27. Matriz ponderada: **A 98.1** frente a B 81.8. Recomendación: **A**, con una medida para reducir la dependencia del proveedor (por ejemplo, una prueba trimestral de la plantilla con un segundo proveedor) y otra para que los datos permanezcan en la región.

**Entregable:** Libro `Demo10_Comparacion_Soluciones_[INICIALES].xlsx` con costos, beneficio, riesgos, matriz de decisión y recomendación.

## Resumen

- El costo por resultado válido incluye tokens, revisión humana y retrabajo; los tokens pueden ser una parte mínima.
- Una solución con tokens más baratos puede ser más cara si baja la calidad y aumenta el trabajo humano.
- El riesgo se cuantifica con probabilidad e impacto y se pondera junto con costo, calidad y beneficio.
- La recomendación debe incluir una medida de mitigación para el principal riesgo de la solución elegida.

## Solución de problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| El costo por contrato de tokens es el doble | No se aplicó el descuento por lotes | Multiplicar por `(1-Supuestos!$B$8)`. |
| El retrabajo es igual en A y B | Se usó la tasa válida en lugar de la no válida | Usar `(1-D2)` en la fórmula de I2. |
| El puntaje de riesgo favorece a la solución con más riesgo | Se usó MAX en lugar de MIN | En riesgo, menor es mejor: MIN / valor. |

## Recursos opcionales y referencias

- [OpenAI: Batch API con 50 % de descuento y entrega en 24 h](https://platform.openai.com/docs/guides/batch)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [Artificial Analysis: comparativa independiente de precio, velocidad y latencia de modelos](https://artificialanalysis.ai/)
- [FinOps Foundation: Token Economics, la unidad atómica del valor de la IA](https://finops.org/insights/token-economics-the-atomic-unit-of-ai-value/)

---

[⬅ Anterior: Demostración 9]({{ '/lab9/lab9/' | relative_url }}) · [Inicio]({{ '/' | relative_url }}) · [Siguiente: Demostración 11 ➡]({{ '/lab11/lab11/' | relative_url }})
