---
course_id: kntraitokenfund
lab_id: l007
tracking: true
position: 7
layout: lab
title: "Demostración 7. Diagnosticar desperdicios y cuantificar oportunidades de reducción de costos, considerando el efecto rebote y el valor del consumo adicional"
permalink: /lab7/lab7/
duration: "75 minutos"
slug: lab7
lab_number: 7
prev: /lab6/lab6/
next: /lab8/lab8/
---

**Módulo 4. Eficiencia y gobernanza del consumo de IA**

## Objetivo de la demostración:

Al finalizar la demostración, serás capaz de:

- Identificar fuentes de desperdicio: contexto excesivo, reintentos y llamadas innecesarias.
- Cuantificar el ahorro de palancas de optimización: caché, selección de modelo, resumen de contexto y lotes.
- Calcular el efecto rebote (paradoja de Jevons) cuando la eficiencia aumenta la demanda.
- Distinguir el consumo adicional que genera valor del tokenmaxxing, que solo aumenta el volumen.

**Descripción:** El gateway de AURA registró en noviembre un gasto de USD 1,267.97, más que la línea base de la Demostración 2, porque AURA Atiende reintenta el 6 % de sus llamadas. FinOps y Arquitectura revisaron el registro y encontraron seis hallazgos. En esta demostración cuantificarás el ahorro de cada palanca, aplicadas en cadena para no contarlo dos veces, y después medirás qué pasa cuando AURA Atiende, ya más barato, se extiende a WhatsApp y su volumen crece 40 %.

## Objetivo Visual

Actividades de la demostración y su duración:

```mermaid
flowchart TD
    I(["Inicio"])
    I --> T1["Tarea 1<br/>Revisar el uso observado y los hallazgos<br/>⏱️ 10 min"]
    T1 --> T2["Tarea 2<br/>Calcular el costo observado y las palancas de AURA Atiende<br/>⏱️ 15 min"]
    T2 --> T3["Tarea 3<br/>Calcular las palancas de AURA Consulta y AURA Resume<br/>⏱️ 20 min"]
    T3 --> T4["Tarea 4<br/>Calcular el efecto rebote<br/>⏱️ 15 min"]
    T4 --> T5["Tarea 5<br/>Evaluar el valor del consumo adicional<br/>⏱️ 15 min"]
    T5 --> F(["Ahorro cuantificado y efecto rebote evaluado contra el valor"])
    classDef t fill:#e8f0fe,stroke:#1f4e79,color:#1f2a44
    classDef f fill:#fff4ce,stroke:#b08900,color:#1f2a44
    class T1,T2,T3,T4,T5 t
    class F f
```

Efecto rebote: la eficiencia baja el costo unitario, lo que habilita más uso.

```mermaid
flowchart TD
    A["Optimización<br/>menos tokens por resultado"] --> B["Costo por resultado<br/>más bajo"]
    B --> C["Nuevos usos y canales<br/>WhatsApp, más horarios"]
    C --> D["Más solicitudes<br/>y más tokens"]
    D --> E{"¿El consumo adicional<br/>genera valor?"}
    E -- "Sí: más resultados válidos" --> F["Consumo productivo"]
    E -- "No: solo más volumen" --> G["Tokenmaxxing<br/>y desperdicio"]
    style F fill:#e2f0d9,stroke:#548235
    style G fill:#fde2e2,stroke:#c00000
```

## Duración aproximada:

- 75 minutos.

## Tabla de ayuda:

Utiliza esta información durante la demostración.

| Dato | Valor |
|---|---|
| Caso del curso | Grupo AURA (empresa ficticia de servicios financieros) con tres casos de IA: AURA Atiende, AURA Resume y AURA Consulta |
| Archivo de trabajo | `Demo07_Desperdicio_y_Rebote.xlsx` |
| Gasto observado | USD 1,267.97 al mes (UC1 USD 691.97, UC2 USD 384.00, UC3 USD 192.00) |
| Tarifa de caché | Alfa Estándar: entrada en caché a 0.08 USD por millón (10 % del precio de entrada) |
| Procesamiento por lotes | 50 % de descuento con entrega en un plazo de hasta 24 h |
| Regla de cálculo | Las palancas de un mismo caso se aplican en cadena: el costo después de una es el costo antes de la siguiente |
| Valor de una conversación resuelta | USD 1.20 (costo evitado de agente humano) |

