# Documento de Análisis y Diseño del sistema

# Equipo de Trabajo

***EBP09***

## Responsables

1000899809 - María Camila Cabarcas Berrío

1020108044 - Cristian Sánchez García

1000869230 - Anderson Valencia Bermúdez

1052412265 - Diego Alejandro Vergara Ruiz

## Historia de revisiones

| Fecha          | Versión | Descripción  | Autor      |
|----------------|---------|--------------|------------|
| \<dd/mm/aaaa\> | \<x.x\> | \<detalles\> | \<nombre\> |
|                |         |              |            |
|                |         |              |            |

# Modelo de Análisis y Diseño

# Resumen ejecutivo

El presente proyecto propone el desarrollo de una **aplicación de gestión financiera personal con enfoque preventivo**, orientada a ayudar a los usuarios a organizar, analizar y controlar su información económica de manera sencilla e intuitiva.

A lo largo del documento se describe de forma integral el diseño del sistema, incluyendo su **contexto, objetivos, arquitectura funcional, metodología de desarrollo, roadmap por sprints y análisis sistémico del problema financiero**. Además, se aborda la problemática desde una perspectiva estructurada, identificando las principales debilidades en la gestión del dinero y proponiendo una solución tecnológica centrada en la prevención.

El sistema se basa en tres conceptos clave:

- **Estructuración de datos**: registro organizado de ingresos y gastos

- **Análisis financiero**: interpretación de hábitos y comportamiento económico

- **Control preventivo**: generación de alertas y recomendaciones

El propósito general del proyecto es **mejorar la toma de decisiones financieras de los usuarios**, evitando desequilibrios económicos, endeudamiento y falta de ahorro.

El módulo principal del sistema se enfoca en:

- Registro de información financiera

- Análisis automático de datos

- Generación de alertas y recomendaciones

Los principales interesados son:

- **Estudiantes**

- **Personas con ingresos variables**

- Usuarios con **baja educación financiera**

Estos presentan necesidades como:

- Comprender en qué gastan su dinero

- Tener control sobre sus finanzas

- Aprender a ahorrar y planificar

Y enfrentan obstáculos como:

- Falta de herramientas intuitivas

- Desconocimiento financiero

- Ausencia de hábitos de control

El proyecto tiene como objetivo desarrollar un **Producto Mínimo Viable (MVP)** dividido en tres fases:

1.  Registro financiero

2.  Análisis de datos

3.  Control preventivo

En cuanto a su alcance, el sistema está diseñado para usuarios individuales y busca sentar las bases para futuras funcionalidades más avanzadas.

# Contexto y Objetivos

## Propósito del Proyecto

El proyecto surge ante la problemática generalizada de la **mala gestión de las finanzas personales**, especialmente en personas con ingresos variables o con poca educación financiera.

Se busca resolver:

- La falta de control sobre ingresos y gastos

- La ausencia de planificación financiera

- El desconocimiento del estado económico personal

- El uso impulsivo del dinero

La solución consiste en una aplicación que no solo registre información, sino que **analice y prevenga problemas financieros**.

## Usuarios e Interesados

### Perfil

- Estudiantes

- Jóvenes adultos

- Personas con ingresos variables

- Usuarios sin formación financiera

### Necesidades

- Saber cuánto dinero tienen disponible

- Controlar sus gastos

- Organizar sus finanzas

- Recibir orientación financiera

### Obstáculos

- Baja educación financiera

- Falta de disciplina económica

- Herramientas complejas o poco intuitivas

- Ausencia de seguimiento de gastos

## Objetivos del Sistema y Alcance del Módulo

### Objetivo General

Desarrollar una aplicación que permita **registrar, analizar y controlar la información financiera personal**.

### Objetivos Específicos

- Registrar ingresos y gastos

- Clasificar transacciones

- Calcular balances automáticamente

- Generar reportes y visualizaciones

- Crear presupuestos

- Implementar alertas

- Generar recomendaciones

### Alcance

El sistema incluye:

- Gestión de datos financieros

- Análisis de hábitos de consumo

- Control preventivo mediante alertas

Está limitado a:

- Usuarios individuales

- Funcionalidades básicas de un MVP

## Visión del Producto

Se proyecta una aplicación:

- Intuitiva y fácil de usar

- Capaz de interpretar datos financieros automáticamente

- Que actúe como un **asistente financiero personal**

El resultado final esperado es una herramienta que:

- Ayude al usuario a tomar decisiones informadas

- Prevenga problemas económicos

- Mejore su estabilidad financiera

<!-- -->

-

# Análisis del problema

La gestión financiera personal presenta múltiples dificultades que afectan directamente la estabilidad económica de los usuarios.

### Problemas principales identificados

- Falta de claridad sobre el dinero disponible

- Desconocimiento de gastos

- Ausencia de ahorro

- Mala planificación

- Gastos impulsivos

- Endeudamiento frecuente

- Falta de herramientas tecnológicas adecuadas

Estos problemas se agrupan en cinco categorías:

1.  **Control financiero**

