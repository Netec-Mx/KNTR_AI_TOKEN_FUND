---
course_id: kntraitokenfund
lab_id: l001
tracking: true
position: 1
layout: lab
title: "Demostración 1. Clasificar componentes, responsables y flujos económicos de tres casos de IA"
permalink: /lab1/lab1/
duration: "75 minutos"
slug: lab1
lab_number: 1
prev: /
next: /lab2/lab2/
---

**Módulo 1. Fundamentos económicos de IA y unidades de medición**

## Objetivo de la demostración:

Al finalizar la demostración, serás capaz de:

- Clasificar los componentes de un servicio de IA en las etapas de producción, consumo y valor.
- Asignar un responsable a cada componente y distinguir costos fijos, costos variables, uso, beneficios y controles.
- Elegir la unidad de medición de cada caso: costo por token, por solicitud y por resultado.
- Representar el flujo económico de un caso de IA desde el cómputo hasta el resultado de negocio.

**Descripción:** Grupo AURA, una empresa ficticia de servicios financieros, opera tres servicios de IA generativa: **AURA Atiende** (chat de atención a clientes), **AURA Resume** (resúmenes de contratos para el área Legal) y **AURA Consulta** (asistente interno que responde con la base de conocimiento). La dirección pide entender quién produce, quién consume y quién obtiene valor de cada servicio antes de aprobar el presupuesto de 2027. En esta demostración clasificarás 18 componentes de los tres casos, asignarás responsables y dibujarás el flujo económico que usarás como referencia en todo el curso.

## Objetivo Visual

Actividades de la demostración y su duración:

```mermaid
flowchart TD
    I(["Inicio"])
    I --> T1["Tarea 1<br/>Preparar el libro y revisar los tres casos<br/>⏱️ 10 min"]
    T1 --> T2["Tarea 2<br/>Clasificar los componentes por etapa<br/>⏱️ 20 min"]
    T2 --> T3["Tarea 3<br/>Asignar responsables y tipo de flujo<br/>⏱️ 15 min"]
    T3 --> T4["Tarea 4<br/>Documentar flujos y unidades de medición<br/>⏱️ 15 min"]
    T4 --> T5["Tarea 5<br/>Contrastar con la clave y discutir<br/>⏱️ 15 min"]
    T5 --> F(["Matriz de 18 componentes clasificada y flujo económico documentado"])
    classDef t fill:#e8f0fe,stroke:#1f4e79,color:#1f2a44
    classDef f fill:#fff4ce,stroke:#b08900,color:#1f2a44
    class T1,T2,T3,T4,T5 t
    class F f
```

Ciclo económico de la IA que se usa en todo el curso (producción, consumo y valor):

```mermaid
flowchart TD
    subgraph P["Producción"]
        E["Energía, centro de datos<br/>y GPU del proveedor"] --> M["Modelo servido por API<br/>o autoalojado"]
    end
    subgraph C["Consumo"]
        S["Solicitudes con tokens<br/>de entrada y salida"] --> G["Gateway, registro de uso,<br/>presupuestos y showback"]
    end
    subgraph V["Valor"]
        R["Resultado válido<br/>conversación resuelta, resumen aprobado"] --> B["Beneficio de negocio<br/>costo evitado, tiempo ahorrado"]
    end
    M -- "tarifa por millón de tokens" --> S
    G -- "costo por resultado" --> R
    B -. "decisiones de inversión" .-> E
```

## Duración aproximada:

- 75 minutos.

## Tabla de ayuda:

Utiliza esta información durante la demostración.

