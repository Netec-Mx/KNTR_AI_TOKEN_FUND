---
course_id: kntraitokenfund
lab_id: l003
tracking: true
position: 3
layout: lab
title: "Demostración 3. Comparar escenarios de producción y proveedores usando una matriz costo-rendimiento"
permalink: /lab3/lab3/
duration: "75 minutos"
slug: lab3
lab_number: 3
prev: /lab2/lab2/
next: /lab4/lab4/
---

**Módulo 2. Producción de IA: capacidad, rendimiento y costos**

## Objetivo de la demostración:

Al finalizar la demostración, serás capaz de:

- Calcular el costo mensual y el costo combinado por millón de tokens de varias opciones de producción.
- Estimar el costo por millón de tokens y el punto de equilibrio de una opción autoalojada con GPU.
- Normalizar costo, calidad, latencia y velocidad para construir una matriz ponderada.
- Justificar una opción reconociendo la relación entre calidad, velocidad, tamaño del modelo y costo.

**Descripción:** El equipo de Arquitectura de AURA evalúa cómo producir la inferencia de **AURA Atiende**: seguir con la API de Alfa Estándar, cambiar a Beta Media, subir a Alfa Pro o autoalojar un modelo abierto en un nodo de 8 GPU. Cada opción tiene distinto precio, tiempo al primer token, velocidad y calidad medida en el conjunto de pruebas del equipo. En esta demostración calcularás el costo de cada opción con el volumen real de AURA Atiende y construirás una matriz costo-rendimiento ponderada.

## Objetivo Visual

Actividades de la demostración y su duración:

