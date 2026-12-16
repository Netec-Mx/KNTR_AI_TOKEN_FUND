# Setup Guide General

## AI Tokenomics Fundamentals

| Control documental | Información |
|---|---|
| Clave del curso | KNTR_AI_TOKEN_FUND |
| Versión del documento | 1.0 |
| Estado | Validado en Microsoft Excel para Microsoft 365 en Windows 11 (ver Registro de validación) |
| Instructor responsable | Por asignar |
| Fecha de elaboración | 2026-12-15 |
| Fecha de última validación | 2026-12-15 |
| Repositorio de laboratorios | https://github.com/Netec-Mx/KNTR_AI_TOKEN_FUND |
| Rama y revisión analizada | main |
| Alcance revisado | 6 capítulos, 12 demostraciones, 12 libros de Excel, README.md y esta guía |
| Modalidad del entorno | Local (Excel de escritorio) o web (Excel para la web), con navegador |

# Objetivo

Preparar en cada equipo un entorno de hoja de cálculo para las 12 demostraciones del curso. Las demostraciones usan el caso ficticio Grupo AURA, con datos y tarifas de ejemplo, y no requieren contratar servicios de IA, crear cuentas en proveedores de modelos, usar claves de API ni programar.

El entorno está listo cuando el participante puede abrir la plataforma de laboratorios en el navegador, descargar los libros `.xlsx` de cada capítulo y, en Excel, escribir fórmulas con funciones en español, crear tablas dinámicas, gráficos, segmentaciones y reglas de formato condicional, y guardar copias con sus iniciales.

# Requisitos de Hardware

| Recurso | Mínimo requerido | Recomendado | Observaciones |
|---|---|---|---|
| Procesador y arquitectura | x64 o ARM64 de 2 núcleos | 4 núcleos | Los libros son pequeños (el más grande tiene 150 filas de datos); no hay cálculo intensivo |
| Memoria RAM | 8 GB | 16 GB | Excel, navegador y videoconferencia abiertos al mismo tiempo |
| Espacio libre | 1 GB | 2 GB | Los 12 libros ocupan menos de 1 MB; el resto es para copias de trabajo y archivos temporales |
| Pantalla | 1366 × 768 | 1920 × 1080 o dos monitores | Varias demostraciones comparan la guía y el libro lado a lado |
| Conectividad | Acceso a internet por HTTPS | Conexión estable de 10 Mbps | Necesaria para la plataforma de laboratorios, la descarga de libros, los diagramas y, si se usa, Excel para la web |

# Sistemas Operativos Compatibles

| Sistema operativo | Edición y versión | Arquitectura | Condición de soporte o validación |
|---|---|---|---|
| Windows | Windows 11 Pro 24H2 o posterior (build 26200 en la validación) | x64 | Validado con Excel para Microsoft 365 |
| Windows | Windows 10 22H2 | x64 | Compatible según el fabricante; no validado |
| macOS | Versiones admitidas por Microsoft 365 | Apple silicon o Intel | Compatible según el fabricante; no validado. Las rutas de menú de Excel para Mac pueden variar |
| Cualquiera con navegador | Excel para la web o Google Sheets | No aplica | Alternativa compatible; no validada |

La plataforma base del curso es Windows 11 con Excel para Microsoft 365 en español. En macOS y en Excel para la web las fórmulas son las mismas, pero algunos menús cambian de nombre o de lugar.

# Software Requerido

| Componente | Edición y versión requerida | Arquitectura | Obligatorio u opcional | Fuente oficial |
|---|---|---|---|---|
| Microsoft Excel | Excel para Microsoft 365 (Canal actual) o Excel 2021/2024, con idioma de edición en español | x64 o ARM64 | Obligatorio (o una alternativa web) | https://www.microsoft.com/microsoft-365/excel |
| Excel para la web | Servicio administrado de Microsoft 365 | No aplica | Alternativa a Excel de escritorio | https://www.office.com |
| Google Sheets | Servicio administrado de Google | No aplica | Alternativa, no validada | https://sheets.google.com |
| Navegador | Microsoft Edge, Google Chrome o Mozilla Firefox en versión vigente, con JavaScript habilitado | x64 o ARM64 | Obligatorio | https://www.microsoft.com/edge |
| Microsoft PowerPoint o Word | Cualquier versión vigente | x64 o ARM64 | Opcional, solo para presentar el plan de la Demostración 12 | https://www.microsoft.com/microsoft-365 |

# Herramientas y Dependencias

## Paquetes, frameworks y componentes adicionales

