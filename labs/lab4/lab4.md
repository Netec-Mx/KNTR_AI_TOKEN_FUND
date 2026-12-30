---
course_id: kntraitokenfund
lab_id: l004
tracking: true
position: 4
layout: lab
title: "Demostración 4. Dimensionar capacidad para cargas variables y justificar la alternativa seleccionada"
permalink: /lab4/lab4/
duration: "75 minutos"
slug: lab4
lab_number: 4
prev: /lab3/lab3/
next: /lab5/lab5/
---

**Módulo 2. Producción de IA: capacidad, rendimiento y costos**

## Objetivo de la demostración:

Al finalizar la demostración, serás capaz de:

- Convertir un perfil horario de solicitudes en tokens por minuto (TPM) y localizar el pico.
- Comparar pago por uso, capacidad reservada y un esquema híbrido en meses normales y con campaña.
- Calcular el excedente que se envía a pago por uso y la utilización de la capacidad reservada.
- Justificar la alternativa con costo, riesgo de rechazo y utilización.

**Descripción:** AURA Atiende se extenderá a toda la región y pasará a 80,000 solicitudes diarias de 2,400 tokens cada una. La demanda no es uniforme: hay horas pico y cuatro días de campaña al mes en los que la demanda se triplica. El proveedor ofrece pago por uso con un límite de 1,000,000 tokens por minuto sin garantía de latencia, o unidades reservadas de 100,000 tokens por minuto garantizados a USD 2,000 al mes, un esquema similar a las unidades de rendimiento aprovisionado de Azure OpenAI o Amazon Bedrock. En esta demostración dimensionarás la capacidad y justificarás la alternativa.

## Objetivo Visual

Actividades de la demostración y su duración:

```mermaid
flowchart TD
    I(["Inicio"])
    I --> T1["Tarea 1<br/>Revisar la demanda y las opciones<br/>⏱️ 10 min"]
    T1 --> T2["Tarea 2<br/>Calcular el perfil de tokens por minuto<br/>⏱️ 20 min"]
    T2 --> T3["Tarea 3<br/>Calcular el costo de cada alternativa<br/>⏱️ 20 min"]
    T3 --> T4["Tarea 4<br/>Evaluar el riesgo de cada alternativa<br/>⏱️ 15 min"]
    T4 --> T5["Tarea 5<br/>Justificar la alternativa seleccionada<br/>⏱️ 10 min"]
    T5 --> F(["Alternativa de capacidad elegida y justificada"])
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
| Archivo de trabajo | `Demo04_Capacidad_Cargas_Variables.xlsx` |
| Tokens por minuto (TPM) | Solicitudes en la hora × tokens por solicitud / 60 |
| Costo combinado de pago por uso | USD 1.1333 por millón de tokens (AURA Atiende con Alfa Estándar) |
| Unidad reservada | 100,000 TPM garantizados por USD 2,000 al mes |
| Campaña | 4 días al mes con demanda × 3 |
| Excedente | Tokens por minuto por encima de la capacidad reservada × 60 minutos |

## Entorno de laboratorio

| Elemento | Detalle |
|---|---|
| Herramienta | Microsoft Excel para Microsoft 365 o Excel 2021 en español. Alternativa: Excel para la web o Google Sheets. |
| Separador de argumentos | Coma (`,`), como en la configuración regional de México. Si tu Excel usa punto y coma (`;`), sustituye cada coma de las fórmulas. |
| Nombres de funciones | Las fórmulas usan los nombres en español. En Excel en inglés: `BUSCARV`=`VLOOKUP`, `SUMA`=`SUM`, `SI`=`IF`, `SUMAR.SI`=`SUMIF`, `CONTAR.SI.CONJUNTO`=`COUNTIFS`, `SUMAPRODUCTO`=`SUMPRODUCT`, `FALSO`=`FALSE`. |
| Datos | Empresa, proveedores, modelos y tarifas ficticios y de ejemplo. No se contratan servicios de IA ni se usan claves de API. |
| Celdas de trabajo | Las celdas con fondo amarillo del libro son las que completas. No cambies los nombres de las hojas, porque las fórmulas los usan. |

## Recursos

- [Demo04_Capacidad_Cargas_Variables.xlsx]({{ '/Capitulo02/recursos/Demo04_Capacidad_Cargas_Variables.xlsx' | relative_url }}): supuestos, perfil horario y opciones de capacidad.

## Instrucciones

## Tarea 1. Revisar la demanda y las opciones (10 min)

**Objetivo:** Identificar los supuestos de demanda y las cuatro alternativas de capacidad.

**Por qué:** Dimensionar para el promedio provoca rechazos en el pico; dimensionar para el pico de campaña deja capacidad ociosa la mayor parte del mes.


{% assign tracking_task_id = "t001" %}

- {% include step_label.html id="s001" %} Descargar y abrir [Demo04_Capacidad_Cargas_Variables.xlsx]({{ '/Capitulo02/recursos/Demo04_Capacidad_Cargas_Variables.xlsx' | relative_url }}).

- {% include step_label.html id="s002" %} Revisar las hojas `Supuestos`, `Perfil_Horario` y `Opciones`.

- **Qué verás:** el perfil horario reparte el 100 % de las solicitudes del día; la hora 9 concentra el 9 %.

**Al terminar esta tarea debes tener:**

- ✔ Supuestos identificados.
- ✔ Cuatro alternativas entendidas.

---

## Tarea 2. Calcular el perfil de tokens por minuto (20 min)

**Objetivo:** Completar `Perfil_Horario` con solicitudes, TPM normal, TPM de campaña y excedentes sobre 2 unidades.

**Por qué:** La capacidad se contrata en tokens por minuto; la factura se calcula en tokens totales. Hay que pasar de una unidad a otra.


{% assign tracking_task_id = "t002" %}

- {% include step_label.html id="s003" %} En la hoja `Perfil_Horario`, escribir las siguientes fórmulas:

```text
C2  =Supuestos!$B$2*B2
D2  =C2*Supuestos!$B$3/60
E2  =D2*Supuestos!$B$9
F2  =MAX(0,D2-2*Supuestos!$B$7)*60
G2  =MAX(0,E2-2*Supuestos!$B$7)*60
```

- **Copiar:** seleccionar C2:G2 y copiar hasta la fila 25 (hora 23).

- {% include step_label.html id="s004" %} En la fila 26 escribir los totales (en D26 y E26 se calcula el pico, no la suma):

```text
B26  =SUMA(B2:B25)
C26  =SUMA(C2:C25)
D26  =MAX(D2:D25)
E26  =MAX(E2:E25)
F26  =SUMA(F2:F25)
G26  =SUMA(G2:G25)
```

- {% include step_label.html id="s005" %} Comprobar: pico normal 288,000 TPM a la hora 9, pico de campaña 864,000 TPM.

- **Opcional:** insertar un gráfico de líneas con D2:E25 y una línea horizontal en 200 000 TPM (2 unidades).

- {% include step_label.html id="s006" %} Contar las horas en que la demanda supera la capacidad reservada (escribir en I2:I4, con etiquetas en H2:H4):

```text
I2  =CONTAR.SI(D2:D25,">"&2*Supuestos!B7)
I3  =CONTAR.SI(E2:E25,">"&2*Supuestos!B7)
I4  =CONTAR.SI(E2:E25,">"&3*Supuestos!B7)
```

**Al terminar esta tarea debes tener:**

- ✔ TPM normal y de campaña de las 24 horas.
- ✔ 9 horas normales y 15 de campaña por encima de 2 unidades.

---

## Tarea 3. Calcular el costo de cada alternativa (20 min)

**Objetivo:** Completar las columnas C y D de la hoja `Opciones`.

**Por qué:** Cada alternativa paga distinto: pago por uso cobra todos los tokens, la reserva cobra capacidad aunque no se use y el híbrido combina ambos.


{% assign tracking_task_id = "t003" %}

- {% include step_label.html id="s007" %} En la hoja `Opciones`, escribir las siguientes fórmulas:

```text
C2  =Supuestos!B2*Supuestos!B3*Supuestos!B4/1000000*Supuestos!B5
D2  =(Supuestos!B2*Supuestos!B3*(Supuestos!B4-Supuestos!B10)+Supuestos!B2*Supuestos!B3*Supuestos!B9*Supuestos!B10)/1000000*Supuestos!B5
C3  =3*Supuestos!B8
D3  =3*Supuestos!B8
C4  =9*Supuestos!B8
D4  =9*Supuestos!B8
C5  =2*Supuestos!B8+Perfil_Horario!F26*Supuestos!B4/1000000*Supuestos!B5
D5  =2*Supuestos!B8+(Perfil_Horario!F26*(Supuestos!B4-Supuestos!B10)+Perfil_Horario!G26*Supuestos!B10)/1000000*Supuestos!B5
```

- {% include step_label.html id="s008" %} Calcular la utilización de las 2 unidades reservadas en un mes normal (etiqueta en A7):

```text
B7  =(Supuestos!B2*Supuestos!B3*Supuestos!B4-Perfil_Horario!F26*Supuestos!B4)/(2*Supuestos!B7*60*24*Supuestos!B4)
```

- {% include step_label.html id="s009" %} Comprobar el híbrido: USD 4,832.32 en mes normal y USD 6,328.54 con campaña, con utilización de 58.2 %.

- **Importante:** la opción 2 no envía excedente a pago por uso; en campaña rechaza o encola las solicitudes que superan 300 000 TPM.

**Al terminar esta tarea debes tener:**

- ✔ Costo normal y con campaña de las cuatro alternativas.
- ✔ Utilización de la reserva calculada.

---

## Tarea 4. Evaluar el riesgo de cada alternativa (15 min)

**Objetivo:** Completar la columna **Riesgo principal** de `Opciones`.

**Por qué:** La alternativa más barata no sirve si rechaza clientes en el pico o si depende de capacidad compartida sin garantía.


{% assign tracking_task_id = "t004" %}

- {% include step_label.html id="s010" %} Escribir el riesgo principal de cada alternativa en E2:E5.

- **Pistas:** pago por uso llega a 86.4 % del límite en campaña y no garantiza latencia; 3 unidades tienen 13 horas con rechazo en días de campaña; 9 unidades quedan ociosas la mayor parte del mes.

- {% include step_label.html id="s011" %} Agregar una columna F `Utilización o margen` con un dato que respalde cada riesgo.

**Al terminar esta tarea debes tener:**

- ✔ Un riesgo concreto y cuantificado por alternativa.

---

## Tarea 5. Justificar la alternativa seleccionada (10 min)

**Objetivo:** Escribir la justificación de la alternativa elegida y guardar el libro.

**Por qué:** La decisión de capacidad compromete presupuesto fijo; Finanzas y Operaciones necesitan ver costo, riesgo y utilización juntos.


{% assign tracking_task_id = "t005" %}

- {% include step_label.html id="s012" %} En la hoja `Opciones`, debajo de la tabla, escribir la alternativa elegida, su costo esperado anual (8 meses normales y 4 con campaña) y las condiciones para revisarla.

- {% include step_label.html id="s013" %} Guardar como `Demo04_Capacidad_Cargas_Variables_[INICIALES].xlsx`.

**Al terminar esta tarea debes tener:**

- ✔ Justificación con costo anual y condición de revisión.
- ✔ Libro guardado.

---

### Resultado esperado

Valores esperados de la hoja `Opciones` (USD por mes):

| Alternativa | Mes normal | Mes con campaña | Observación |
|---|---|---|---|
| 1. Solo pago por uso | USD 6,528.00 | USD 8,268.80 | Pico de campaña al 86.4 % del límite, sin garantía de latencia |
| 2. 3 unidades reservadas | USD 6,000.00 | USD 6,000.00 | 13 horas con rechazo por día de campaña; utilización normal 44.4 % |
| 3. 9 unidades reservadas | USD 18,000.00 | USD 18,000.00 | Sin rechazos; utilización normal 14.8 % |
| 4. Híbrido: 2 unidades + pago por uso | **USD 4,832.32** | **USD 6,328.54** | Menor costo; utilización 58.2 %; excedente en 9 horas normales |

Perfil: pico normal 288,000 TPM (hora 9), pico de campaña 864,000 TPM. Costo anual del híbrido con 8 meses normales y 4 con campaña: USD 63,972.71. Alternativa recomendada: **híbrido**, porque garantiza la base, absorbe los picos en pago por uso y es la más barata en ambos escenarios.

**Entregable:** Libro `Demo04_Capacidad_Cargas_Variables_[INICIALES].xlsx` con el perfil de TPM, el costo de cada alternativa y la justificación.

## Resumen

- La capacidad se dimensiona en tokens por minuto; la factura se calcula en tokens totales.
- Reservar para el pico de campaña deja la capacidad ociosa la mayor parte del mes; reservar para el promedio provoca rechazos.
- Un esquema híbrido cubre la base con capacidad reservada y el excedente con pago por uso.
- La justificación debe incluir costo, riesgo de rechazo y utilización.

## Solución de problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| Los excedentes salen negativos | Falta MAX(0, …) | El excedente nunca es negativo; usar `MAX(0,D2-2*Supuestos!$B$7)*60`. |
| El total de B26 no es 100 % | Se modificó un porcentaje del perfil | Volver a descargar el libro o revisar la columna B. |
| El costo híbrido es igual al de 2 unidades | F26 y G26 están vacíos | Completar las columnas F y G antes de calcular la opción 4. |

## Recursos opcionales y referencias

- [Microsoft Learn: unidades de rendimiento aprovisionado (PTU) en Azure OpenAI](https://learn.microsoft.com/es-es/azure/ai-foundry/openai/concepts/provisioned-throughput)
- [AWS: rendimiento aprovisionado en Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/prov-throughput.html)
- [Ley de Little (relación entre llegadas, tiempo y concurrencia)](https://es.wikipedia.org/wiki/Ley_de_Little)
- [NVIDIA: economía de la inferencia y costo por millón de tokens](https://blogs.nvidia.com/blog/ai-inference-economics/)

---

[⬅ Anterior: Demostración 3]({{ '/lab3/lab3/' | relative_url }}) · [Inicio]({{ '/' | relative_url }}) · [Siguiente: Demostración 5 ➡]({{ '/lab5/lab5/' | relative_url }})