## Entorno de laboratorio

| Elemento | Detalle |
|---|---|
| Herramienta | Microsoft Excel para Microsoft 365 o Excel 2021 en español. Alternativa: Excel para la web o Google Sheets. |
| Separador de argumentos | Coma (`,`), como en la configuración regional de México. Si tu Excel usa punto y coma (`;`), sustituye cada coma de las fórmulas. |
| Nombres de funciones | Las fórmulas usan los nombres en español. En Excel en inglés: `BUSCARV`=`VLOOKUP`, `SUMA`=`SUM`, `SI`=`IF`, `SUMAR.SI`=`SUMIF`, `CONTAR.SI.CONJUNTO`=`COUNTIFS`, `SUMAPRODUCTO`=`SUMPRODUCT`, `FALSO`=`FALSE`. |
| Datos | Empresa, proveedores, modelos y tarifas ficticios y de ejemplo. No se contratan servicios de IA ni se usan claves de API. |
| Celdas de trabajo | Las celdas con fondo amarillo del libro son las que completas. No cambies los nombres de las hojas, porque las fórmulas los usan. |

## Recursos

- [Demo07_Desperdicio_y_Rebote.xlsx]({{ '/Capitulo04/recursos/Demo07_Desperdicio_y_Rebote.xlsx' | relative_url }}): uso observado, hallazgos, palancas y efecto rebote.

## Instrucciones

## Tarea 1. Revisar el uso observado y los hallazgos (10 min)

**Objetivo:** Relacionar cada hallazgo con su fuente de desperdicio y con el caso de uso afectado.

**Por qué:** No todo el gasto adicional es desperdicio; hay que distinguir reintentos y contexto innecesario de uso legítimo.


{% assign tracking_task_id = "t001" %}

- {% include step_label.html id="s001" %} Descargar y abrir [Demo07_Desperdicio_y_Rebote.xlsx]({{ '/Capitulo04/recursos/Demo07_Desperdicio_y_Rebote.xlsx' | relative_url }}).

- {% include step_label.html id="s002" %} Leer la hoja `Hallazgos` y escribir en la columna D la fuente de desperdicio o la palanca de cada uno.

- **Categorías:** reintentos, contexto excesivo, llamadas innecesarias, selección de modelo, caché, procesamiento por lotes.

**Al terminar esta tarea debes tener:**

- ✔ Seis hallazgos clasificados.

---

## Tarea 2. Calcular el costo observado y las palancas de AURA Atiende (15 min)

**Objetivo:** Completar las filas P1, P2 y P3 de la hoja `Palancas`.

**Por qué:** Las tres palancas afectan al mismo caso; si se calculan por separado sobre el costo observado, el ahorro total se sobreestima.


{% assign tracking_task_id = "t002" %}

- {% include step_label.html id="s003" %} En la hoja `Palancas`, escribir las siguientes fórmulas:

```text
C2  =Uso_Observado!D2*(1+Uso_Observado!E2)*(Uso_Observado!F2*Tarifas!C3+Uso_Observado!G2*Tarifas!E3)/1000000
D2  =Uso_Observado!D2*(1+0.01)*(Uso_Observado!F2*Tarifas!C3+Uso_Observado!G2*Tarifas!E3)/1000000
C3  =D2
D3  =Uso_Observado!D2*1.01*((Uso_Observado!F2-(Uso_Observado!I2-500))*Tarifas!C3+Uso_Observado!G2*Tarifas!E3)/1000000
C4  =D3
D4  =Uso_Observado!D2*1.01*((Uso_Observado!F2-(Uso_Observado!I2-500)-Uso_Observado!H2)*Tarifas!C3+Uso_Observado!H2*Tarifas!D3+Uso_Observado!G2*Tarifas!E3)/1000000
```