| Dependencia | Versión o restricción | Componente que la necesita | Método de instalación o habilitación |
|---|---|---|---|
| Funciones de Excel | `BUSCARV`, `SUMA`, `SI`, `MIN`, `MAX`, `CONTAR.SI`, `SUMAR.SI`, `CONTAR.SI.CONJUNTO`, `SUMAPRODUCTO` | Demostraciones 1 a 11 | Incluidas en Excel 2010 o posterior; no requieren complementos |
| Tablas, tablas dinámicas, gráficos y segmentación de datos | Excel 2013 o posterior | Demostraciones 4, 5, 6 y 8 | Incluidas en Excel; no requieren complementos |
| Formato condicional con fórmula y conjuntos de iconos | Excel 2010 o posterior | Demostración 8 | Incluido en Excel |
| Validación de datos con listas | Excel 2010 o posterior | Demostración 1 | Incluida en Excel |
| Configuración regional | Separador de argumentos coma (`,`) y punto decimal (`.`), como en Español (México) | Todas las fórmulas de las guías | Si el equipo usa punto y coma, sustituir cada coma de la fórmula por punto y coma |

No se usan macros, complementos, Power Query, Power Pivot, Python en Excel ni conexiones a datos externos.

## Licencias, cuentas y permisos

| Recurso o servicio | Licencia o suscripción | Cuenta o rol requerido | Permiso mínimo | Responsable de habilitación |
|---|---|---|---|---|
| Microsoft Excel | Microsoft 365 con aplicaciones de escritorio, o Excel 2021/2024 con licencia perpetua | Cuenta de Microsoft 365 del participante o del equipo | Usuario estándar con permiso para abrir y guardar archivos | Netec o el cliente |
| Excel para la web (alternativa) | Microsoft 365 o cuenta Microsoft personal | Cuenta Microsoft | Crear y editar archivos en OneDrive | Participante |
| Plataforma de laboratorios | Pública, sin licencia | Ninguna | Ninguno | No aplica |
| Proveedores de IA (OpenAI, Anthropic, Google y otros) | No se requiere | Ninguna | Ninguno | No aplica; solo se consultan sus páginas públicas de precios |

# Instalación y Configuración

## 1. Obtener los materiales

- Plataforma de laboratorios: https://netec-mx.github.io/KNTR_AI_TOKEN_FUND/
- Repositorio: https://github.com/Netec-Mx/KNTR_AI_TOKEN_FUND (rama `main`).
- Directorio de trabajo sugerido en Windows: `C:\Users\<usuario>\Documents\KNTR_AI_TOKEN_FUND`.
- Archivos de entrada: un libro de Excel por demostración, en la carpeta `recursos` de cada capítulo.

| Capítulo | Libros de la carpeta `recursos` |
|---|---|
| Capitulo01 | `Demo01_Componentes_AURA.xlsx`, `Demo02_Linea_Base_AURA.xlsx` |
| Capitulo02 | `Demo03_Matriz_Costo_Rendimiento.xlsx`, `Demo04_Capacidad_Cargas_Variables.xlsx` |
| Capitulo03 | `Demo05_Perfiles_de_Uso.xlsx`, `Demo06_Pronosticos_Sensibilidad.xlsx` |
| Capitulo04 | `Demo07_Desperdicio_y_Rebote.xlsx`, `Demo08_Tablero_Consumo.xlsx` |
| Capitulo05 | `Demo09_Caso_de_Negocio_TCA.xlsx`, `Demo10_Comparacion_Soluciones.xlsx` |
| Capitulo06 | `Demo11_Caso_Integrador.xlsx`, `Demo12_Plan_Economico.xlsx` |

Para descargar todos los libros de una vez, abrir el repositorio en GitHub y seleccionar **Code > Download ZIP**, y después extraer el ZIP en el directorio de trabajo. También pueden descargarse uno por uno desde el enlace de **Recursos** de cada demostración.

Los libros se distribuyen con datos y celdas de trabajo vacías (fondo amarillo). Los participantes crean durante el curso sus copias con el sufijo `_[INICIALES]`; no se entregan libros resueltos.

## 2. Instalar o habilitar los componentes

### Microsoft Excel

1. Instalar Microsoft 365 Apps desde el portal de Microsoft 365 de la organización, o Excel 2021/2024 con la licencia disponible.
2. Iniciar sesión en Excel con la cuenta que tiene la licencia y comprobar que no aparece el aviso **Producto sin licencia**.
3. Configurar el idioma de edición en español: **Archivo > Opciones > Idioma**. Las fórmulas de las guías usan los nombres de las funciones en español.
4. Comprobar el separador de argumentos en **Archivo > Opciones > Avanzadas > Usar separadores del sistema**, o en la configuración regional de Windows. El curso usa coma.

