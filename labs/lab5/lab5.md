---
course_id: kntraitokenfund
lab_id: l005
tracking: true
position: 5
layout: lab
title: "Demostración 5. Calcular consumo y costo mensual para tres perfiles de uso"
permalink: /lab5/lab5/
duration: "75 minutos"
slug: lab5
lab_number: 5
prev: /lab4/lab4/
next: /lab6/lab6/
---

**Módulo 3. Consumo de tokens, tarifas y pronósticos**

## Objetivo de la demostración:

Al finalizar la demostración, serás capaz de:

- Calcular los tokens de una sesión considerando que el contexto crece en cada turno.
- Distinguir los tokens de entrada, salida, herramientas y razonamiento, y cómo se facturan.
- Calcular el costo por sesión, por usuario y por perfil.
- Explicar por qué un grupo pequeño de usuarios avanzados puede concentrar la mayor parte del costo.

**Descripción:** AURA Consulta se ofrecerá a 1,000 empleados con tres perfiles: **Básico** (consultas cortas), **Intermedio** (conversaciones más largas) y **Avanzado** (un agente que usa herramientas, razona y trabaja con Alfa Pro). En cada turno, el asistente reenvía todo el historial de la sesión, así que la entrada crece turno tras turno. En esta demostración calcularás el consumo y el costo mensual de cada perfil con supuestos explícitos.

## Objetivo Visual

Actividades de la demostración y su duración:

```mermaid
flowchart TD
    I(["Inicio"])
    I --> T1["Tarea 1<br/>Revisar los perfiles de uso<br/>⏱️ 10 min"]
    T1 --> T2["Tarea 2<br/>Calcular los tokens por sesión<br/>⏱️ 20 min"]
    T2 --> T3["Tarea 3<br/>Calcular el costo por sesión y por usuario<br/>⏱️ 20 min"]
    T3 --> T4["Tarea 4<br/>Calcular el costo mensual y su distribución<br/>⏱️ 15 min"]
    T4 --> T5["Tarea 5<br/>Registrar conclusiones de consumo<br/>⏱️ 10 min"]
    T5 --> F(["Costo mensual por usuario y por perfil"])
    classDef t fill:#e8f0fe,stroke:#1f4e79,color:#1f2a44
    classDef f fill:#fff4ce,stroke:#b08900,color:#1f2a44
    class T1,T2,T3,T4,T5 t
    class F f
```

Cómo crece la entrada en una sesión: cada turno reenvía el prompt de sistema y todo el historial anterior.

```mermaid
flowchart TD
    T1["Turno 1<br/>sistema + pregunta 1"] --> T2["Turno 2<br/>sistema + turno 1 completo<br/>+ pregunta 2"]
    T2 --> T3["Turno 3<br/>sistema + turnos 1 y 2<br/>+ pregunta 3"]
    T3 --> TN["Turno n<br/>sistema + n-1 turnos<br/>+ pregunta n"]
    style TN fill:#fff4ce,stroke:#b08900
```

## Duración aproximada:

- 75 minutos.

## Tabla de ayuda:

Utiliza esta información durante la demostración.

| Dato | Valor |
|---|---|
| Caso del curso | Grupo AURA (empresa ficticia de servicios financieros) con tres casos de IA: AURA Atiende, AURA Resume y AURA Consulta |
| Archivo de trabajo | `Demo05_Perfiles_de_Uso.xlsx` |
| Crecimiento del contexto por turno | Tokens del usuario + tokens de respuesta + tokens de herramientas |
| Entrada por sesión | Turnos × (entrada del turno 1 + entrada del último turno) / 2 (serie aritmética) |
| Tokens de razonamiento | Los modelos de razonamiento los facturan como tokens de salida aunque no se muestren al usuario |
| Días hábiles | 21 por mes |
| Comprobación rápida | Costo mensual total esperado: USD 7,690.54 |

## Entorno de laboratorio

| Elemento | Detalle |
|---|---|
| Herramienta | Microsoft Excel para Microsoft 365 o Excel 2021 en español. Alternativa: Excel para la web o Google Sheets. |
| Separador de argumentos | Coma (`,`), como en la configuración regional de México. Si tu Excel usa punto y coma (`;`), sustituye cada coma de las fórmulas. |
| Nombres de funciones | Las fórmulas usan los nombres en español. En Excel en inglés: `BUSCARV`=`VLOOKUP`, `SUMA`=`SUM`, `SI`=`IF`, `SUMAR.SI`=`SUMIF`, `CONTAR.SI.CONJUNTO`=`COUNTIFS`, `SUMAPRODUCTO`=`SUMPRODUCT`, `FALSO`=`FALSE`. |
| Datos | Empresa, proveedores, modelos y tarifas ficticios y de ejemplo. No se contratan servicios de IA ni se usan claves de API. |
| Celdas de trabajo | Las celdas con fondo amarillo del libro son las que completas. No cambies los nombres de las hojas, porque las fórmulas los usan. |