2.  **Planificación**

3.  **Educación financiera**

4.  **Comportamiento de consumo**

5.  **Tecnología y soporte**

El problema central radica en que los usuarios:

- No registran correctamente su información

- No analizan sus hábitos

- No cuentan con herramientas que les ayuden a prevenir errores

Esto genera un ciclo de malas decisiones económicas.

## Análisis sistémico de la situación problemática

<img src="C:\Users\CRIST\Desktop\github\media/media/image6.png" style="width:6.1378in;height:3.61111in" />

***Tabla.1.** Tabla de análisis de afinidad que clasifica los principales factores de riesgo y comportamiento del usuario según su impacto en el sistema, priorizándolos por grado de afinidad y justificando su influencia en la confiabilidad, adopción y precisión de la información financiera.*

<img src="C:\Users\CRIST\Desktop\github\media/media/image13.png" style="width:6.1378in;height:3.26389in" />

***Tabla.2.** Tabla de priorización de asignación de prioridades que organiza las categorías identificadas según su nivel de importancia dentro del sistema, acompañadas de una justificación técnica que explica su impacto en la validez del balance financiero, la diferenciación del producto y la evolución funcional de la aplicación.*

**Matriz de Influencia**

Se analiza la relación entre variables mediante la escala:

0 = Influencia nula\
1 = Influencia mínima\
2 = Influencia media\
3 = Influencia máxima

<img src="C:\Users\CRIST\Desktop\github\media/media/image10.png" style="width:6.1378in;height:2.79167in" />

***Tabla.3.** En la anterior matriz, por ejemplo, se considera que el **Bajo Control Financiero** tiene una influencia máxima en el **Alto Comportamiento de Consumo** (ver celda en rojo), lo que indica que una deficiente gestión del dinero impacta directamente en el aumento de gastos impulsivos y el endeudamiento.*

> *Así mismo, se definió que el **Bajo soporte tecnológico** tiene una influencia mínima en la **Baja educación financiera** (ver celda en naranja), lo cual evidencia que, aunque la tecnología contribuye al proceso, su impacto directo sobre el conocimiento financiero del usuario es limitado.*
>
> *Obtener el **Total Activo** permite identificar cuánta influencia ejerce una variable sobre las demás (suma por filas), mientras que el **Total Pasivo** representa el grado de influencia que tienen las demás variables sobre la analizada (suma por columnas).*
>
> ***Cociente C:** Valor obtenido al dividir la suma activa de cada elemento por su suma pasiva.\
> – El elemento con el cociente más alto corresponde a la variable más activa del sistema (en este caso, Tecnología y Soporte), mientras que el elemento con el menor cociente corresponde a la variable más dependiente (Comportamiento de Consumo).*
>
> ***Producto P:** Valor obtenido al multiplicar la suma activa de cada elemento por su suma pasiva.\
> – El elemento con el valor de producto más alto es el elemento crítico (Control Financiero), mientras que el producto menor corresponde a la variable independiente dentro del sistema.*

El problema se analiza como un sistema compuesto por variables interrelacionadas:

- **BCF**: Bajo control financiero

- **BPla**: Baja planificación

- **BEF**: Baja educación financiera

- **ACons**: Alto consumo impulsivo

- **BTec**: Baja tecnología y soporte

## Relaciones del Sistema

Se identificó que:

- El **bajo control financiero** influye fuertemente en el consumo impulsivo

- La **tecnología y soporte** impacta en casi todas las variables

- El **comportamiento de consumo** depende de las demás

## Ponderación de las variables

**Mayor Cociente (Variable Activa):** BTec (1.60)

**Mayor Producto (Variable Crítica):** BCF (72)

A partir de la matriz de influencia se procede a calcular el **Total Activo** (suma por filas) y el **Total Pasivo** (suma por columnas) para cada una de las variables identificadas.

Posteriormente, estas variables se ubican en un **gráfico de influencia versus dependencia**, lo que permite clasificarlas según su comportamiento dentro del sistema.

De acuerdo con la ubicación en los cuadrantes del gráfico, se identifican las siguientes categorías:

## Clasificación de Variables

### Variables Activas (Alta influencia, baja dependencia)

- Tecnología y Soporte (BTec)

- Control Financiero (BCF)

Son las más importantes para intervenir.

### Variables Críticas (Alta influencia, alta dependencia)

- Educación Financiera (BEF)

- Planificación (BPla)

Dependen de otras variables, requieren intervención indirecta.

### Variable Reactiva (Baja influencia, alta dependencia)

- Comportamiento de Consumo (ACons)

Es un resultado del sistema.

## Interpretación del Análisis

- **BTec (Tecnología)** tiene el mayor impacto en el sistema

- **BCF (Control financiero)** es la variable más crítica

- **ACons (Consumo)** refleja el resultado de todo el sistema

## Propuesta de Solución basada en el análisis

La solución propuesta (la aplicación) interviene directamente en las variables más estratégicas:

### 1. Tecnología y Soporte

- Plataforma intuitiva

- Herramientas accesibles