| Dato | Valor |
|---|---|
| Caso del curso | Grupo AURA (empresa ficticia de servicios financieros) con tres casos de IA: AURA Atiende, AURA Resume y AURA Consulta |
| Archivo de trabajo | `Demo01_Componentes_AURA.xlsx`, hojas `Componentes` y `Catalogos` |
| Etapas | Producción (cómo se genera la capacidad de inferencia), Consumo (cómo se usan los tokens), Valor (qué resultado de negocio se obtiene) |
| Tipos de flujo | Costo variable, Costo fijo, Uso (tokens), Beneficio, Control |
| Responsables | Proveedor de IA, TI - Plataforma, Arquitectura, Equipo de producto, FinOps, Compras de TI, Finanzas, Negocio usuario |
| Unidades de medición | Costo por token (o por millón de tokens), costo por solicitud, costo por resultado válido |
| Entregable | Hoja `Componentes` completa y hoja nueva `Flujo` con las unidades de medición |

## Entorno de laboratorio

| Elemento | Detalle |
|---|---|
| Herramienta | Microsoft Excel para Microsoft 365 o Excel 2021 en español. Alternativa: Excel para la web o Google Sheets. |
| Separador de argumentos | Coma (`,`), como en la configuración regional de México. Si tu Excel usa punto y coma (`;`), sustituye cada coma de las fórmulas. |
| Nombres de funciones | Las fórmulas usan los nombres en español. En Excel en inglés: `BUSCARV`=`VLOOKUP`, `SUMA`=`SUM`, `SI`=`IF`, `SUMAR.SI`=`SUMIF`, `CONTAR.SI.CONJUNTO`=`COUNTIFS`, `SUMAPRODUCTO`=`SUMPRODUCT`, `FALSO`=`FALSE`. |
| Datos | Empresa, proveedores, modelos y tarifas ficticios y de ejemplo. No se contratan servicios de IA ni se usan claves de API. |
| Celdas de trabajo | Las celdas con fondo amarillo del libro son las que completas. No cambies los nombres de las hojas, porque las fórmulas los usan. |

## Recursos

- [Demo01_Componentes_AURA.xlsx]({{ '/Capitulo01/recursos/Demo01_Componentes_AURA.xlsx' | relative_url }}): componentes de los tres casos y listas desplegables.

## Instrucciones

## Tarea 1. Preparar el libro y revisar los tres casos (10 min)

**Objetivo:** Tener abierto el libro de la demostración y una descripción de una línea de cada caso de uso.

**Por qué:** Clasificar componentes exige entender qué hace cada servicio y qué resultado espera el negocio.


{% assign tracking_task_id = "t001" %}

- {% include step_label.html id="s001" %} Descargar [Demo01_Componentes_AURA.xlsx]({{ '/Capitulo01/recursos/Demo01_Componentes_AURA.xlsx' | relative_url }}) y abrirlo en Excel. Si aparece **Vista protegida**, seleccionar **Habilitar edición**.

- {% include step_label.html id="s002" %} Leer la hoja `Instrucciones` y abrir la hoja `Componentes`.

- **Qué verás:** 18 filas (C01 a C18), seis por caso, y las columnas amarillas **Etapa**, **Responsable**, **Flujo** y **Justificación**.

- {% include step_label.html id="s003" %} Escribir en una celda libre de la hoja `Instrucciones` (por ejemplo, A14) una línea por caso con el resultado de negocio que persigue.

- **Ejemplo:** *AURA Atiende: resolver consultas de clientes sin agente humano.*

**Al terminar esta tarea debes tener:**

- ✔ El libro abierto en modo de edición.
- ✔ Tres líneas con el resultado de negocio de cada caso.

---

## Tarea 2. Clasificar los componentes por etapa (20 min)

**Objetivo:** Completar la columna **Etapa** de los 18 componentes con Producción, Consumo o Valor.

**Por qué:** Separar las etapas evita mezclar el precio del cómputo (producción) con el volumen de tokens (consumo) o con el beneficio (valor), que tienen responsables y palancas distintos.


{% assign tracking_task_id = "t002" %}

- {% include step_label.html id="s004" %} Seleccionar la celda E2 y elegir la etapa en la lista desplegable.

- **Regla práctica:** si el componente genera o habilita la capacidad de inferencia es **Producción**; si determina cuántos tokens se envían o se reciben es **Consumo**; si mide o representa el resultado de negocio es **Valor**.