## Recursos

- [Demo05_Perfiles_de_Uso.xlsx]({{ '/Capitulo03/recursos/Demo05_Perfiles_de_Uso.xlsx' | relative_url }}): tarifas, supuestos por perfil y hoja de cálculo.

## Instrucciones

## Tarea 1. Revisar los perfiles de uso (10 min)

**Objetivo:** Identificar las diferencias de sesiones, turnos, tokens y modelo entre los tres perfiles.

**Por qué:** Los patrones de consumo (prompts, contexto, respuestas y sesiones) determinan el costo más que el número de usuarios.


{% assign tracking_task_id = "t001" %}

- {% include step_label.html id="s001" %} Descargar y abrir [Demo05_Perfiles_de_Uso.xlsx]({{ '/Capitulo03/recursos/Demo05_Perfiles_de_Uso.xlsx' | relative_url }}).

- {% include step_label.html id="s002" %} Revisar la hoja `Perfiles`.

- **Qué verás:** el perfil Avanzado usa herramientas (2 000 tokens de resultados por turno) y 1 500 tokens de razonamiento por turno con Alfa Pro.

**Al terminar esta tarea debes tener:**

- ✔ Diferencias entre perfiles identificadas.

---

## Tarea 2. Calcular los tokens por sesión (20 min)

**Objetivo:** Completar las columnas B a F de la hoja `Calculo`.

**Por qué:** Si se multiplica la entrada del primer turno por el número de turnos se subestima el consumo; el historial reenviado hace que cada turno sea más caro que el anterior.


{% assign tracking_task_id = "t002" %}

- {% include step_label.html id="s003" %} En la hoja `Calculo`, escribir las siguientes fórmulas:

```text
B2  =Perfiles!F2+Perfiles!G2+Perfiles!H2
C2  =Perfiles!E2+Perfiles!F2+Perfiles!H2
D2  =C2+(Perfiles!D2-1)*B2
E2  =Perfiles!D2*(C2+D2)/2
F2  =Perfiles!D2*(Perfiles!G2+Perfiles!I2)
```

- **Copiar:** seleccionar B2:F2 y copiar hasta la fila 4.

- {% include step_label.html id="s004" %} Comprobar el perfil Básico: turno 1 con 1,150 tokens, último turno con 2,250 y 5,100 tokens de entrada por sesión.

- **Qué verás:** una sesión Avanzada consume 102,200 tokens de entrada, 20 veces una sesión Básica.

**Al terminar esta tarea debes tener:**

- ✔ Tokens de entrada y salida por sesión de los tres perfiles.

---

## Tarea 3. Calcular el costo por sesión y por usuario (20 min)

**Objetivo:** Completar las columnas G a I con costo por sesión, sesiones al mes y costo por usuario.

**Por qué:** El costo por usuario es la unidad que entiende el negocio y la base para un modelo de cobro interno (showback).


{% assign tracking_task_id = "t003" %}

- {% include step_label.html id="s005" %} En la hoja `Calculo`, escribir las siguientes fórmulas:

```text
G2  =(E2*BUSCARV(Perfiles!J2,Tarifas!$A$2:$E$5,3,FALSO)+F2*BUSCARV(Perfiles!J2,Tarifas!$A$2:$E$5,5,FALSO))/1000000
H2  =Perfiles!C2*Perfiles!K2
I2  =G2*H2
```

- **Copiar:** seleccionar G2:I2 y copiar hasta la fila 4.

- {% include step_label.html id="s006" %} Comprobar: el usuario Avanzado cuesta USD 70.38 al mes y el Básico USD 0.37.

- **Importante:** los 1 500 tokens de razonamiento no se ven en la respuesta, pero se cobran a precio de salida.

**Al terminar esta tarea debes tener:**

- ✔ Costo por sesión y por usuario de cada perfil.

---

## Tarea 4. Calcular el costo mensual y su distribución (15 min)

**Objetivo:** Completar las columnas J y K y la fila de total.