- Visualización clara de datos

### 2. Control Financiero

- Registro de ingresos y gastos

- Seguimiento constante

- Cálculo automático de balance

## Impacto esperado

Al intervenir estas variables:

- Mejora la planificación

- Aumenta la educación financiera

- Disminuye el consumo impulsivo

En consecuencia, el sistema:

2.  Rompe el ciclo de mala gestión financiera

3.  Promueve decisiones informadas

4.  Mejora la estabilidad económica del usuario

## Modelo conceptual (dominio)

> <img src="C:\Users\CRIST\Desktop\github\media/media/image18.png" style="width:6.76042in;height:4.00659in" alt="El diagrama MER muestra la estructura de la base de datos del sistema, incluyendo entidades, atributos y relaciones necesarias para gestionar la información financiera de los usuarios. " />

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"></th>
</tr>
<tr>
<th style="text-align: left;"><p><em><strong>Image.1</strong>. El diagrama MER muestra la estructura de la base de datos del sistema, incluyendo entidades,</em></p>
<p><em>atributos y relaciones necesarias para gestionar la información financiera de los usuarios.</em></p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

## Diagramas de Casos de Uso

<img src="C:\Users\CRIST\Desktop\github\media/media/image20.png" style="width:2.52482in;height:7.83315in" />

> ***Imag.2**. Los diagramas representan las principales interacciones del usuario con el sistema, incluyendo autenticación,*
>
> registro de transacciones y consulta del historial financiero.

## Diagrama de Procesos

A cada historia de usuario se le implementó su diagrama de procesos, hay algunos que cuentan con subprocesos, e incluso la historia de usuario “Ver categorías disponibles” es un subproceso de las historias de usuario “Registrar una transacción de ingreso/gasto”.

1.  Crear cuenta\
    \
    <img src="C:\Users\CRIST\Desktop\github\media/media/image16.png" style="width:6.1378in;height:3.09722in" />

***Imag.3**. El diagrama muestra el proceso de inicio de sesión del usuario, incluyendo la validación de credenciales y las posibles respuestas del sistema en caso de éxito o error.*

1.1. Registrarse

<img src="C:\Users\CRIST\Desktop\github\media/media/image7.png" style="width:6.1378in;height:3.375in" />

***Image.4.** El diagrama muestra el proceso de registro de usuario, incluyendo el ingreso de datos, su validación y la confirmación o notificación de error por parte del sistema.*

2.  Registrar transacción de gasto

<img src="C:\Users\CRIST\Desktop\github\media/media/image9.png" style="width:6.1378in;height:3.125in" />

***Image.5.** El diagrama muestra el proceso de registro de gastos, incluyendo el ingreso de los datos, su validación y la confirmación o notificación de error por parte del sistema.*

2.1. Asignar categoría a una transacción

<img src="C:\Users\CRIST\Desktop\github\media/media/image14.png" style="width:6.1378in;height:4.80556in" />

***Image.6**. El diagrama muestra el proceso de asignación de categoría a una transacción, incluyendo la selección de la categoría y la actualización de la información por parte del sistema.*

3.  Registrar transacción de ingreso

<img src="C:\Users\CRIST\Desktop\github\media/media/image4.png" style="width:6.1378in;height:3.11111in" />

***Image.7.** El diagrama muestra el proceso de registro de ingresos, incluyendo el ingreso de los datos, su validación y la confirmación o notificación de error por parte del sistema.*

3.1. Asignar categoría a una transacción

<img src="C:\Users\CRIST\Desktop\github\media/media/image14.png" style="width:6.1378in;height:4.80556in" />

***Image.8.** El flujo inicia cuando el usuario abre la lista de categorías, luego el sistema carga las categorías disponibles. Después, el usuario selecciona la categoría más adecuada, y el proceso finaliza.*

4.  Ver historial de transacciones

<img src="C:\Users\CRIST\Desktop\github\media/media/image15.png" style="width:6.1378in;height:4.59722in" />

***Image.9.** El proceso inicia cuando el sistema carga todas las transacciones. Luego, el usuario visualiza todas las transacciones y decide el tipo de transacción a filtrar. Finalmente, el sistema muestra las transacciones filtradas y el proceso termina.*

