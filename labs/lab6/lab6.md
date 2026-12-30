---
course_id: kntraitokenfund
lab_id: l006
tracking: true
position: 6
layout: lab
title: "Demostración 6. Construir pronósticos base, crecimiento y pico con análisis de sensibilidad"
permalink: /lab6/lab6/
duration: "75 minutos"
slug: lab6
lab_number: 6
prev: /lab5/lab5/
next: /lab7/lab7/
---

**Módulo 3. Consumo de tokens, tarifas y pronósticos**

## Objetivo de la demostración:

Al finalizar la demostración, serás capaz de:

- Proyectar 12 meses de costo con un escenario base y uno de crecimiento a partir de la línea base.
- Incorporar un pico estacional que afecta a un solo caso de uso.
- Medir con un análisis de sensibilidad qué supuesto mueve más el costo anual.
- Comunicar un rango de presupuesto en lugar de una cifra única.

**Descripción:** Finanzas pide el presupuesto de IA de 2027 para AURA. La línea base actual es de USD 1,228.80 al mes (Demostración 2). Producto espera un crecimiento de 3 % mensual, pero si la adopción se acelera podría llegar a 8 %, y en noviembre la campaña de fin de año multiplica por 2.5 la demanda de AURA Atiende. En esta demostración construirás tres escenarios y un análisis de sensibilidad para presentar un rango defendible.

## Objetivo Visual

Actividades de la demostración y su duración:

```mermaid
flowchart TD
    I(["Inicio"])
    I --> T1["Tarea 1<br/>Revisar la línea base y los supuestos<br/>⏱️ 10 min"]
    T1 --> T2["Tarea 2<br/>Construir el escenario base<br/>⏱️ 15 min"]
    T2 --> T3["Tarea 3<br/>Construir los escenarios de crecimiento y de pico<br/>⏱️ 20 min"]
    T3 --> T4["Tarea 4<br/>Realizar el análisis de sensibilidad<br/>⏱️ 20 min"]
    T4 --> T5["Tarea 5<br/>Preparar el rango de presupuesto<br/>⏱️ 10 min"]
    T5 --> F(["Pronóstico de 12 meses en tres escenarios con sensibilidad"])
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
| Archivo de trabajo | `Demo06_Pronosticos_Sensibilidad.xlsx` |
| Línea base mensual | USD 1,228.80; AURA Atiende USD 652.80 |
| Crecimiento compuesto | Costo del mes n = línea base × (1 + tasa) ^ n, con n de 0 a 11 |
| Escenario de pico | Crecimiento + en noviembre, AURA Atiende × 2.5 (se suma 1.5 veces su costo del mes) |
| Peso de entrada y salida | Entrada 68.8 % y salida 31.2 % del costo base |
| Variación de sensibilidad | ± 20 % sobre cada factor, uno a la vez |

## Entorno de laboratorio

| Elemento | Detalle |
|---|---|
| Herramienta | Microsoft Excel para Microsoft 365 o Excel 2021 en español. Alternativa: Excel para la web o Google Sheets. |
| Separador de argumentos | Coma (`,`), como en la configuración regional de México. Si tu Excel usa punto y coma (`;`), sustituye cada coma de las fórmulas. |
| Nombres de funciones | Las fórmulas usan los nombres en español. En Excel en inglés: `BUSCARV`=`VLOOKUP`, `SUMA`=`SUM`, `SI`=`IF`, `SUMAR.SI`=`SUMIF`, `CONTAR.SI.CONJUNTO`=`COUNTIFS`, `SUMAPRODUCTO`=`SUMPRODUCT`, `FALSO`=`FALSE`. |
| Datos | Empresa, proveedores, modelos y tarifas ficticios y de ejemplo. No se contratan servicios de IA ni se usan claves de API. |
| Celdas de trabajo | Las celdas con fondo amarillo del libro son las que completas. No cambies los nombres de las hojas, porque las fórmulas los usan. |

## Recursos

- [Demo06_Pronosticos_Sensibilidad.xlsx]({{ '/Capitulo03/recursos/Demo06_Pronosticos_Sensibilidad.xlsx' | relative_url }}): línea base, supuestos, pronóstico y sensibilidad.

## Instrucciones

## Tarea 1. Revisar la línea base y los supuestos (10 min)

**Objetivo:** Confirmar los valores de partida y los supuestos de cada escenario.

**Por qué:** Un pronóstico hereda los errores de su línea base; hay que validarla antes de proyectarla.


{% assign tracking_task_id = "t001" %}

- {% include step_label.html id="s001" %} Descargar y abrir [Demo06_Pronosticos_Sensibilidad.xlsx]({{ '/Capitulo03/recursos/Demo06_Pronosticos_Sensibilidad.xlsx' | relative_url }}).

- {% include step_label.html id="s002" %} Comparar la hoja `Linea_Base` con tu resultado de la Demostración 2: total USD 1,228.80.

- **Qué verás:** la fila Total separa costo de entrada y de salida, que se usan en la sensibilidad.

**Al terminar esta tarea debes tener:**

- ✔ Línea base confirmada.

---

## Tarea 2. Construir el escenario base (15 min)

**Objetivo:** Completar la columna C de `Pronostico` con 12 meses al 3 % mensual.

**Por qué:** El escenario base es la referencia contra la que se comparan los demás.


{% assign tracking_task_id = "t002" %}

- {% include step_label.html id="s003" %} En la hoja `Pronostico`, escribir las siguientes fórmulas:

```text
C2  =Linea_Base!$C$5*(1+Supuestos!$B$2)^B2
```

- **Copiar:** copiar C2 hasta C13 (diciembre).

- {% include step_label.html id="s004" %} En C14 calcular el total anual:

```text
C14  =SUMA(C2:C13)
```

- **Comprobar:** total anual base USD 17,439.17; diciembre USD 1,700.95.

**Al terminar esta tarea debes tener:**

- ✔ Doce meses del escenario base.
- ✔ Total anual de USD 17,439.17.

---

## Tarea 3. Construir los escenarios de crecimiento y de pico (20 min)

**Objetivo:** Completar las columnas D, E y F de `Pronostico`.

**Por qué:** El pico de noviembre solo afecta a AURA Atiende; aplicarlo al total exageraría el presupuesto.


{% assign tracking_task_id = "t003" %}

- {% include step_label.html id="s005" %} En la hoja `Pronostico`, escribir las siguientes fórmulas:

```text
D2  =Linea_Base!$C$5*(1+Supuestos!$B$3)^B2
E2  =Linea_Base!$C$2*(1+Supuestos!$B$3)^B2
F2  =D2+SI(A2=Supuestos!$B$4,E2*(Supuestos!$B$5-1),0)
```

- **Copiar:** seleccionar D2:F2 y copiar hasta la fila 13.

- {% include step_label.html id="s006" %} Calcular los totales anuales:

```text
D14  =SUMA(D2:D13)
F14  =SUMA(F2:F13)
```

- {% include step_label.html id="s007" %} Comprobar: crecimiento USD 23,319.09 al año; pico USD 25,433.11; noviembre del pico USD 4,766.91.

- **Opcional:** insertar un gráfico de líneas con las columnas C, D y F para mostrar los tres escenarios.

**Al terminar esta tarea debes tener:**

- ✔ Tres escenarios completos.
- ✔ Gráfico comparativo (opcional).

---

## Tarea 4. Realizar el análisis de sensibilidad (20 min)

**Objetivo:** Completar la hoja `Sensibilidad` con el efecto anual de ± 20 % en cinco factores.

**Por qué:** La sensibilidad indica qué supuesto vigilar: si un factor mueve mucho el costo, necesita un control o un indicador propio.


{% assign tracking_task_id = "t004" %}

- {% include step_label.html id="s008" %} En la hoja `Sensibilidad`, escribir las siguientes fórmulas:

```text
B2  =Pronostico!$D$14*(1+Supuestos!$B$6)
C2  =Pronostico!$D$14*(1-Supuestos!$B$6)
B3  =Pronostico!$D$14*(1+Supuestos!$B$6*Linea_Base!$D$5/Linea_Base!$C$5)
C3  =Pronostico!$D$14*(1-Supuestos!$B$6*Linea_Base!$D$5/Linea_Base!$C$5)
B4  =Pronostico!$D$14*(1+Supuestos!$B$6*Linea_Base!$E$5/Linea_Base!$C$5)
C4  =Pronostico!$D$14*(1-Supuestos!$B$6*Linea_Base!$E$5/Linea_Base!$C$5)
B5  =Pronostico!$D$14*(1+Supuestos!$B$6)
C5  =Pronostico!$D$14*(1-Supuestos!$B$6)
B6  =Linea_Base!$C$5*((1+Supuestos!$B$3*(1+Supuestos!$B$6))^12-1)/(Supuestos!$B$3*(1+Supuestos!$B$6))
C6  =Linea_Base!$C$5*((1+Supuestos!$B$3*(1-Supuestos!$B$6))^12-1)/(Supuestos!$B$3*(1-Supuestos!$B$6))
```

- {% include step_label.html id="s009" %} En la hoja `Sensibilidad`, escribir las siguientes fórmulas:

```text
D2  =B2-Pronostico!$D$14
E2  =C2-Pronostico!$D$14
F2  =D2-E2
```

- **Copiar:** copiar D2:F2 hasta la fila 6.

- {% include step_label.html id="s010" %} Ordenar la tabla de mayor a menor rango (**Datos > Ordenar** por la columna F) para obtener un diagrama de tornado en forma de tabla.

- **Qué verás:** volumen y precio empatan en primer lugar; los tokens de entrada pesan más del doble que los de salida porque representan 69 % del costo.

**Al terminar esta tarea debes tener:**

- ✔ Sensibilidad de los cinco factores.
- ✔ Factores ordenados por rango.

---

## Tarea 5. Preparar el rango de presupuesto (10 min)

**Objetivo:** Escribir el rango de presupuesto recomendado y los dos supuestos que deben vigilarse.

**Por qué:** Un rango con supuestos explícitos es más honesto que una cifra única, y permite acordar alertas.


{% assign tracking_task_id = "t005" %}

- {% include step_label.html id="s011" %} En la hoja `Pronostico`, debajo de la tabla, escribir el rango (mínimo: base; esperado: crecimiento; máximo: pico + 20 % de volumen) y los dos supuestos más sensibles.

- {% include step_label.html id="s012" %} Guardar como `Demo06_Pronosticos_Sensibilidad_[INICIALES].xlsx`.

**Al terminar esta tarea debes tener:**

- ✔ Rango de presupuesto escrito.
- ✔ Libro guardado.

---

### Resultado esperado

Pronóstico mensual esperado (USD):

| Mes | Base (3 %) | Crecimiento (8 %) | Pico |
|---|---|---|---|
| Ene | USD 1,228.80 | USD 1,228.80 | USD 1,228.80 |
| Feb | USD 1,265.66 | USD 1,327.10 | USD 1,327.10 |
| Mar | USD 1,303.63 | USD 1,433.27 | USD 1,433.27 |
| Abr | USD 1,342.74 | USD 1,547.93 | USD 1,547.93 |
| May | USD 1,383.03 | USD 1,671.77 | USD 1,671.77 |
| Jun | USD 1,424.52 | USD 1,805.51 | USD 1,805.51 |
| Jul | USD 1,467.25 | USD 1,949.95 | USD 1,949.95 |
| Ago | USD 1,511.27 | USD 2,105.95 | USD 2,105.95 |
| Sep | USD 1,556.61 | USD 2,274.42 | USD 2,274.42 |
| Oct | USD 1,603.31 | USD 2,456.38 | USD 2,456.38 |
| Nov | USD 1,651.40 | USD 2,652.89 | USD 4,766.91 |
| Dic | USD 1,700.95 | USD 2,865.12 | USD 2,865.12 |
| **Total anual** | **USD 17,439.17** | **USD 23,319.09** | **USD 25,433.11** |

Sensibilidad sobre el escenario de crecimiento (USD por año):

| Factor | Costo con +20 % | Costo con -20 % | Rango |
|---|---|---|---|
| Volumen de solicitudes | USD 27,982.91 | USD 18,655.27 | USD 9,327.64 |
| Tokens de entrada por solicitud | USD 26,525.47 | USD 20,112.72 | USD 6,412.75 |
| Tokens de salida por solicitud | USD 24,776.54 | USD 21,861.65 | USD 2,914.89 |
| Precio por millón de tokens | USD 27,982.91 | USD 18,655.27 | USD 9,327.64 |
| Tasa de crecimiento mensual (8 % ± 20 %) | USD 25,653.57 | USD 21,220.41 | USD 4,433.15 |

Rango de presupuesto razonable: de USD 17,439.17 (base) a USD 30,519.73 (pico con 20 % más de volumen).

**Entregable:** Libro `Demo06_Pronosticos_Sensibilidad_[INICIALES].xlsx` con los tres escenarios, la sensibilidad ordenada y el rango de presupuesto.

## Resumen

- El crecimiento compuesto se modela con línea base × (1 + tasa) ^ n.
- Los picos estacionales deben aplicarse solo al caso de uso que los provoca.
- La sensibilidad de un factor depende de su peso en el costo: los tokens de entrada pesan más si dominan la factura.
- Un presupuesto de IA se presenta como rango, con supuestos y alertas acordadas.

## Solución de problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| Todos los meses dan el mismo valor | La columna B (número de mes) no se usa en el exponente | Usar `^B2` y copiar hacia abajo sin fijar la fila. |
| El pico se aplica a todos los meses | La comparación del mes falla | Comprobar que Supuestos!B4 contiene exactamente `Nov`. |
| Error #¡DIV/0! en la sensibilidad | Celda de supuesto vacía | Revisar que Supuestos!B3 y B6 tengan valores. |

## Recursos opcionales y referencias

- [Microsoft: análisis de hipótesis y tablas de datos en Excel](https://support.microsoft.com/es-es/office/introducci%C3%B3n-a-los-an%C3%A1lisis-de-hip%C3%B3tesis-22bffa5f-e891-4acc-bf7c-3b4c3c4fd2b3)
- [FinOps Foundation: FinOps for AI](https://www.finops.org/topic/finops-for-ai/)
- [FinOps Foundation: FOCUS 1.5, facturación de modelos de IA (diciembre de 2026)](https://www.finops.org/insights/introducing-focus-1-5/)

---

[⬅ Anterior: Demostración 5]({{ '/lab5/lab5/' | relative_url }}) · [Inicio]({{ '/' | relative_url }}) · [Siguiente: Demostración 7 ➡]({{ '/lab7/lab7/' | relative_url }})
