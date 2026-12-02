# QA — Casos de prueba (MVP Accesibilidad docente)

Planilla de casos de prueba convertida desde Excel (v2).

Fuente: `Casos_de_Prueba_MVP_Accesibilidad-v2`.

## Índice

| ID | Etapa | Título | Prioridad | Ejecución | Resultado |
| --- | --- | --- | --- | --- | --- |
| [CP-01](#cp-01) | Etapa A: Carga e Ingreso | Carga exitosa de archivo PDF con texto plano | Alta | Pendiente | No paso |
| [CP-02](#cp-02) | Etapa A: Carga e Ingreso | Carga exitosa de archivo PDF con imágenes incrustadas | Alta | Pendiente | No paso |
| [CP-03](#cp-03) | Etapa A: Carga e Ingreso | Ingreso de material mediante pegado directo de texto | Alta | Pendiente | — |
| [CP-04](#cp-04) | Etapa A: Carga e Ingreso | Validación de formatos de archivo no soportados | Media | Pendiente | Paso |
| [CP-05](#cp-05) | Etapa A: Carga e Ingreso | Manejo de errores ante archivos dañados o vacíos | Media | Pendiente | — |
| [CP-06](#cp-06) | Etapa B: Escáner IA | Detección de barreras de comprensión (Lenguaje y consignas) | Alta | Aprobado | Paso |
| [CP-07](#cp-07) | Etapa B: Escáner IA | Evaluación de estructura y jerarquía del contenido | Alta | Aprobado | Paso |
| [CP-08](#cp-08) | Etapa B: Escáner IA | Detección de imágenes sin texto alternativo (Alt-Text) | Alta | Bloqueado | No paso |
| [CP-09](#cp-09) | Etapa C: Diagnóstico | Clasificación por niveles de atención en el diagnóstico | Alta | Aprobado | Paso |
| [CP-11](#cp-11) | Etapa C: Diagnóstico | Claridad en explicaciones y recomendaciones del diagnóstico | Alta | Aprobado | Paso |
| [CP-13](#cp-13) | Etapa D: Adaptación y Control | Visualización de vista comparativa ('Original vs. Propuesta') | Alta | Aprobado | Paso |
| [CP-14](#cp-14) | Etapa D: Adaptación y Control | Acción docente: Aceptar propuesta de adaptación | Alta | Aprobado | Paso |
| [CP-16](#cp-16) | Etapa D: Adaptación y Control | Acción docente: Descartar propuesta de adaptación | Alta | Aprobado | Paso |
| [CP-20](#cp-20) | Etapa E: Exportación e Informe | Preservación de integridad del archivo original | Alta | Aprobado | Paso |
| [CP-21](#cp-21) | Criterios Transversales | Notificación explícita de procesamiento con IA externa | Alta | Aprobado | Paso |
| [CP-23](#cp-23) | Criterios Transversales | Accesibilidad y usabilidad básica de la interfaz web (UX) | Media | Aprobado | Paso |

_16 casos._

## Casos

### Etapa A: Carga e Ingreso

<a id="cp-01"></a>

#### CP-01 — Carga exitosa de archivo PDF con texto plano

| Campo | Valor |
| --- | --- |
| Prioridad | Alta |
| Estado de ejecución | Pendiente |
| Resultado | No paso |
| Fecha | 19/11/2026 |
| Navegador | Google Chrome |
| Versiones | - Backend: Rama 'Main'<br>- Frontend: Rama 'feat/frontend-flujo-vera-api' |

**Descripción**

Verificar que el sistema permita subir un archivo .pdf estándar con texto plano, extrayendo el contenido y manteniendo su estructura sin errores ni congelamientos.

**Pasos**

1. Ingresar a la pantalla inicial de carga de materiales.
2. Seleccionar la opción de subir archivo y elegir un .pdf válido que contenga solo texto (títulos y párrafos).
3. Confirmar la carga y aguardar el procesamiento.
4. Verificar en pantalla que el texto se visualice íntegro, legible y respetando su estructura original.

**Observaciones / evidencia**

Pasos 1,2 y 3 satisfactorios.

Paso 4: NO es posible visualizar la estructura interna del archivo cargado.

Resultado: Se queda en el Analisis por mas de 15 minutos.

---

<a id="cp-02"></a>

#### CP-02 — Carga exitosa de archivo PDF con imágenes incrustadas

| Campo | Valor |
| --- | --- |
| Prioridad | Alta |
| Estado de ejecución | Pendiente |
| Resultado | No paso |
| Fecha | 19/11/2026 |
| Navegador | Google Chrome |
| Versiones | - Backend: Rama 'Main'<br>- Frontend: Rama 'feat/frontend-flujo-vera-api' |

**Descripción**

Validar que al subir un .pdf que contiene gráficos o imágenes, la aplicación extraiga tanto el texto como las imágenes correctamente para su posterior análisis.

**Pasos**

1. Preparar un archivo .pdf que combine bloques de texto con al menos 2 imágenes o gráficos incrustados.
2. Cargar el archivo desde el módulo de ingreso.
3. Verificar que el sistema finalice la extracción sin errores.
4. Comprobar que tanto el texto como las imágenes sean detectados y queden disponibles para el escáner.

**Observaciones / evidencia**

Pasos 1,2 y 3 satisfactorios.

Paso 4: NO es posible visualizar la estructura interna del archivo cargado.

Resultado: Se queda en el Analisis por mas de 15 minutos.

---

<a id="cp-03"></a>

#### CP-03 — Ingreso de material mediante pegado directo de texto

| Campo | Valor |
| --- | --- |
| Prioridad | Alta |
| Estado de ejecución | Pendiente |
| Resultado | — |
| Fecha | 19/11/2026 |
| Navegador | Google Chrome |
| Versiones | - Backend: Rama 'Main'<br>- Frontend: Rama 'feat/frontend-flujo-vera-api' |

**Descripción**

Comprobar que al pegar texto plano o con formato directamente en el área de texto de la interfaz, el sistema lo procese e interprete correctamente.

**Pasos**

1. Seleccionar la opción de ingreso directo de texto en la interfaz.
2. Copiar un fragmento de una clase (con títulos, viñetas y párrafos) y pegarlo en el campo habilitado.
3. Hacer clic en 'Continuar' o 'Analizar'.
4. Verificar que el contenido pegado se conserve sin pérdida de caracteres ni bloqueos.

**Observaciones / evidencia**

Pasos 1,2 y 3 satisfactorios.

Paso 4: NO es posible visualizar la estructura interna del archivo cargado.

---

<a id="cp-04"></a>

#### CP-04 — Validación de formatos de archivo no soportados

| Campo | Valor |
| --- | --- |
| Prioridad | Media |
| Estado de ejecución | Pendiente |
| Resultado | Paso |
| Fecha | 19/11/2026 |
| Navegador | Google Chrome |
| Versiones | - Backend: Rama 'Main'<br>- Frontend: Rama 'feat/frontend-flujo-vera-api' |

**Descripción**

Intentar cargar archivos con extensiones fuera del alcance del MVP (ej. .jpg, .mp4, .exe, o .docx/.pptx si no están habilitados) y verificar que el sistema muestre un mensaje de error claro sin romperse.

**Pasos**

1. Acceder al selector de carga de archivos.
2. Intentar subir un archivo con formato no admitido (ej. imagen.jpg o video.mp4).
3. Observar la respuesta del sistema.
4. Verificar que rechace el archivo, muestre un mensaje claro indicando los formatos permitidos (PDF/Texto) y permita reintentar sin recargar la página.

**Observaciones / evidencia**

- Directamente no permite cargar un archivo con diferente a pdf y docx

---

<a id="cp-05"></a>

#### CP-05 — Manejo de errores ante archivos dañados o vacíos

| Campo | Valor |
| --- | --- |
| Prioridad | Media |
| Estado de ejecución | Pendiente |
| Resultado | — |
| Fecha | 19/11/2026 |
| Navegador | Google Chrome |
| Versiones | - Backend: Rama 'Main'<br>- Frontend: Rama 'feat/frontend-flujo-vera-api' |

**Descripción**

Subir un archivo .pdf corrupto, protegido con contraseña o completamente en blanco, verificando que la aplicación controle la excepción e informe al docente de manera comprensible.

**Pasos**

1. Intentar cargar un archivo .pdf en blanco (0 bytes) o corrupto.
2. Repetir la prueba con un .pdf protegido con contraseña.
3. Verificar que la aplicación no se congele ni muestre errores técnicos de código.
4. Confirmar que se exhiba una alerta amigable solicitando un archivo válido.

**Observaciones / evidencia**

Pasos 1,2 y 3 satisfactorios.

Paso 4: NO es posible visualizar la estructura interna del archivo cargado.

Resultado: Luego de Analizar trae solo el mock de prueba.

---

### Etapa B: Escáner IA

<a id="cp-06"></a>

#### CP-06 — Detección de barreras de comprensión (Lenguaje y consignas)

| Campo | Valor |
| --- | --- |
| Prioridad | Alta |
| Estado de ejecución | Aprobado |
| Resultado | Paso |
| Fecha | 14/11/2026 |
| Navegador | Google Chrome |
| Versiones | - Backend: Rama 'Main'<br>- Frontend: Rama 'feat/frontend-flujo-vera-api' |

**Descripción**

Analizar un texto con vocabulario técnico complejo, párrafos excesivamente largos y consignas con múltiples acciones juntas. Verificar que el escáner híbrido (reglas + IA) identifique estas barreras de comprensión.

**Pasos**

1. Ingresar un material que incluya tecnicismos sin explicar, párrafos de más de 10 líneas y una consigna compuesta por 3 o más acciones seguidas.
2. Ejecutar el escáner de accesibilidad.
3. Revisar la sección 'Comprensión' del análisis.
4. Verificar que tanto las reglas automáticas como la IA marquen los fragmentos complejos y consignas extensas como barreras.

**Observaciones / evidencia**

- realiza los procesos acorde a lo esperado.
- se evidencia demora en el analisis de IA que 
excede a lo esperado.  
- ejecuta y modifica las barreras adaptando las mismas.

---

<a id="cp-07"></a>

#### CP-07 — Evaluación de estructura y jerarquía del contenido

| Campo | Valor |
| --- | --- |
| Prioridad | Alta |
| Estado de ejecución | Aprobado |
| Resultado | Paso |
| Fecha | 01/12/2026 |
| Navegador | Google Chrome |
| Versiones | https://had-scanner.vercel.app/ |

**Descripción**

Ingresar un material desorganizado (sin títulos, sin subtítulos ni listas) y comprobar que el escáner detecte y señale las fallas de jerarquía y organización general.

**Pasos**

1. Cargar un bloque continuo de texto plano sin encabezados, subtítulos ni listas numeradas/viñetas.
2. Iniciar el escaneo de accesibilidad.
3. Inspeccionar la dimensión 'Estructura'.
4. Verificar que el sistema alerte sobre la falta de jerarquía visual y organización temática.

**Observaciones / evidencia**

-realiza el procesos paso a paso.
- alerta sobre las diferentes variables 
de jerarquia.
-

---

<a id="cp-08"></a>

#### CP-08 — Detección de imágenes sin texto alternativo (Alt-Text)

| Campo | Valor |
| --- | --- |
| Prioridad | Alta |
| Estado de ejecución | Bloqueado |
| Resultado | No paso |
| Fecha | 01/12/2026 |
| Navegador | Google Chrome |
| Versiones | — |

**Descripción**

Procesar un material con imágenes que carecen de descripción alternativa y validar que el módulo de accesibilidad visual las identifique como una barrera.

**Pasos**

1. Subir un PDF que contenga imágenes o diagramas sin descripción textual asociada.
2. Ejecutar el análisis del escáner.
3. Revisar los hallazgos en la dimensión 'Accesibilidad visual'.
4. Confirmar que cada imagen sin descripción sea señalada como una barrera detectada.

**Observaciones / evidencia**

por el momento la app no cuenta con este recurso

---

### Etapa C: Diagnóstico

<a id="cp-09"></a>

#### CP-09 — Clasificación por niveles de atención en el diagnóstico

| Campo | Valor |
| --- | --- |
| Prioridad | Alta |
| Estado de ejecución | Aprobado |
| Resultado | Paso |
| Fecha | 02/12/2026 |
| Navegador | Google Chrome |
| Versiones | — |

**Descripción**

Verificar que los resultados del análisis se agrupen por categoría (Comprensión, Estructura, Visual) y se clasifiquen correctamente bajo las etiquetas: Correcto, Para revisar y Barrera detectada.

**Pasos**

1. Analizar un documento mixto (con secciones bien estructuradas, textos moderadamente complejos e imágenes sin alt-text).
2. Visualizar la pantalla de diagnóstico.
3. Verificar que los resultados estén agrupados por dimensión.
4. Confirmar que cada ítem tenga asignada su etiqueta visual correspondiente: Correcto (verde), Para revisar (amarillo) o Barrera detectada (rojo).

**Observaciones / evidencia**

la app logra identificar y clasificar los diferentes niveles de dimensiòn.
no realiza clasificaciòn de imagenes.
reliza distinciòn de etiquetas segùn el resulado

---

<a id="cp-11"></a>

#### CP-11 — Claridad en explicaciones y recomendaciones del diagnóstico

| Campo | Valor |
| --- | --- |
| Prioridad | Alta |
| Estado de ejecución | Aprobado |
| Resultado | Paso |
| Fecha | 02/12/2026 |
| Navegador | Google Chrome |
| Versiones | https://had-scanner.vercel.app/ |

**Descripción**

Revisar cada barrera detectada en el panel de resultados y verificar que incluya una explicación en lenguaje sencillo (por qué es un obstáculo) y una acción concreta sugerida para resolverla.

**Pasos**

1. Desplegar el detalle de al menos 3 barreras detectadas en el diagnóstico.
2. Leer la explicación asociada a cada hallazgo.
3. Verificar que esté redactada en lenguaje claro para el docente (sin jerga técnica excesiva) e incluya una recomendación accionable.

**Observaciones / evidencia**

En los textos cargados en la app se logro cumplir con los pasos detallados.

---

### Etapa D: Adaptación y Control

<a id="cp-13"></a>

#### CP-13 — Visualización de vista comparativa ('Original vs. Propuesta')

| Campo | Valor |
| --- | --- |
| Prioridad | Alta |
| Estado de ejecución | Aprobado |
| Resultado | Paso |
| Fecha | 02/12/2026 |
| Navegador | Google Chrome |
| Versiones | https://had-scanner.vercel.app/ |

**Descripción**

Comprobar que antes de aplicar cualquier cambio, la interfaz muestre lado a lado (o de forma claramente contrastada) el texto original frente a la propuesta generada por la IA.

**Pasos**

1. Generar una propuesta de adaptación sobre cualquier bloque de texto.
2. Observar la interfaz de revisión.
3. Verificar que se visualice claramente el 'Contenido original' y la 'Propuesta de adaptación' de manera simultánea y diferenciada antes de tomar una decisión.

**Observaciones / evidencia**

Se generaron los pasos con normalidad,
al finalizar el analisis se muestra el documento original y la adaptaciòn

---

<a id="cp-14"></a>

#### CP-14 — Acción docente: Aceptar propuesta de adaptación

| Campo | Valor |
| --- | --- |
| Prioridad | Alta |
| Estado de ejecución | Aprobado |
| Resultado | Paso |
| Fecha | 01/12/2026 |
| Navegador | Google Chrome |
| Versiones | https://had-scanner.vercel.app/ |

**Descripción**

Hacer clic en 'Aceptar' sobre una sugerencia de la IA y verificar que el cambio quede marcado para incluirse en la versión final del material.

**Pasos**

1. Revisar una propuesta generada por la IA en la vista comparativa.
2. Hacer clic en el botón 'Aceptar'.
3. Verificar que el estado de la sugerencia cambie visualmente a 'Aceptada' y que el texto propuesto quede confirmado para el documento final.

**Observaciones / evidencia**

La app cumolimento cada uno de los passos de menera correcta

---

<a id="cp-16"></a>

#### CP-16 — Acción docente: Descartar propuesta de adaptación

| Campo | Valor |
| --- | --- |
| Prioridad | Alta |
| Estado de ejecución | Aprobado |
| Resultado | Paso |
| Fecha | 01/12/2026 |
| Navegador | Google Chrome |
| Versiones | https://had-scanner.vercel.app/ |

**Descripción**

Seleccionar 'Descartar' sobre una sugerencia y validar que la propuesta se ignore y se mantenga el fragmento original sin alteraciones.

**Pasos**

1. Revisar una propuesta de la IA en la vista comparativa.
2. Hacer clic en el botón 'Descartar'.
3. Verificar que la propuesta quede anulada y que el sistema conserve intacto el fragmento original del docente.

**Observaciones / evidencia**

Al finalizar la revisiòn del documento arroja una una opciòn de propuesta, al denegar la misma regresa l estado anterior.

---

### Etapa E: Exportación e Informe

<a id="cp-20"></a>

#### CP-20 — Preservación de integridad del archivo original

| Campo | Valor |
| --- | --- |
| Prioridad | Alta |
| Estado de ejecución | Aprobado |
| Resultado | Paso |
| Fecha | 01/12/2026 |
| Navegador | Google Chrome |
| Versiones | https://had-scanner.vercel.app/ |

**Descripción**

Comparar el archivo original cargado al inicio con el estado tras finalizar la exportación, verificando que el archivo fuente no haya sido sobrescrito ni alterado en ningún momento.

**Pasos**

1. Guardar una copia de control del archivo PDF original antes de subirlo.
2. Completar todo el ciclo de análisis, adaptación y descarga.
3. Verificar que el archivo descargado se genere como un nuevo archivo y que el original en el equipo (o en sesión si permite descarga) permanezca 100% inalterado.

**Observaciones / evidencia**

Al finalizar la adaptaciòn del documento, se verifica que el doumento original que de sin cambios, el resultado es positivo

---

### Criterios Transversales

<a id="cp-21"></a>

#### CP-21 — Notificación explícita de procesamiento con IA externa

| Campo | Valor |
| --- | --- |
| Prioridad | Alta |
| Estado de ejecución | Aprobado |
| Resultado | Paso |
| Fecha | 02/12/2026 |
| Navegador | Google Chrome |
| Versiones | https://had-scanner.vercel.app/ |

**Descripción**

Verificar que antes o durante el envío de datos a la API de Gemini, la interfaz informe de manera visible al docente que su material será procesado por un servicio externo de Inteligencia Artificial.

**Pasos**

1. Iniciar la carga de un material y avanzar hacia el escáner/adaptación con IA.
2. Revisar avisos, banners o modales informativos en pantalla.
3. Confirmar que exista una notificación clara advirtiendo que el contenido será procesado mediante un servicio externo de Inteligencia Artificial.

**Observaciones / evidencia**

Al iniciarel procesamiento de un documento aparece una notificaciòn donde avisa que pueden aparecer demoras ya que el procesamiento del documento se esta realizando por medio de IA externa.

---

<a id="cp-23"></a>

#### CP-23 — Accesibilidad y usabilidad básica de la interfaz web (UX)

| Campo | Valor |
| --- | --- |
| Prioridad | Media |
| Estado de ejecución | Aprobado |
| Resultado | Paso |
| Fecha | 02/12/2026 |
| Navegador | Google Chrome |
| Versiones | https://had-scanner.vercel.app/ |

**Descripción**

Navegar por todo el flujo utilizando únicamente el teclado (tecla Tab), verificar el contraste de colores de los indicadores (verde/amarillo/rojo) y comprobar que la interfaz sea responsive y clara en distintos navegadores.

**Pasos**

1. Recorrer la aplicación usando exclusivamente las teclas Tab, Shift+Tab y Enter, verificando que el foco sea visible en todos los botones.
2. Validar que los indicadores de estado (Correcto/Revisar/Barrera) combinen color con texto o íconos.
3. Probar la visualización en Chrome y Firefox, y redimensionar la ventana para comprobar diseño responsive.

**Observaciones / evidencia**

la revisiòn de navegaciòn con la tecla tab 
funciona correctamente, no se visualizan
interferencias ni errores al recorrer y seleccionar desde el recorrido del teclado, 
las pruebas se realizaron en diferentes entornos, pc de escritorio y notebock.

---

## Resumen QA

**TABLERO DE CONTROL Y COBERTURA DE PRUEBAS (QA)**

- Métricas dinámicas vinculadas a la pestaña 'Casos de Prueba'
### 1. Distribución por Etapa / Módulo

| Etapa / Módulo | Total Casos | % Cobertura |
| --- | --- | --- |
| Etapa A: Carga e Ingreso | 5 | 31.2% |
| Etapa B: Escáner IA | 3 | 18.8% |
| Etapa C: Diagnóstico | 2 | 12.5% |
| Etapa D: Adaptación y Control | 3 | 18.8% |
| Etapa E: Exportación e Informe | 1 | 6.2% |
| Criterios Transversales | 2 | 12.5% |
| Total General | 16 | 100% |

### 2. Avance de Ejecución

| Estado | Cantidad | % Avance |
| --- | --- | --- |
| Pendiente | 5 | 31.2% |
| Aprobado | 10 | 62.5% |
| Fallido | 0 | 0% |
| Bloqueado | 1 | 6.2% |
| Total Ejecutado / Planificado | 16 | 100% |