**Por qué:** Ver la distribución del costo por perfil muestra dónde enfocar la gobernanza.


{% assign tracking_task_id = "t004" %}

- {% include step_label.html id="s007" %} En la hoja `Calculo`, escribir las siguientes fórmulas:

```text
J2  =I2*Perfiles!B2
K2  =J2/$J$5
```

- **Copiar:** copiar J2:K2 hasta la fila 4.

- {% include step_label.html id="s008" %} En la fila 5:

```text
J5  =SUMA(J2:J4)
K5  =SUMA(K2:K4)
```

- {% include step_label.html id="s009" %} Insertar un gráfico circular con A2:A4 y J2:J4 (**Insertar > Gráfico circular**).

- **Qué verás:** el perfil Avanzado, con el 10 % de los usuarios, genera el 91.5 % del costo.

**Al terminar esta tarea debes tener:**

- ✔ Costo mensual total de USD 7,690.54.
- ✔ Gráfico de distribución por perfil.

---

## Tarea 5. Registrar conclusiones de consumo (10 min)

**Objetivo:** Escribir tres conclusiones y dos palancas para el perfil Avanzado.

**Por qué:** El perfil que concentra el costo es donde una palanca de consumo tiene más impacto.


{% assign tracking_task_id = "t005" %}

- {% include step_label.html id="s010" %} Crear la hoja `Conclusiones` y escribir qué factor domina el costo del perfil Avanzado y qué dos palancas propones.

- **Ejemplos de palancas:** limitar turnos por sesión con un resumen acumulado, resumir resultados de herramientas, usar Alfa Estándar para pasos sin razonamiento.

- {% include step_label.html id="s011" %} Guardar como `Demo05_Perfiles_de_Uso_[INICIALES].xlsx`.

**Al terminar esta tarea debes tener:**

- ✔ Conclusiones y palancas escritas.
- ✔ Libro guardado.

---

### Resultado esperado

Valores esperados de la hoja `Calculo`:

| Perfil | Usuarios | Crecimiento por turno | Entrada por sesión | Salida por sesión | Costo por sesión | Costo por usuario al mes | Costo mensual | % del total |
|---|---|---|---|---|---|---|---|---|
| Básico | 600 | 550 | 5,100 | 1,200 | USD 0.0089 | USD 0.37 | USD 223.78 | 2.9 % |
| Intermedio | 300 | 550 | 11,250 | 2,000 | USD 0.0170 | USD 1.43 | USD 428.40 | 5.6 % |
| Avanzado (agente) | 100 | 2,750 | 102,200 | 16,800 | USD 0.5586 | USD 70.38 | USD 7,038.36 | 91.5 % |
| **Total** | 1,000 |  |  |  |  |  | **USD 7,690.54** | 100.0 % |

**Entregable:** Libro `Demo05_Perfiles_de_Uso_[INICIALES].xlsx` con tokens por sesión, costo por usuario, distribución por perfil y conclusiones.

## Resumen

- En una conversación, cada turno reenvía el historial: la entrada crece de forma aritmética con el número de turnos.
- Los tokens de herramientas y de razonamiento cambian el costo de los agentes; el razonamiento se cobra como salida.
- Un perfil minoritario puede concentrar la mayor parte del costo; el costo promedio por usuario oculta esa concentración.
- El costo por usuario al mes es la base para presupuestos y showback por área.

## Solución de problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| La entrada por sesión es muy baja | Se multiplicó solo la entrada del turno 1 | Usar la serie aritmética: turnos × (primero + último) / 2. |
| El perfil Avanzado cuesta lo mismo que el Intermedio | La búsqueda de tarifa no toma Alfa Pro | Revisar que la columna J de `Perfiles` se use en la búsqueda. |
| El porcentaje total no da 100 % | J5 no es absoluto en K2 | Usar `$J$5` en la fórmula de K2. |

## Recursos opcionales y referencias

- [OpenAI: los tokens de razonamiento se facturan como tokens de salida](https://platform.openai.com/docs/guides/reasoning)
- [Anthropic: almacenamiento en caché de prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [OpenAI: precios de la API](https://openai.com/api/pricing/)
- [OpenAI Tokenizer: cómo se divide un texto en tokens](https://platform.openai.com/tokenizer)

---

[⬅ Anterior: Demostración 4]({{ '/lab4/lab4/' | relative_url }}) · [Inicio]({{ '/' | relative_url }}) · [Siguiente: Demostración 6 ➡]({{ '/lab6/lab6/' | relative_url }})