**Plataforma y terminal:** Windows 11, Windows PowerShell 5.1.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Office\ClickToRun\Configuration' | Select-Object VersionToReport, Platform
(Get-Culture).TextInfo.ListSeparator
```

**Resultado esperado:** una versión 16.0.x (Microsoft 365 o 2021/2024), la plataforma `x64` y el separador `,`. Si el separador es `;`, las fórmulas funcionan sustituyendo cada coma por punto y coma.

### Navegador

1. Actualizar Microsoft Edge, Google Chrome o Mozilla Firefox a la versión vigente.
2. Comprobar que JavaScript está habilitado para `netec-mx.github.io` y `cdn.jsdelivr.net`, porque los diagramas de las guías se dibujan con Mermaid desde ese CDN.
3. Permitir descargas de archivos `.xlsx` desde `github.com` y `netec-mx.github.io`.

## 3. Preparar archivos de configuración

| Archivo | Ruta completa o relativa a la raíz definida | Configuración necesaria | Origen |
|---|---|---|---|
| Libros de las demostraciones | `CapituloNN/recursos/DemoNN_*.xlsx` | Ninguna; abrirlos y seleccionar **Habilitar edición** si aparece Vista protegida | Incluidos en el repositorio |

No se requieren archivos `.env`, credenciales ni configuraciones adicionales.

# Variables de Entorno

No aplica. El curso no usa variables de entorno, CLI ni SDK.

# Configuración Base para los Laboratorios

## Parámetros comunes

| Parámetro | Valor o convención | Observaciones |
|---|---|---|
| Raíz de trabajo | `C:\Users\<usuario>\Documents\KNTR_AI_TOKEN_FUND` | En Excel para la web, una carpeta `KNTR_AI_TOKEN_FUND` en OneDrive |
| Nombre de las copias de trabajo | `DemoNN_<nombre>_[INICIALES].xlsx` | Las guías indican el nombre exacto al final de cada demostración |
| Moneda | Dólares estadounidenses (USD) | Todas las tarifas y resultados de ejemplo están en USD |
| Formato numérico | Punto decimal y coma de miles | Coincide con la configuración regional de México |
| Nombres de hojas | No modificar | Las fórmulas de las guías hacen referencia a los nombres de las hojas |

## Estructura de carpetas

```text
KNTR_AI_TOKEN_FUND\
  Capitulo01\recursos\   Demostraciones 1 y 2
  Capitulo02\recursos\   Demostraciones 3 y 4
  Capitulo03\recursos\   Demostraciones 5 y 6
  Capitulo04\recursos\   Demostraciones 7 y 8
  Capitulo05\recursos\   Demostraciones 9 y 10
  Capitulo06\recursos\   Demostraciones 11 y 12