- {% include step_label.html id="s005" %} Completar E2:E19. En la columna **Justificación** (H) escribir una frase corta para los componentes dudosos.

- **Componentes que suelen generar discusión:** C09 (procesamiento por lotes), C12 (contrato con el proveedor) y C16 (preguntas repetidas).

- {% include step_label.html id="s006" %} En una celda libre (por ejemplo, J2) contar los componentes de cada etapa con la fórmula siguiente y copiarla para Consumo y Valor:


```text
J2  =CONTAR.SI($E$2:$E$19,"Producción")
```


- {% include step_label.html id="s007" %} Comparar el conteo con la clave del instructor: 6 de producción, 6 de consumo y 6 de valor.

- **Si no coincide:** revisar las filas que tengan justificación; se aceptan otras respuestas si la justificación es coherente.

**Al terminar esta tarea debes tener:**

- ✔ La columna Etapa completa sin celdas vacías.
- ✔ Justificación escrita para C09, C12 y C16.

---

## Tarea 3. Asignar responsables y tipo de flujo (15 min)

**Objetivo:** Completar las columnas **Responsable** y **Flujo** de los 18 componentes.

**Por qué:** Un gasto sin responsable no se gobierna. FinOps necesita saber quién decide cada palanca: el proveedor fija la tarifa, Arquitectura decide el contexto y Negocio valida el resultado.


{% assign tracking_task_id = "t003" %}

- {% include step_label.html id="s008" %} Completar F2:F19 con el responsable principal de cada componente usando la lista desplegable.

- {% include step_label.html id="s009" %} Completar G2:G19 con el tipo de flujo.

- **Costo variable:** crece con el número de tokens o solicitudes. **Costo fijo:** se paga aunque no haya solicitudes. **Uso (tokens):** determina la cantidad consumida. **Beneficio:** valor monetario o de tiempo. **Control:** mecanismo para medir o limitar.

- {% include step_label.html id="s010" %} Aplicar un filtro (**Datos > Filtro**) y filtrar la columna Responsable por **FinOps** y luego por **Arquitectura** para verificar qué palancas quedan en cada equipo.

**Al terminar esta tarea debes tener:**

- ✔ Las columnas Responsable y Flujo completas.
- ✔ Al menos un componente con flujo Control y uno con Costo fijo.

---

## Tarea 4. Documentar flujos y unidades de medición (15 min)

**Objetivo:** Crear la hoja `Flujo` con la cadena producción-consumo-valor de cada caso y su unidad de medición.

**Por qué:** Cada caso debe medirse con la unidad que refleja su valor: por ejemplo, el costo por token de AURA Atiende no dice nada hasta que se convierte en costo por conversación resuelta.


{% assign tracking_task_id = "t004" %}

- {% include step_label.html id="s011" %} Seleccionar el signo **+** junto a las pestañas para crear una hoja y renombrarla `Flujo`.

- {% include step_label.html id="s012" %} Escribir en A1:E1 los encabezados `Caso`, `Producción`, `Consumo`, `Valor`, `Unidad de medición principal` y completar una fila por caso con los componentes que correspondan.

- **Ejemplo para AURA Atiende:** Producción: C01 y C04; Consumo: C02, C03 y C06; Valor: C05; Unidad: costo por conversación resuelta sin agente humano.

- {% include step_label.html id="s013" %} Agregar en la fila 6 una nota con el componente que, en tu opinión, tiene más impacto en el costo de cada caso y por qué.

**Al terminar esta tarea debes tener:**

- ✔ Hoja `Flujo` con tres filas completas.
- ✔ Una unidad de medición basada en resultados para cada caso.

---

## Tarea 5. Contrastar con la clave y discutir (15 min)

**Objetivo:** Corregir las diferencias frente a la clave del instructor y registrar dos conclusiones.

**Por qué:** La discusión de los casos dudosos es el objetivo didáctico: muestra que la misma decisión (por ejemplo, usar lotes) es de consumo aunque cambie el precio de producción.


{% assign tracking_task_id = "t005" %}