- {% include step_label.html id="s004" %} Comprobar: costo observado de AURA Atiende USD 691.97; después de las tres palancas USD 383.96.

- **Qué verás:** la caché del prompt de sistema ahorra más que eliminar reintentos, porque afecta a todas las llamadas.

**Al terminar esta tarea debes tener:**

- ✔ P1, P2 y P3 calculadas en cadena.

---

## Tarea 3. Calcular las palancas de AURA Consulta y AURA Resume (20 min)

**Objetivo:** Completar P4, P5 y P6, las columnas E y F y la fila Total.

**Por qué:** Cada caso tiene palancas distintas: la caché de respuestas evita llamadas, la selección de modelo baja la tarifa y los lotes aplican un descuento por aceptar más latencia.


{% assign tracking_task_id = "t003" %}

- {% include step_label.html id="s005" %} En la hoja `Palancas`, escribir las siguientes fórmulas:

```text
C5  =Uso_Observado!D4*(Uso_Observado!F4*Tarifas!C3+Uso_Observado!G4*Tarifas!E3)/1000000
D5  =C5*(1-0.15)
C6  =Uso_Observado!D3*(Uso_Observado!F3*Tarifas!C2+Uso_Observado!G3*Tarifas!E2)/1000000
D6  =Uso_Observado!D3*0.6*(Uso_Observado!F3*Tarifas!C3+Uso_Observado!G3*Tarifas!E3)/1000000+Uso_Observado!D3*0.4*(Uso_Observado!F3*Tarifas!C2+Uso_Observado!G3*Tarifas!E2)/1000000
C7  =D6
D7  =C7*0.5
```

- {% include step_label.html id="s006" %} En la hoja `Palancas`, escribir las siguientes fórmulas:

```text
E2  =C2-D2
F2  =E2/($C$2+$C$5+$C$6)
```

- **Copiar:** copiar E2:F2 hasta la fila 7.

- {% include step_label.html id="s007" %} En la fila 8 (Total):

```text
C8  =C2+C5+C6
D8  =D4+D5+D7
E8  =SUMA(E2:E7)
F8  =SUMA(F2:F7)
```

- {% include step_label.html id="s008" %} Comprobar: ahorro total USD 613.29 al mes (48.4 % del gasto observado); costo optimizado USD 654.68.

- **Si no ocurre así:** revisar que C3, C4 y C7 tomen el costo después de la palanca anterior.

**Al terminar esta tarea debes tener:**

- ✔ Seis palancas cuantificadas.
- ✔ Ahorro total de USD 613.29 al mes.

---

## Tarea 4. Calcular el efecto rebote (15 min)

**Objetivo:** Completar las celdas B4 a B6 de la hoja `Rebote`.

**Por qué:** Con AURA Atiende 45 % más barato por resultado, el área de Atención decidió habilitarlo en WhatsApp; la eficiencia aumenta la demanda (paradoja de Jevons).


{% assign tracking_task_id = "t004" %}

- {% include step_label.html id="s009" %} En la hoja `Rebote`, escribir las siguientes fórmulas:

```text
B4  =Palancas!D4*(1+B2)
B5  =B4+Palancas!D5+Palancas!D7
B6  =Palancas!C8-B5
```

- {% include step_label.html id="s010" %} Comprobar: con el rebote, el costo optimizado sube a USD 808.27 y el ahorro neto baja a USD 459.70 (36.3 %).

- **Qué verás:** el rebote se come una cuarta parte del ahorro, pero el gasto sigue por debajo del observado.

**Al terminar esta tarea debes tener:**

- ✔ Costo con rebote y ahorro neto calculados.

---

## Tarea 5. Evaluar el valor del consumo adicional (15 min)

**Objetivo:** Completar B7 a B9 de `Rebote` y escribir si el consumo adicional es productivo o tokenmaxxing.

**Por qué:** Más tokens no es malo si producen más resultados válidos con un valor mayor que su costo; es tokenmaxxing cuando el volumen crece sin resultados.


{% assign tracking_task_id = "t005" %}

- {% include step_label.html id="s011" %} En la hoja `Rebote`, escribir las siguientes fórmulas:

```text
B7  =Uso_Observado!D2/4*0.7*B2
B8  =B4-Palancas!D4
B9  =B7*B3
```

- {% include step_label.html id="s012" %} Comparar el costo adicional (USD 153.58) con el valor adicional (USD 20,160.00) y escribir la conclusión en A11.

- **Indicador de control:** costo por conversación resuelta. Si el volumen sube y este indicador también sube, el consumo adicional no está generando valor.

- {% include step_label.html id="s013" %} Guardar como `Demo07_Desperdicio_y_Rebote_[INICIALES].xlsx`.

**Al terminar esta tarea debes tener:**

- ✔ Valor adicional frente a costo adicional.
- ✔ Conclusión sobre consumo productivo o tokenmaxxing.

---

### Resultado esperado

Ahorro mensual esperado por palanca (aplicadas en cadena):

| ID | Palanca | Ahorro mensual | % del gasto observado |
|---|---|---|---|
| P1 | Reintentos de UC1: de 6 % a 1 % | USD 32.64 | 2.6 % |
| P2 | Historial de UC1: de 1 200 a 500 tokens por turno (resumen) | USD 135.74 | 10.7 % |
| P3 | Caché del prompt de sistema de UC1 (800 tokens) | USD 139.62 | 11.0 % |
| P4 | Caché de respuestas para el 15 % de preguntas repetidas de UC3 | USD 28.80 | 2.3 % |
| P5 | UC2: 60 % de contratos simples con Alfa Estándar | USD 168.96 | 13.3 % |
| P6 | UC2: procesamiento por lotes nocturno (50 %) | USD 107.52 | 8.5 % |
| **Total** |  | **USD 613.29** | **48.4 %** |

Gasto observado USD 1,267.97; optimizado USD 654.68; con rebote USD 808.27; ahorro neto USD 459.70. El rebote agrega 16,800 conversaciones resueltas al mes con un costo adicional de USD 153.58 y un valor de USD 20,160.00: el consumo adicional es **productivo**. El costo por conversación resuelta baja de USD 0.0165 a USD 0.0091.

**Entregable:** Libro `Demo07_Desperdicio_y_Rebote_[INICIALES].xlsx` con las seis palancas cuantificadas, el efecto rebote y la conclusión sobre el valor del consumo adicional.

## Resumen

- Las principales fuentes de desperdicio son el contexto excesivo, los reintentos y las llamadas que podrían evitarse con caché.
- Las palancas de un mismo caso se aplican en cadena para no contar dos veces el ahorro.
- La paradoja de Jevons explica por qué la eficiencia puede aumentar el gasto total: baja el costo unitario y habilita más uso.
- El consumo adicional se juzga por su valor: es productivo si genera resultados válidos que valen más que su costo; si solo aumenta el volumen, es tokenmaxxing.

## Solución de problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| El ahorro total supera el gasto observado | Las palancas se calcularon sobre el mismo costo base | Encadenar: C3 = D2, C4 = D3, C7 = D6. |
| P3 no ahorra nada | Se usó la tarifa de entrada en lugar de la de caché | Usar `Tarifas!D3` para los 800 tokens del prompt de sistema. |
| Conversaciones adicionales en cero | B2 de `Rebote` vacío | Confirmar que B2 contiene 40 %. |

## Recursos opcionales y referencias

- [Paradoja de Jevons (efecto rebote de la eficiencia)](https://es.wikipedia.org/wiki/Paradoja_de_Jevons)
- [IBM: ¿qué es el tokenmaxxing? (2026)](https://www.ibm.com/think/topics/tokenmaxxing)
- [Anthropic: almacenamiento en caché de prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [OpenAI: Batch API con 50 % de descuento y entrega en 24 h](https://platform.openai.com/docs/guides/batch)
- [FinOps Foundation: FinOps for AI](https://www.finops.org/topic/finops-for-ai/)

---

[⬅ Anterior: Demostración 6]({{ '/lab6/lab6/' | relative_url }}) · [Inicio]({{ '/' | relative_url }}) · [Siguiente: Demostración 8 ➡]({{ '/lab8/lab8/' | relative_url }})