```

Las demostraciones 6, 9, 11 y 12 reutilizan resultados de las anteriores. Los datos necesarios ya vienen en cada libro, pero conviene conservar las copias `_[INICIALES]` durante todo el curso, porque la Demostración 12 se arma con ellas.

## Recursos compartidos

No aplica. Cada participante trabaja con sus propias copias de los libros; no hay bases de datos, listas ni servicios compartidos.

## Correcciones de coherencia

| Inconsistencia o dependencia omitida | Configuración unificada | Ajuste necesario en las copias de trabajo |
|---|---|---|
| El temario nombra las actividades como "Práctica"; el repositorio usa "Demostración" | Demostración 1 a 12, con los mismos nombres y tiempos del temario | Ninguno |
| Excel en inglés o con separador punto y coma | Fórmulas publicadas en español con coma | Traducir nombres de funciones (cada guía incluye la tabla de equivalencias) o sustituir comas por punto y coma |

# Servicios Externos Requeridos

| Servicio | URL, endpoint o región | Uso | Acceso requerido |
|---|---|---|---|
| Plataforma de laboratorios (GitHub Pages) | https://netec-mx.github.io/KNTR_AI_TOKEN_FUND/ | Leer las guías de las demostraciones | Público |
| Repositorio en GitHub | https://github.com/Netec-Mx/KNTR_AI_TOKEN_FUND | Descargar los libros de Excel | Público |
| CDN de jsDelivr | https://cdn.jsdelivr.net | Dibujar los diagramas Mermaid de las guías | Público |
| Microsoft 365 | https://www.office.com | Excel para la web, si no se usa Excel de escritorio | Cuenta Microsoft |
| Páginas de precios de proveedores de IA | Enlaces en la sección de referencias de cada guía | Consulta opcional de tarifas vigentes | Público |

## Configuración de red

| Origen | Destino | Protocolo y puerto | Sentido | Condición |
|---|---|---|---|---|
| Equipo del participante | `netec-mx.github.io`, `github.com`, `raw.githubusercontent.com` | HTTPS, TCP 443 | Saliente | Obligatorio |
| Equipo del participante | `cdn.jsdelivr.net` | HTTPS, TCP 443 | Saliente | Obligatorio para ver los diagramas |
| Equipo del participante | Dominios de Microsoft 365 | HTTPS, TCP 443 | Saliente | Solo si se usa Excel para la web o para activar la licencia. Lista oficial: https://learn.microsoft.com/microsoft-365/enterprise/urls-and-ip-address-ranges |

Si la red usa un proxy con inspección de contenido, debe permitir la descarga de archivos `.xlsx` y la carga de scripts desde `cdn.jsdelivr.net`.

# Creación de Entornos / Máquinas Virtuales / Emuladores

No aplica. El curso no requiere máquinas virtuales, contenedores ni entornos cloud. Si Netec entrega una máquina virtual, basta con que cumpla los requisitos de hardware, sistema operativo y software de esta guía.

# Validación del Entorno

| ID | Componente o capacidad | Procedimiento | Resultado esperado | Evidencia mínima |
|---|---|---|---|---|
| V-01 | Plataforma de laboratorios | Abrir https://netec-mx.github.io/KNTR_AI_TOKEN_FUND/ y entrar a la Demostración 1 | Se ve el índice con las 12 demostraciones y, en la Demostración 1, dos diagramas dibujados (no como texto) | Página abierta |
| V-02 | Descarga de libros | Descargar `Demo02_Linea_Base_AURA.xlsx` desde la Demostración 2 | El archivo se guarda en la carpeta de trabajo | Archivo en disco |
| V-03 | Licencia y edición de Excel | Abrir el libro, seleccionar **Habilitar edición** y escribir un valor en una celda amarilla | Excel permite editar y guardar sin aviso de producto sin licencia | Archivo guardado |
| V-04 | Fórmulas en español | En la hoja `Linea_Base`, escribir en B2 `=BUSCARV($A2,Casos!$A$2:$J$4,4,FALSO)*BUSCARV($A2,Casos!$A$2:$J$4,5,FALSO)` | La celda muestra 240,000 | Valor en la celda |
| V-05 | Tablas dinámicas | En `Demo08_Tablero_Consumo.xlsx`, seleccionar la hoja `Registro` y elegir **Insertar > Tabla dinámica** | Se abre el panel de campos de la tabla dinámica | Panel visible |
| V-06 | Formato condicional con fórmula | En cualquier hoja, abrir **Inicio > Formato condicional > Nueva regla** | Aparece la opción **Utilice una fórmula que determine las celdas para aplicar formato** | Opción visible |

**Criterio de entorno listo:** las validaciones V-01 a V-06 se aprueban con la cuenta y el equipo que usará el participante. Descartar la prueba V-04 sin guardar el libro, para no dejar fórmulas en el archivo original.

# Comandos de Verificación

## Versión de Excel y separador de argumentos

**Plataforma y terminal:** Windows 11, Windows PowerShell 5.1.  
**Directorio de ejecución:** cualquiera.  
**Prerrequisito:** Microsoft 365 Apps instalado con Hacer clic y ejecutar.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Office\ClickToRun\Configuration' | Select-Object VersionToReport, Platform
(Get-Culture).TextInfo.ListSeparator
```

**Resultado esperado:**

```text
VersionToReport : 16.0.xxxxx.xxxxx
Platform        : x64
,
```

**Interpretación:** confirma la instalación de Microsoft 365 Apps y el separador regional. No comprueba la licencia ni el idioma de edición; esos se validan con V-03 y V-04. En Excel 2021/2024 con licencia por volumen la clave de registro puede no existir; en ese caso, revisar la versión en **Archivo > Cuenta > Acerca de Excel**.

## Acceso a la plataforma y al CDN

**Plataforma y terminal:** Windows 11, Windows PowerShell 5.1.  
**Directorio de ejecución:** cualquiera.  
**Prerrequisito:** acceso a internet.

```powershell
Test-NetConnection netec-mx.github.io -Port 443 | Select-Object ComputerName, TcpTestSucceeded
Test-NetConnection cdn.jsdelivr.net -Port 443 | Select-Object ComputerName, TcpTestSucceeded
```

**Resultado esperado:**