- {% include step_label.html id="s014" %} Comparar tu matriz con la tabla de **Resultado esperado** de esta guía y marcar en rojo las celdas diferentes.

- {% include step_label.html id="s015" %} Para cada diferencia, decidir si tu respuesta es válida y dejarla documentada en la columna Justificación.

- {% include step_label.html id="s016" %} Guardar el libro con el nombre `Demo01_Componentes_AURA_[INICIALES].xlsx` (**Archivo > Guardar como**).

**Al terminar esta tarea debes tener:**

- ✔ Diferencias revisadas y justificadas.
- ✔ Libro guardado con tus iniciales.

---

### Resultado esperado

Clave de referencia del instructor. Se aceptan variaciones justificadas, sobre todo en C09, C12 y C17.

| ID | Etapa | Responsable | Flujo |
|---|---|---|---|
| C01 | Producción | Proveedor de IA | Costo variable |
| C02 | Consumo | Equipo de producto | Uso (tokens) |
| C03 | Consumo | Arquitectura | Uso (tokens) |
| C04 | Producción | TI - Plataforma | Costo fijo |
| C05 | Valor | Negocio usuario | Beneficio |
| C06 | Consumo | FinOps | Control |
| C07 | Producción | Proveedor de IA | Costo variable |
| C08 | Consumo | Equipo de producto | Uso (tokens) |
| C09 | Consumo | Arquitectura | Costo variable |
| C10 | Valor | Negocio usuario | Beneficio |
| C11 | Valor | Finanzas | Beneficio |
| C12 | Producción | Compras de TI | Control |
| C13 | Producción | TI - Plataforma | Costo fijo |
| C14 | Consumo | Arquitectura | Uso (tokens) |
| C15 | Producción | Proveedor de IA | Costo variable |
| C16 | Consumo | Equipo de producto | Uso (tokens) |
| C17 | Valor | Equipo de producto | Control |
| C18 | Valor | Negocio usuario | Beneficio |

Conteo esperado: **6** componentes de producción, **6** de consumo y **6** de valor.

**Entregable:** Libro `Demo01_Componentes_AURA_[INICIALES].xlsx` con la matriz de 18 componentes clasificada y la hoja `Flujo`.

## Resumen

- La economía de un servicio de IA se analiza en tres etapas: producción (capacidad y tarifa), consumo (tokens y solicitudes) y valor (resultados de negocio).
- El cómputo, la energía y el centro de datos del proveedor llegan a AURA dentro de la tarifa por token; por eso son producción aunque AURA no los opere.
- Cada componente necesita un responsable; las palancas de consumo suelen estar en Arquitectura y Producto, y los controles en FinOps.
- La unidad de medición útil para decidir es el costo por resultado, no el costo por token.

## Solución de problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| No aparece la lista desplegable | El libro se abrió en Vista protegida o en un visor | Seleccionar **Habilitar edición** o abrir el archivo en Excel de escritorio o web. |
| El conteo de etapas da 0 | La etapa se escribió con otro texto (por ejemplo, sin acento) | Elegir el valor desde la lista desplegable en lugar de escribirlo. |
| Dudas sobre un componente | Algunos componentes afectan a dos etapas | Clasificar según quién toma la decisión y dejarlo justificado. |

## Recursos opcionales y referencias

- [Linux Foundation: lanzamiento de la Tokenomics Foundation (agosto de 2026)](https://www.linuxfoundation.org/press/linux-foundation-launches-the-tokenomics-foundation-to-define-the-economics-and-roi-of-ai-value)
- [FinOps Foundation: FinOps for AI](https://www.finops.org/topic/finops-for-ai/)
- [FinOps Foundation: Token Economics, la unidad atómica del valor de la IA](https://finops.org/insights/token-economics-the-atomic-unit-of-ai-value/)
- [OpenAI Tokenizer: cómo se divide un texto en tokens](https://platform.openai.com/tokenizer)

---

[Inicio]({{ '/' | relative_url }}) · [Siguiente: Demostración 2 ➡]({{ '/lab2/lab2/' | relative_url }})