```mermaid
flowchart TD
    I(["Inicio"])
    I --> T1["Tarea 1<br/>Revisar las opciones de producción<br/>⏱️ 10 min"]
    T1 --> T2["Tarea 2<br/>Calcular costo mensual y costo por millón<br/>⏱️ 20 min"]
    T2 --> T3["Tarea 3<br/>Analizar el autoalojado y su punto de equilibrio<br/>⏱️ 15 min"]
    T3 --> T4["Tarea 4<br/>Construir la matriz ponderada<br/>⏱️ 20 min"]
    T4 --> T5["Tarea 5<br/>Documentar la recomendación<br/>⏱️ 10 min"]
    T5 --> F(["Matriz costo-rendimiento con la opción recomendada"])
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
| Archivo de trabajo | `Demo03_Matriz_Costo_Rendimiento.xlsx` |
| Volumen de AURA Atiende | 516,000,000 tokens de entrada y 60,000,000 de salida por mes (Demostración 2) |
| Costo por millón combinado | Costo mensual / (tokens totales / 1 000 000) |
| Costo autoalojado por millón | Costo por hora / (tokens por segundo × 3 600) × 1 000 000 |
| Tiempo al primer token (TTFT) | Segundos hasta que el usuario ve el primer token; menor es mejor |
| Pesos de la matriz | Costo 40 %, calidad 30 %, latencia 15 %, velocidad 15 % |

## Entorno de laboratorio

| Elemento | Detalle |
|---|---|
| Herramienta | Microsoft Excel para Microsoft 365 o Excel 2021 en español. Alternativa: Excel para la web o Google Sheets. |
| Separador de argumentos | Coma (`,`), como en la configuración regional de México. Si tu Excel usa punto y coma (`;`), sustituye cada coma de las fórmulas. |
| Nombres de funciones | Las fórmulas usan los nombres en español. En Excel en inglés: `BUSCARV`=`VLOOKUP`, `SUMA`=`SUM`, `SI`=`IF`, `SUMAR.SI`=`SUMIF`, `CONTAR.SI.CONJUNTO`=`COUNTIFS`, `SUMAPRODUCTO`=`SUMPRODUCT`, `FALSO`=`FALSE`. |
| Datos | Empresa, proveedores, modelos y tarifas ficticios y de ejemplo. No se contratan servicios de IA ni se usan claves de API. |
| Celdas de trabajo | Las celdas con fondo amarillo del libro son las que completas. No cambies los nombres de las hojas, porque las fórmulas los usan. |

## Recursos

- [Demo03_Matriz_Costo_Rendimiento.xlsx]({{ '/Capitulo02/recursos/Demo03_Matriz_Costo_Rendimiento.xlsx' | relative_url }}): tarifas, volumen, opciones y supuestos del autoalojado.

## Instrucciones

## Tarea 1. Revisar las opciones de producción (10 min)

**Objetivo:** Identificar para cada opción su modelo, latencia, velocidad y calidad.

**Por qué:** Las opciones no son equivalentes: un modelo más grande suele dar más calidad con más latencia y más costo; autoalojar convierte un costo variable en uno fijo.


{% assign tracking_task_id = "t001" %}

- {% include step_label.html id="s001" %} Descargar y abrir [Demo03_Matriz_Costo_Rendimiento.xlsx]({{ '/Capitulo02/recursos/Demo03_Matriz_Costo_Rendimiento.xlsx' | relative_url }}).

- {% include step_label.html id="s002" %} Revisar las hojas `Opciones` y `Autoalojado`.

- **Qué verás:** la opción D no tiene tarifa por token; se paga por hora de nodo más una operación fija mensual.

**Al terminar esta tarea debes tener:**

- ✔ Las cuatro opciones identificadas.
- ✔ Claro qué opción tiene la mejor calidad y cuál la menor latencia.

---

## Tarea 2. Calcular costo mensual y costo por millón (20 min)

**Objetivo:** Completar las columnas B y C de la hoja `Matriz`.

**Por qué:** Para comparar API y autoalojado se necesita una unidad común: el costo combinado por millón de tokens con el volumen real del caso.


{% assign tracking_task_id = "t002" %}

- {% include step_label.html id="s003" %} En la hoja `Matriz`, escribir las siguientes fórmulas:

```text
B2  =(Volumen_UC1!$B$2*BUSCARV(Opciones!C2,Tarifas!$A$2:$E$5,3,FALSO)+Volumen_UC1!$B$3*BUSCARV(Opciones!C2,Tarifas!$A$2:$E$5,5,FALSO))/1000000
```

- **Copiar:** copiar B2 a B3 y B4 (opciones A, B y C).

- {% include step_label.html id="s004" %} Para la opción D (autoalojado) escribir en B5:

```text
B5  =Autoalojado!B2*Autoalojado!B4*Autoalojado!B6+Autoalojado!B5
```

- {% include step_label.html id="s005" %} En la hoja `Matriz`, escribir las siguientes fórmulas:

```text
C2  =B2/((Volumen_UC1!$B$2+Volumen_UC1!$B$3)/1000000)
```

- **Copiar:** copiar C2 hasta C5.

- {% include step_label.html id="s006" %} Comprobar: A = USD 652.80, B = USD 453.60, C = USD 2,448.00 y D = USD 23,520.00 al mes.

- **Qué verás:** con el volumen actual, la opción D cuesta USD 40.83 por millón de tokens, 36 veces más que A.

**Al terminar esta tarea debes tener:**

- ✔ Costo mensual de las cuatro opciones.
- ✔ Costo combinado por millón de tokens de cada opción.

---

## Tarea 3. Analizar el autoalojado y su punto de equilibrio (15 min)

**Objetivo:** Calcular el costo por millón a plena carga, la utilización real del nodo y el volumen de equilibrio frente a la opción A.

**Por qué:** El autoalojado solo es económico cuando el volumen mantiene ocupadas las GPU; la utilización es la variable que define el costo real por token.


{% assign tracking_task_id = "t003" %}

- {% include step_label.html id="s007" %} En la hoja `Autoalojado`, escribir las etiquetas en A8:A11 y las fórmulas en B8:B11:


```text
B8   =B2/(B3*3600)*1000000
B9   =B3*3600*B4
B10  =(Volumen_UC1!B2+Volumen_UC1!B3)/B9
B11  =Matriz!B5/Matriz!C2*1000000
```

- **Etiquetas:** A8 `Costo por 1M tokens a plena carga`, A9 `Capacidad del nodo (tokens/mes)`, A10 `Utilización con el volumen actual`, A11 `Tokens/mes de equilibrio frente a A`.

- {% include step_label.html id="s008" %} Interpretar: a plena carga el nodo produce a USD 0.1667 por millón, pero AURA Atiende solo usa 0.55 % de su capacidad.

- **Conclusión:** se necesitarían 20.8 mil millones de tokens al mes (36 veces el volumen actual) para igualar el costo de la opción A.

**Al terminar esta tarea debes tener:**

- ✔ Costo a plena carga, capacidad, utilización y punto de equilibrio calculados.
- ✔ Explicación de por qué D no conviene hoy.

---

## Tarea 4. Construir la matriz ponderada (20 min)

**Objetivo:** Completar los puntajes normalizados (0 a 100) y el puntaje ponderado de cada opción.

**Por qué:** Normalizar permite sumar criterios con unidades distintas; en costo y latencia menor es mejor, en calidad y velocidad mayor es mejor.


{% assign tracking_task_id = "t004" %}

- {% include step_label.html id="s009" %} En la hoja `Matriz`, escribir las siguientes fórmulas:

```text
D2  =MIN($B$2:$B$5)/B2*100
E2  =Opciones!F2/MAX(Opciones!$F$2:$F$5)*100
F2  =MIN(Opciones!$D$2:$D$5)/Opciones!D2*100
G2  =Opciones!E2/MAX(Opciones!$E$2:$E$5)*100
H2  =D2*$D$6+E2*$E$6+F2*$F$6+G2*$G$6
```

- **Copiar:** seleccionar D2:H2 y copiar hasta la fila 5.

- {% include step_label.html id="s010" %} Ordenar mentalmente las opciones por la columna H y anotar la primera y la segunda.

- **Qué verás:** B obtiene 87.7 y A 85.1; la diferencia es pequeña y depende de los pesos.

- {% include step_label.html id="s011" %} Cambiar el peso de calidad (E6) a 0.40 y el de costo (D6) a 0.30, observar el resultado y regresar a los valores originales.

- **Qué verás:** con más peso en calidad, A supera a B. La matriz no decide sola; los pesos son una decisión de negocio.

**Al terminar esta tarea debes tener:**

- ✔ Puntajes normalizados de las cuatro opciones.
- ✔ Prueba de sensibilidad de los pesos realizada.

---

## Tarea 5. Documentar la recomendación (10 min)

**Objetivo:** Escribir una recomendación de producción de máximo cinco líneas.

**Por qué:** La decisión debe explicar la relación entre calidad, velocidad, tamaño del modelo y costo, no solo el puntaje.


{% assign tracking_task_id = "t005" %}

- {% include step_label.html id="s012" %} Crear la hoja `Recomendacion` y escribir la opción elegida, el motivo, el riesgo principal y la condición que haría cambiar la decisión.

- {% include step_label.html id="s013" %} Guardar como `Demo03_Matriz_Costo_Rendimiento_[INICIALES].xlsx`.

**Al terminar esta tarea debes tener:**

- ✔ Recomendación escrita con su condición de cambio.
- ✔ Libro guardado.

---

### Resultado esperado

Valores esperados de la hoja `Matriz`:

| Opción | Descripción | Costo mensual | Costo por 1M combinado | Costo | Calidad | Latencia | Velocidad | Ponderado |
|---|---|---|---|---|---|---|---|---|
| A | API Alfa Estándar | USD 652.80 | USD 1.1333 | 69.5 | 91.1 | 100.0 | 100.0 | **85.1** |
| B | API Beta Media | USD 453.60 | USD 0.7875 | 100.0 | 86.7 | 66.7 | 77.8 | **87.7** |
| C | API Alfa Pro | USD 2,448.00 | USD 4.2500 | 18.5 | 100.0 | 50.0 | 66.7 | **54.9** |
| D | Autoalojado (nodo de 8 GPU) | USD 23,520.00 | USD 40.8333 | 1.9 | 88.9 | 75.0 | 55.6 | **47.0** |

Autoalojado: costo a plena carga USD 0.1667 por millón, capacidad 105,120,000,000 tokens al mes, utilización 0.55 %, equilibrio en 20,752,941,176 tokens al mes. Recomendación razonable: **B** si el negocio acepta 4 puntos menos de calidad, o **A** si la calidad pesa más; **D** solo con un volumen decenas de veces mayor.

**Entregable:** Libro `Demo03_Matriz_Costo_Rendimiento_[INICIALES].xlsx` con la matriz ponderada, el análisis del autoalojado y la recomendación.

## Resumen

- El costo por millón de tokens combinado permite comparar opciones de API y autoalojadas con el volumen real.
- En autoalojado, el costo por token depende de la utilización: a baja ocupación, la GPU cuesta lo mismo y produce pocos tokens.
- Calidad, latencia, velocidad y costo se mueven juntos; un modelo más grande no siempre conviene.
- Los pesos de la matriz expresan prioridades de negocio y deben probarse con sensibilidad.

## Solución de problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| La opción D muestra #N/A en B5 | Se copió la fórmula de API en la fila 5 | Usar la fórmula del autoalojado que suma horas de nodo y operación fija. |
| Puntajes mayores que 100 | Se invirtió el cociente en costo o latencia | En criterios donde menor es mejor, usar MIN(...)/valor. |
| El ponderado no cambia al editar pesos | Las referencias a la fila 6 no son absolutas | Usar `$D$6`, `$E$6`, `$F$6` y `$G$6`. |

## Recursos opcionales y referencias

- [NVIDIA: economía de la inferencia y costo por millón de tokens](https://blogs.nvidia.com/blog/ai-inference-economics/)
- [Artificial Analysis: comparativa independiente de precio, velocidad y latencia de modelos](https://artificialanalysis.ai/)
- [OpenAI: precios de la API](https://openai.com/api/pricing/)
- [Anthropic: precios de la API de Claude](https://docs.anthropic.com/en/docs/about-claude/pricing)
- [Google: precios de la API de Gemini](https://ai.google.dev/gemini-api/docs/pricing)

---

[⬅ Anterior: Demostración 2]({{ '/lab2/lab2/' | relative_url }}) · [Inicio]({{ '/' | relative_url }}) · [Siguiente: Demostración 4 ➡]({{ '/lab4/lab4/' | relative_url }})