```text
ComputerName       TcpTestSucceeded
------------       ----------------
netec-mx.github.io             True
cdn.jsdelivr.net               True
```

**Interpretación:** confirma la conectividad TCP. Un proxy puede permitir la conexión y aun así bloquear el contenido; la validación V-01 en el navegador es la prueba definitiva.

# Troubleshooting

| Síntoma | Causa probable | Comprobación | Corrección | Validación posterior |
|---|---|---|---|---|
| Las fórmulas muestran `#¿NOMBRE?` | Excel en inglés u otro idioma de edición | **Archivo > Opciones > Idioma** | Usar los nombres en inglés de la tabla de equivalencias de cada guía, o cambiar el idioma de edición a español | V-04 |
| Excel indica un error al escribir la fórmula | El separador de argumentos es punto y coma | `(Get-Culture).TextInfo.ListSeparator` | Sustituir cada coma de la fórmula por punto y coma | V-04 |
| El libro se abre en Vista protegida y no permite escribir | Archivo descargado de internet | Barra amarilla en la parte superior | Seleccionar **Habilitar edición** | V-03 |
| Los diagramas aparecen como texto | JavaScript o `cdn.jsdelivr.net` bloqueados | Abrir https://cdn.jsdelivr.net en el navegador | Permitir JavaScript y el dominio en el navegador o el proxy | V-01 |
| Aparece "Producto sin licencia" | Cuenta sin licencia de escritorio | **Archivo > Cuenta** | Iniciar sesión con la cuenta licenciada o usar Excel para la web | V-03 |
| Las fechas del registro de la Demostración 8 se ven como números | Formato de celda distinto | Seleccionar la columna A de `Registro` | Aplicar **Inicio > Número > Fecha corta** | V-05 |

# Checklist Final

- [ ] Equipo con Windows 11 o macOS vigente, 8 GB de RAM o más y acceso a internet por HTTPS.
- [ ] Excel para Microsoft 365, Excel 2021/2024 o Excel para la web, con licencia activa.
- [ ] Idioma de edición en español y separador de argumentos identificado (coma o punto y coma).
- [ ] Navegador vigente con JavaScript habilitado para `netec-mx.github.io` y `cdn.jsdelivr.net`.
- [ ] Los 12 libros de Excel descargados en la carpeta de trabajo.
- [ ] Validaciones V-01 a V-06 completadas con los resultados esperados.
- [ ] Fecha de validación registrada.

# Resumen

El curso necesita solo un navegador y Microsoft Excel (o Excel para la web) en español, con permiso para descargar y editar archivos. No se instalan herramientas de desarrollo, no se usan máquinas virtuales y no se contratan servicios de IA: las 12 demostraciones trabajan con libros de Excel incluidos en el repositorio, con datos y tarifas de ejemplo.

## Registro de validación

| Fecha | Responsable | Plataforma o entorno probado | Resultado | Limitaciones o acciones pendientes |
|---|---|---|---|---|
| 2026-12-15 | Desarrollo de contenido Netec | Windows 11 Pro (build 26200), Excel para Microsoft 365 en español, Canal actual, versión 16.0.20527.20194 x64 | Apto | Se ejecutaron en Excel todas las fórmulas publicadas en las guías y se comprobaron 76 resultados esperados de las demostraciones 2 a 11, sin errores. No se validaron de forma automática las tablas dinámicas, segmentaciones, gráficos ni reglas de formato condicional; tampoco Excel para Mac, Excel para la web ni Google Sheets |

## Referencias oficiales

| Documento o recurso | URL | Fecha de consulta |
|---|---|---|
| Requisitos del sistema de Microsoft 365 | https://www.microsoft.com/microsoft-365/microsoft-365-and-office-resources | 2026-12-15 |
| Crear una tabla dinámica en Excel | https://support.microsoft.com/es-es/office/crear-una-tabla-din%C3%A1mica-para-analizar-datos-de-una-hoja-de-c%C3%A1lculo-a9a84538-bfe9-40a9-a8e9-f99134456576 | 2026-12-15 |
| Usar formato condicional en Excel | https://support.microsoft.com/es-es/office/usar-formato-condicional-para-resaltar-informaci%C3%B3n-en-excel-fed60dfa-1d3f-4e13-9ecb-f1951ff89d7f | 2026-12-15 |
| URL e intervalos de direcciones IP de Microsoft 365 | https://learn.microsoft.com/microsoft-365/enterprise/urls-and-ip-address-ranges | 2026-12-15 |
| Mermaid (diagramas de las guías) | https://mermaid.js.org/ | 2026-12-15 |