Link de BPMN (Word): [<u>https://docs.google.com/document/d/1orwHoAggYt9_KA44YmrRZbshIrK3uyk-YLl7QSAOz-g/edit?usp=sharing</u>](https://docs.google.com/document/d/1orwHoAggYt9_KA44YmrRZbshIrK3uyk-YLl7QSAOz-g/edit?usp=sharing)

# 

# Requerimientos y Experiencia de Usuario

## User Story Mapping.

**HU 1.1.1 Crear cuenta de usuario**

**Prioridad:** 1

**Descripción:** <span class="mark">Como usuario nuevo, quiero crear una cuenta en la aplicación, para gestionar mi información financiera.</span>

**Criterios de aceptación:**

- **<span class="mark">Escenario 1: Registro exitoso con datos válidos:</span>**

> <span class="mark">Dado que el usuario está en la pantalla de registro, cuando ingresa un correo válido, una contraseña válida y confirma la contraseña, entonces el sistema debe crear la cuenta y mostrar un mensaje de "Registro exitoso"</span>

- **<span class="mark">Escenario 2: Intento de registro con correo inválido:</span>**

> <span class="mark">Dado que el usuario está en la pantalla de registro, cuando ingresa un correo con formato inválido e intenta registrarse, entonces el sistema debe mostrar un mensaje indicando que el correo no es válido y no debe crear la cuenta.</span>

- **<span class="mark">Escenario 3: Intento de registro con correo ya registrado:</span>**

> <span class="mark">Dado que el usuario está en la pantalla de registro, cuando ingresa un correo ya registrado y envía el formulario, entonces el sistema debe mostrar un mensaje indicando que el correo ya está en uso.</span>

- **<span class="mark">Escenario 4: Contraseñas no coinciden:</span>**

> <span class="mark">Dado que el usuario está en la pantalla de registro, cuando ingresa contraseñas que no coinciden e intenta registrarse, entonces el sistema debe mostrar un mensaje indicando que las contraseñas deben coincidir y no debe crear la cuenta.</span>

- **<span class="mark">Escenario 5: Contraseña no cumple requisitos de seguridad:</span>**

> <span class="mark">Dado que el usuario está en la pantalla de registro, cuando ingresa una contraseña que no cumple con los requisitos de seguridad o contiene caracteres inválidos, entonces el sistema debe mostrar un mensaje indicando que la contraseña es inválida y debe ingresar una contraseña válida.</span>

- **<span class="mark">Escenario 6: Nombre inválido:</span>**

> <span class="mark">Dado que el usuario está en la pantalla de registro, cuando ingresa un nombre que no cumple con el mínimo de caracteres o contiene caracteres no válidos, entonces el sistema debe mostrar un mensaje indicando que el nombre es inválido.</span>

- **<span class="mark">Escenario 7: Apellido inválido:</span>**

> <span class="mark">Dado que el usuario está en la pantalla de registro, cuando ingresa un apellido que no cumple con el mínimo de caracteres o contiene caracteres no válidos, entonces el sistema debe mostrar un mensaje indicando que el apellido es inválido.</span>

- **<span class="mark">Escenario 8: Campos obligatorios vacíos:</span>**

> <span class="mark">Dado que el usuario está en la pantalla de registro, cuando intenta registrarse sin completar los campos obligatorios (nombre, apellido, correo o contraseña), entonces el sistema debe mostrar un mensaje indicando que todos los campos deben ser completados.</span>

**<span class="mark">HU 2.1.2 Registrar monto de un ingreso</span>**

<span class="mark">**Prioridad:** 1</span>

<span class="mark">**Descripción:** Como usuario registrado, una vez iniciada sesión quiero poder registrar el monto de un ingreso, para llevar control de mis ingresos diarios.</span>

<span class="mark">**Criterios de aceptación:**\
\
**Escenario 1: Registro de monto exitoso:**</span>

> <span class="mark">Dado que el usuario está autenticado, cuando ingresa un monto válido (mayor que 0), entonces el sistema debe guardar el ingreso correctamente.</span>

- **<span class="mark">Escenario 2: Validación de monto obligatorio:</span>**

> <span class="mark">Dado que el usuario autenticado está en el formulario para registrar un monto, cuando intenta guardar sin ingresar un monto, entonces el sistema debe mostrar un mensaje de error indicando que el campo es obligatorio.</span>

- **<span class="mark">Escenario 3: Validación de monto exitoso:</span>**

> <span class="mark">Dado que el usuario autenticado está registrando un ingreso, cuando ingresa un monto menor a igual a cero. Entonces el sistema debe rechazar el valor y mostrar un mensaje indicando que el monto debe ser mayor a cero.</span>

- **<span class="mark">Escenario 4: Formato numérico válido:</span>**

> <span class="mark">Dado que el usuario autenticado está registrando un ingreso, cuando el usuario ingresa un valor no numérico, el sistema debe mostrar un mensaje de error indicando que el formato es inválido.</span>

- <span class="mark">**Escenario 5: Rendimiento:**</span>

> <span class="mark">Dado que el usuario está autenticado, cuando se registra un ingreso válido, entonces el sistema debe guardar la información en menos de 2 segundos.</span>

- **<span class="mark">Escenario 6: Seguridad en el registro:</span>**

> <span class="mark">Dado que un usuario no está autenticado, cuando intenta registrar un ingreso, el sistema debe impedir el acceso.</span>

**<span class="mark">HU 3.1.1 Ver historial de transacciones</span>**

<span class="mark">**Prioridad:** 1</span>

<span class="mark">Descripción: Como usuario registrado, una vez iniciada la sesión quiero ver el historial de mis transacciones, para llevar el control de mis movimientos financieros.</span>

**<span class="mark">Criterios de aceptación:</span>**

- **<span class="mark">Escenario 1: Visualización del historial:</span>**

> <span class="mark">Dado que el usuario está autenticado, cuando accede a la sección del historial, entonces el sistema debe mostrar todas las transacciones registradas en el sistema.</span>

- **<span class="mark">Escenario 2: Historial vacío:</span>**

> <span class="mark">Dado que el usuario está autenticado y no tiene transacciones registradas, cuando accede al historial de transacciones, entonces el sistema debe mostrar un mensaje indicando que no hay transacciones disponibles.</span>

- **<span class="mark">Escenario 3: Actualización del historial:</span>**

> <span class="mark">Dado que el usuario está autenticado y registró una nueva transacción, cuando consulta el historial, entonces la nueva transacción debe verse reflejada.</span>

- **<span class="mark">Escenario 4: Carga rápida del historial:</span>**

> <span class="mark">Dado que el usuario está autenticado, cuando accede al historial, entonces el sistema debe cargar en menos de 2 segundos.</span>

- **<span class="mark">Escenario 5: Seguridad en el historial:</span>**

> <span class="mark">Dado que el usuario no está autenticado, cuando intenta ingresar al historial, entonces el sistema debe denegar el acceso y solicitar la autenticación.</span>

**<span class="mark">HU 2.3.2 Ver categorias disponibles</span>**

<span class="mark">**Prioridad:** 1</span>

<span class="mark">**Descripción:** Como usuario registrado, una vez iniciada sesión quiero ver las categorías disponibles, para seleccionar la más apropiada al registrar mis movimientos financieros.</span>

**<span class="mark">Criterios de aceptación:</span>**

- **<span class="mark">Escenario 1: Visualización completa</span>**

> <span class="mark">Dado que soy un usuario autenticado y estoy en formulario de gasto/ingreso, cuando abro lista de categorías, entonces veo todas categorías predefinidas (Alimentación, Transporte, Salud, Entretenimiento, Otros).</span>

- **<span class="mark">Escenario 2: Carga rápida</span>**

> <span class="mark">Dado que soy un usuario autenticado y abro lista categorías, cuando cargo la página, entonces la lista aparece en menos de 1 segundo.</span>

- **<span class="mark">Escenario 3: Búsqueda rápida</span>**

> <span class="mark">Dado que el usuario está autenticado y existen múltiples categorías registradas, cuando ingresa un término en el campo de búsqueda, entonces el sistema debe mostrar solo las categorías que coincidan con el término ingresado.</span>

- **<span class="mark">Escenario 6: Móvil responsive</span>**

> <span class="mark">Dado que el usuario accede desde el celular, cuando abro categorías, entonces la lista se adapta sin scroll horizontal.</span>

- **<span class="mark">Escenario 5: Sin categorías</span>**

> <span class="mark">Dado que no hay categorías configuradas, cuando abro lista de categorías, entonces el sistema muestra “No hay categorías disponibles”.</span>

- **<span class="mark">Escenario 6: Selección obligatoria</span>**

> <span class="mark">Dado que el usuario está en el formulario de registro de un movimiento, cuando selecciona una categoría y presiona "Guardar", entonces el sistema debe asignar la categoría correctamente al movimiento</span>

<span class="mark">\
**HU 2.2.2 Registrar monto de un gasto**</span>

<span class="mark">**Prioridad:** 1</span>

<span class="mark">**Descripción:** Como usuario registrado, una vez iniciada sesión quiero poder registrar el monto de un gasto, para llevar control de mis egresos diarios.</span>

**<span class="mark">Criterios de aceptación:</span>**

- **<span class="mark">Escenario 1: Registro exitoso</span>**

> <span class="mark">Dado que el usuario está autenticado y se encuentra en el formulario de "Nuevo Gasto", cuando selecciona una categoría, ingresa un monto mayor a 0 y una fecha menor o igual a la actual, entonces el sistema debe guardar el gasto correctamente.</span>

- **<span class="mark">Escenario 2: Rendimiento</span>**

> <span class="mark">Dado que el usuario está autenticado y se encuentra en el formulario de "Nuevo Gasto", cuando completa el formulario con datos válidos y presiona "Guardar", entonces el sistema debe responder en menos de 2 segundos.</span>

- **<span class="mark">Escenario 3: Categoría Obligatoria</span>**

> <span class="mark">Dado que el usuario está autenticado y se encuentra en el formulario de "Nuevo Gasto", cuando intenta guardar sin seleccionar una categoría, entonces el sistema debe mostrar el mensaje "Seleccione una categoría" y no debe guardar el gasto.</span>

- **<span class="mark">Escenario 4: Monto Inválido</span>**

> <span class="mark">**\**
> Dado que el usuario está autenticado y se encuentra en el formulario de "Nuevo Gasto", cuando ingresa un monto menor o igual a 0 o deja el campo vacío y presiona "Guardar", entonces el sistema debe mostrar el mensaje "Monto inválido" y no debe guardar el gasto.</span>

- **<span class="mark">Escenario 5: Verificación en historial</span>**

> <span class="mark">Dado que el usuario está autenticado y el gasto fue guardado correctamente, cuando accede al historial de transacciones, entonces el gasto debe aparecer con la fecha, categoría y monto correctos.</span>

- **<span class="mark">Escenario 6: Responsive</span>**

> <span class="mark">Dado que el usuario está autenticado y accede desde un dispositivo móvil, cuando registra un gasto, entonces el sistema debe permitir la interacción de los campos de forma adecuada para pantallas táctiles.</span>

<img src="C:\Users\CRIST\Desktop\github\media/media/image22.png" style="width:6.1378in;height:4.84722in" />

***Image.10**. Es un User Story Map donde se organizan las funcionalidades del sistema: arriba están las épicas, debajo los features que las componen, y más abajo las historias de usuario, agrupadas por releases para planificar las entregas.*

**Link de acceso al diagrama:** [<u>USER STORY MAPPING PGLI</u>](https://miro.com/app/board/uXjVGxgZfik=/?share_link_id=772810991770)

## Mockups y Diseño Gráfico aplicando UI/UX

> <img src="C:\Users\CRIST\Desktop\github\media/media/image12.png" style="width:4.88542in;height:7.97917in" />
>
> ***Image.11**. formulario de registro, donde el usuario ingresa sus datos (nombre, apellido, correo y contraseña) para crear una cuenta.*
>
> <img src="C:\Users\CRIST\Desktop\github\media/media/image2.png" style="width:5.53916in;height:4.05327in" />
>
> ***Image.12.** Categorías disponibles, donde el usuario puede ver y buscar categorías como alimentación, transporte, salud, entretenimiento y otros para organizar sus finanzas.*
>
> <img src="C:\Users\CRIST\Desktop\github\media/media/image11.png" style="width:5.61683in;height:4.46994in" />
>
> ***Image.13.** Formulario para registrar un nuevo ingreso, donde se ingresan el monto, la categoría y la fecha, permitiendo guardar o cancelar la operación de forma rápida y sencilla*.
>
> <img src="C:\Users\CRIST\Desktop\github\media/media/image8.png" style="width:5.61625in;height:4.71994in" />
>
> ***Image.14.** Formulario para registrar un nuevo gasto, donde se selecciona la categoría, se ingresa el monto y la fecha, permitiendo guardar o cancelar la operación con validaciones básicas.*
>
> <img src="C:\Users\CRIST\Desktop\github\media/media/image17.png" style="width:5.33452in;height:2.76236in" />
>
> ***Image.15.** Sección que muestra el historial de ingresos y gastos registrados, con opciones de búsqueda y filtrado por tipo de transacción, indicando cuando no hay datos disponibles.*

# Diseño Técnico y Arquitectura

## Arquitectura del Sistema

> <img src="C:\Users\CRIST\Desktop\github\media/media/image19.jpg" style="width:5.80729in;height:3.70833in" />
>
> ***Image.16.** Representación de la arquitectura de despliegue de la aplicación de finanzas personales, mostrando la interacción entre el frontend, backend y base de datos en distintos entornos.*
>
> **ARQUITECTURA HEXAGONAL (CLEAN ARCHITECTURE - ADAPTADORES Y PUERTOS)**
>
> La aplicación se fundamenta en el patrón de Arquitectura Hexagonal, propuesto originalmente por Alistair Cockburn. La premisa central de este diseño es el aislamiento absoluto de la lógica de negocio (el núcleo) respecto a los mecanismos de entrega y persistencia.

1.  **Distribución de Componentes por Capas**

- **Dominio (Core):** Representa el estrato de mayor abstracción. Contiene las entidades y las reglas de negocio que son independientes de cualquier tecnología. Al ser agnóstico a frameworks, se garantiza que el activo más valioso de la organización (su lógica) no sufra de obsolescencia tecnológica.

- **Capa de Aplicación (Casos de Uso):** Actúa como orquestadora de los procesos. Mediante la implementación de Puertos (Interfaces), define el contrato de lo que el sistema es capaz de realizar. Esta capa asegura que la lógica de flujo sea coherente y segregada, siguiendo el Principio de Responsabilidad Única (SRP).

- **Capa de Infraestructura (Adaptadores):** Constituye el borde del sistema. Aquí residen los Adaptadores, los cuales traducen los requerimientos del mundo exterior (HTTP/REST, JPA/SQL) al lenguaje del dominio. Esta separación permite que la infraestructura sea intercambiable sin afectar al núcleo.

> <img src="C:\Users\CRIST\Desktop\github\media/media/image21.png" style="width:6.1378in;height:3.875in" />
>
> ***Image.17.** Ilustración del diseño arquitectónico basado en capas, donde se separan dominio, aplicación e infraestructura, destacando la organización y responsabilidades de cada nivel.*

2.  **Distribución en la Infraestructura Tecnológica**

La disposición de los componentes de software sobre la infraestructura física y lógica ha sido diseñada bajo criterios de ortogonalidad y paridad de entornos.

**Justificación del Stack Tecnológico**

| **Componente** | **Tecnología** | **Justificación** |
|----|----|----|
| **Runtime de Ejecución** | Java 21 (LTS) | El uso de la versión *Long Term Support* garantiza estabilidad. El empleo de “records” para los comandos de aplicación minimiza el estado mutable y el código redundante (*boilerplate*), favoreciendo la inmutabilidad de los datos en tránsito. |
| **Framework de Aplicación** | Spring Boot 3.x | Actúa como el facilitador de la inyección de dependencias, permitiendo un acoplamiento débil entre los componentes de infraestructura y los puertos de aplicación. |
| **Motor de Persistencia** | PostgreSQL 16 | Se optó por un sistema de gestión de bases de datos relacionales (RDBMS) para asegurar el cumplimiento de las propiedades ACID (*Atomicity, Consistency, Isolation, Durability*), críticas en el manejo de transacciones financieras. |
| **Virtualización de Entorno** | Docker & Docker Compose | La contenedorización garantiza la idempotencia del despliegue. Al encapsular el backend y la base de datos en contenedores aislados, eliminamos la deriva de configuración entre los entornos de desarrollo y producción. |

***Tabla.1.** Tabla que resume las tecnologías clave utilizadas en el sistema, junto con su propósito y justificación técnica, destacando cómo cada componente (runtime, framework, base de datos y virtualización) contribuye a la estabilidad, escalabilidad, consistencia de los datos y facilidad de despliegue de la aplicación.*

3.  **Decisiones de Diseño**

**3.1. Estrategia de Desacoplamiento y Modularización de Dominios**

La arquitectura del sistema se rige por una segmentación estricta de Dominios de Negocio, lo que evita la formación de estructuras monolíticas y el fenómeno de acoplamiento accidental. Esta disposición se fundamenta en el Diseño Orientado al Dominio (DDD) y se manifiesta en dos niveles:

- **Segregación de Responsabilidades:** La distinción entre los módulos de Transaction (gestión de flujos financieros), Classification (taxonomía de categorías) e Identity (gestión de usuarios) garantiza que cada componente evolucione sin comprometer la integridad de los demás.

- **Cumplimiento de SOLID (ISP):** Mediante la atomización de interfaces, tales como RegisterIncomeUseCase y RegisterExpenseUseCase, se implementa el Principio de Segregación de Interfaces. Esto asegura que las capas de infraestructura solo dependan de métodos estrictamente necesarios, mitigando la proliferación de "Clases Dios" y permitiendo una mantenibilidad granular que reduce drásticamente la deuda técnica acumulada.

**3.2. Gobernanza de API: Interoperabilidad y Seguridad Perimetral**

La comunicación entre el núcleo del sistema y los consumidores externos no se gestiona de forma ad-hoc, sino a través de una capa de gobernanza técnica ubicada en el módulo shared:

- **Contratos de Interfaz (OpenAPI):** La implementación de OpenAPI/Swagger trasciende la mera documentación; se establece como el Contrato de Integración Formal. Este enfoque permite el desarrollo asíncrono y paralelo entre equipos, donde la especificación de la API actúa como una "Única Fuente de Verdad" que garantiza la compatibilidad de esquemas de datos desde la concepción del MVP.

- **Políticas de Cross-Origin (CORS):** La seguridad en la capa de transporte se robustece mediante configuraciones de CORS explícitas. Esta no es una medida utilitaria, sino una decisión de arquitectura de seguridad que define el perímetro de confianza del sistema, permitiendo la interoperabilidad segura entre dominios divergentes.

**3.3 Resiliencia y Gestión Semántica de Excepciones**

El sistema incorpora un mecanismo de Gestión de Errores Centralizada mediante el patrón *Controller Advice*, lo que garantiza un comportamiento determinista ante condiciones de fallo. Desde una perspectiva académica, este componente se justifica bajo los siguientes criterios:

- **Tolerancia a Fallos y Degradación Elegante:** Al capturar excepciones de lógica de negocio y traducirlas en respuestas estructuradas, el sistema evita la exposición de fugas de información técnica (*stacktraces*) que podrían comprometer la seguridad.

- **Semántica de Respuesta:** Se asegura que el cliente reciba metadatos claros y códigos de estado HTTP precisos. Esto transforma un error crudo de ejecución en una notificación de negocio procesable, permitiendo que las capas de presentación reaccionen de manera coherente y mantengan una experiencia de usuario fluida incluso ante fallos imprevistos en la lógica de persistencia o validación.

<table style="width:97%;">
<colgroup>
<col style="width: 28%" />
<col style="width: 25%" />
<col style="width: 43%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><em><strong>CAPA</strong></em></th>
<th style="text-align: center;"><em><strong>MÓDULO</strong></em></th>
<th style="text-align: center;"><em><strong>ARCHIVO</strong></em></th>
</tr>
<tr>
<th rowspan="4" style="text-align: left;"><em><strong>DOMINIO</strong></em></th>
<th rowspan="2" style="text-align: left;"><em>Classification</em></th>
<th style="text-align: left;"><em>Category.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>CategoryType.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>Identity</em></th>
<th style="text-align: left;"><em>User.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>Transaction</em></th>
<th style="text-align: left;"><em>Transaction.java</em></th>
</tr>
<tr>
<th rowspan="18" style="text-align: left;"><em><strong>APLICACIÓN</strong></em></th>
<th rowspan="3" style="text-align: left;"><em>Classification</em></th>
<th style="text-align: left;"><em>ListCategoriesUseCase.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>CategoryRepositoryPort.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>ListCategoriesService.java</em></th>
</tr>
<tr>
<th rowspan="6" style="text-align: left;"><em>Identity</em></th>
<th style="text-align: left;"><em>FindUserUseCase.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>RegisterUserUseCase.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>PasswordEncoderPort.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>UserRepositoryPort.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>FindUserService.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>RegisterUserService.java</em></th>
</tr>
<tr>
<th rowspan="9" style="text-align: left;"><em>Transaction</em></th>
<th style="text-align: left;"><em>ListTransactionsUseCase.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>RegisterExpenseCommand.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>RegisterExpenseUseCase.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>RegisterIncomeCommand.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>RegisterIncomeUseCase.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>TransactionRepositoryPort.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>ListTransactionsService.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>RegisterExpenseService.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>RegisterIncomeService.java</em></th>
</tr>
<tr>
<th rowspan="21" style="text-align: left;"><em><strong>INFRAESTRUCTURA</strong></em></th>
<th rowspan="5" style="text-align: left;"><em>Classification</em></th>
<th style="text-align: left;"><em>CategoryController.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>CategoryPersistenceAdapter.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>CategoryEntity.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>CategoryMapper.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>JpaCategoryRepository.java</em></th>
</tr>
<tr>
<th rowspan="8" style="text-align: left;"><em>Identity</em></th>
<th style="text-align: left;"><em>UserController.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>UserRegistrationRequest.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>UserResponse.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>UserPersistenceAdapter.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>UserEntity.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>UserMapper.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>JpaUserRepository.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>BCryptPasswordEncoderAdapter.java</em></th>
</tr>
<tr>
<th rowspan="8" style="text-align: left;"><em>Transaction</em></th>
<th style="text-align: left;"><em>TransactionController.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>RegisterExpenseRequest.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>RegisterIncomeRequest.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>TransactionResponse.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>TransactionPersistenceAdapter.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>TransactionEntity.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>TransactionMapper.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>JpaTransactionRepository.java</em></th>
</tr>
<tr>
<th rowspan="6" style="text-align: left;"><p><em><strong>TRANSVERSAL</strong></em></p>
<p><em><strong>(COMPARTIDA)</strong></em></p></th>
<th rowspan="6" style="text-align: left;"><p><em>Manejo Global y</em></p>
<p><em>Configuración de</em></p>
<p><em>Framework</em></p></th>
<th style="text-align: left;"><em>BackendApplication.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>CorsConfig.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>OpenApiConfig.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>SecurityConfig.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>ErrorResponse.java</em></th>
</tr>
<tr>
<th style="text-align: left;"><em>GlobalExceptionHandler.java</em></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

> ***Tabla.2.** Organiza la estructura del proyecto por capas arquitectónicas (Dominio, Aplicación, Infraestructura y Transversal), detallando los módulos y archivos que componen cada una, lo que permite visualizar claramente la separación de responsabilidades, el flujo de la lógica de negocio y la implementación técnica del sistema.*

**3.4. Conclusiones**

La arquitectura elegida trasciende la mera organización de archivos; es una declaración de diseño orientado al cambio. La distribución de componentes asegura que el sistema sea resistente a la entropía del software, facilitando la incorporación de nuevas funcionalidades (como futuros reportes analíticos o integraciones bancarias) con un impacto mínimo en la base de código existente.

## Diseño Estático - Diagrama de Clases

> <img src="C:\Users\CRIST\Desktop\github\media/media/image3.png" style="width:6.1378in;height:7.73611in" />
>
> ***Image.17.** Diagrama de clases que representa la estructura estática del sistema, mostrando las entidades principales (Usuario, Categoría y Transacción), sus atributos, métodos y las relaciones entre ellas, incluyendo la clasificación de categorías mediante un tipo enumerado.*
>
> <img src="C:\Users\CRIST\Desktop\github\media/media/image1.png" style="width:6.1378in;height:1.09722in" />
>
> ***Image.18.** Diagrama de arquitectura basado en el patrón hexagonal (puertos y adaptadores), donde el núcleo de la aplicación (dominio y casos de uso) se mantiene aislado de los detalles externos. El sistema interactúa con el exterior a través de puertos (interfaces) y adaptadores (implementaciones concretas), permitiendo un bajo acoplamiento, mayor mantenibilidad y facilidad para cambiar tecnologías sin afectar la lógica de negocio.*
>
> [*<u>Enlace al diagrama de clases</u>*](https://drive.google.com/file/d/1iPkTXtf_k5X_6Io_V5x4Q_sCtjGMkAWb/view?usp=sharing)
