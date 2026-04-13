# **PGLI** 

# **( Plataforma de Gestión de Liquidez Individual)** 

## ***Aplicación de Gestión Financiera Personal***

## 

# **Documento de Análisis y Diseño del sistema**

# **Equipo de Trabajo**

***EBP09***

## **Responsables**

1000899809 \- María Camila Cabarcas Berrío

1020108044 \- Cristian Sánchez García

1000869230 \- Anderson Valencia Bermúdez

1052412265 \- Diego Alejandro Vergara Ruiz

## **Historia de revisiones**

| Fecha | Versión | Descripción | Autor |
| :---- | :---- | :---- | :---- |
| \<dd/mm/aaaa\> | \<x.x\> | \<detalles\> | \<nombre\> |
|   |   |   |   |
|   |   |   |   |

# 

# **Modelo de Análisis y Diseño**

# **Resumen ejecutivo**

El presente proyecto propone el desarrollo de una **aplicación de gestión financiera personal con enfoque preventivo**, orientada a ayudar a los usuarios a organizar, analizar y controlar su información económica de manera sencilla e intuitiva.

A lo largo del documento se describe de forma integral el diseño del sistema, incluyendo su **contexto, objetivos, arquitectura funcional, metodología de desarrollo, roadmap por sprints y análisis sistémico del problema financiero**. Además, se aborda la problemática desde una perspectiva estructurada, identificando las principales debilidades en la gestión del dinero y proponiendo una solución tecnológica centrada en la prevención.

El sistema se basa en tres conceptos clave:

* **Estructuración de datos**: registro organizado de ingresos y gastos  
* **Análisis financiero**: interpretación de hábitos y comportamiento económico  
* **Control preventivo**: generación de alertas y recomendaciones

El propósito general del proyecto es **mejorar la toma de decisiones financieras de los usuarios**, evitando desequilibrios económicos, endeudamiento y falta de ahorro.

El módulo principal del sistema se enfoca en:

* Registro de información financiera  
* Análisis automático de datos  
* Generación de alertas y recomendaciones

Los principales interesados son:

* **Estudiantes**  
* **Personas con ingresos variables**  
* Usuarios con **baja educación financiera**

Estos presentan necesidades como:

* Comprender en qué gastan su dinero  
* Tener control sobre sus finanzas  
* Aprender a ahorrar y planificar

Y enfrentan obstáculos como:

* Falta de herramientas intuitivas  
* Desconocimiento financiero  
* Ausencia de hábitos de control

El proyecto tiene como objetivo desarrollar un **Producto Mínimo Viable (MVP)** dividido en tres fases:

1. Registro financiero  
2. Análisis de datos  
3. Control preventivo

En cuanto a su alcance, el sistema está diseñado para usuarios individuales y busca sentar las bases para futuras funcionalidades más avanzadas.

1. # **Contexto y Objetivos**

   ## **Propósito del Proyecto**

El proyecto surge ante la problemática generalizada de la **mala gestión de las finanzas personales**, especialmente en personas con ingresos variables o con poca educación financiera.

Se busca resolver:

* La falta de control sobre ingresos y gastos  
* La ausencia de planificación financiera  
* El desconocimiento del estado económico personal  
* El uso impulsivo del dinero

La solución consiste en una aplicación que no solo registre información, sino que **analice y prevenga problemas financieros**.

## **Usuarios e Interesados**

### **Perfil**

* Estudiantes  
* Jóvenes adultos  
* Personas con ingresos variables  
* Usuarios sin formación financiera

  ### **Necesidades**

* Saber cuánto dinero tienen disponible  
* Controlar sus gastos  
* Organizar sus finanzas  
* Recibir orientación financiera

  ### **Obstáculos**

* Baja educación financiera  
* Falta de disciplina económica  
* Herramientas complejas o poco intuitivas  
* Ausencia de seguimiento de gastos


  ## **Objetivos del Sistema y Alcance del Módulo**

  ### **Objetivo General**

Desarrollar una aplicación que permita **registrar, analizar y controlar la información financiera personal**.

### **Objetivos Específicos**

* Registrar ingresos y gastos  
* Clasificar transacciones  
* Calcular balances automáticamente  
* Generar reportes y visualizaciones  
* Crear presupuestos  
* Implementar alertas  
* Generar recomendaciones

  ### **Alcance**

El sistema incluye:

* Gestión de datos financieros  
* Análisis de hábitos de consumo  
* Control preventivo mediante alertas

Está limitado a:

* Usuarios individuales  
* Funcionalidades básicas de un MVP


  ## **Visión del Producto**

Se proyecta una aplicación:

* Intuitiva y fácil de usar  
* Capaz de interpretar datos financieros automáticamente  
* Que actúe como un **asistente financiero personal**

El resultado final esperado es una herramienta que:

* Ayude al usuario a tomar decisiones informadas  
* Prevenga problemas económicos  
* Mejore su estabilidad financiera  
- 

2. # **Análisis del problema**

1. ## **Análisis sistémico de la situación problemática**

## **Aplicación de Gestión Financiera Personal con Enfoque Preventivo**

## **1\. Introducción**

En la actualidad, una gran parte de la población presenta dificultades para gestionar adecuadamente sus finanzas personales, especialmente aquellos usuarios con ingresos variables o en etapas tempranas de educación financiera. La falta de control sobre ingresos, gastos y hábitos de consumo genera desequilibrios económicos, endeudamiento y ausencia de ahorro.

Este proyecto propone el desarrollo de una aplicación tecnológica orientada a la gestión de la liquidez personal, que permita no solo registrar información financiera, sino también analizarla y generar acciones preventivas que contribuyan a una mejor toma de decisiones económicas.

## **2\. Contexto del Negocio**

Las aplicaciones de finanzas personales se han convertido en herramientas clave para mejorar la educación financiera. Sin embargo, muchas de estas soluciones son complejas, poco intuitivas o se limitan únicamente al registro de datos sin ofrecer orientación clara al usuario.

La empresa busca desarrollar una plataforma que permita:

* Estructurar la información financiera personal  
* Analizar hábitos de consumo  
* Generar recomendaciones prácticas  
* Prevenir desequilibrios financieros

## **3\. Objetivo General**

Desarrollar una aplicación de gestión financiera personal que permita a los usuarios registrar, analizar y controlar su información económica mediante herramientas de visualización, presupuestación y recomendaciones preventivas.

## **4\. Objetivos Específicos**

* Implementar un sistema de registro de ingresos y gastos  
* Clasificar transacciones por categorías  
* Calcular balances financieros automáticamente  
* Generar reportes y visualizaciones  
* Permitir la creación de presupuestos mensuales  
* Implementar alertas de control financiero  
* Proporcionar recomendaciones básicas de mejora financiera

## **5\. Alcance del Proyecto**

El proyecto contempla el desarrollo de un MVP (Producto Mínimo Viable) dividido en tres fases:

1. Registro de información financiera  
2. Análisis de datos económicos  
3. Control y prevención financiera

El sistema estará enfocado en usuarios individuales, especialmente:

* Estudiantes  
* Personas con ingresos variables

## **6\. Idea Central Refinada**

La solución propuesta se define como:

**Un sistema de gestión de liquidez personal con enfoque preventivo**, diseñado para ayudar al usuario a comprender su comportamiento financiero, tomar decisiones informadas y evitar desequilibrios económicos.

El sistema se fundamenta en tres pilares:

* **Estructuración de datos:** organización clara de ingresos y gastos  
* **Análisis financiero:** interpretación de la información  
* **Control preventivo:** generación de alertas y recomendaciones

## **7\. Arquitectura Funcional del Sistema**

El sistema se desarrolla de manera incremental a través de tres fases:

### **Fase 1: Núcleo de Registro**

Permite capturar y organizar la información financiera del usuario.

### **Fase 2: Motor de Análisis**

Transforma los datos en información útil mediante cálculos y visualizaciones.

### **Fase 3: Control Preventivo**

Introduce mecanismos de control, alertas y recomendaciones para mejorar la salud financiera.

## **8\. Metodología de Desarrollo**

Se adopta una metodología ágil basada en **Kanban**, organizando el desarrollo en tres sprints incrementales.

## **9\. Roadmap de Desarrollo**

### **Sprint 1: Núcleo de Registro Financiero**

**Objetivo:**  
Construir la base funcional del sistema para el registro de información financiera.

**Funcionalidades:**

* Registro y autenticación de usuarios  
* Gestión de perfil  
* Registro de ingresos  
* Registro de gastos  
* Edición y eliminación de transacciones  
* Clasificación por categorías predefinidas  
* Consulta de historial con filtros

**Resultado esperado:**  
El usuario puede registrar y visualizar sus transacciones financieras.

### **Sprint 2: Análisis Financiero**

**Objetivo:**  
Incorporar herramientas de análisis para interpretar la información financiera.

**Funcionalidades:**

* Cálculo automático de balance (Ingresos \- Gastos)  
* Visualización de totales  
* Dashboard financiero  
* Reportes:  
  * Gastos por categoría  
  * Ingresos vs gastos  
  * Evolución mensual  
* Gráficos:  
  * Pastel  
  * Barras  
  * Línea temporal

**Resultado esperado:**  
El usuario comprende sus hábitos financieros y patrones de gasto.

### **Sprint 3: Control y Prevención Financiera**

**Objetivo:**  
Implementar mecanismos de control que permitan prevenir problemas financieros.

**Funcionalidades:**

* Definición de presupuestos mensuales  
* Presupuestos por categoría  
* Sistema de alertas (80% y 100% del presupuesto)  
* Generación de recomendaciones automáticas

**Resultado esperado:**  
El usuario puede controlar su gasto y tomar decisiones preventivas.

## **10\. Valor Agregado del Proyecto**

* Promueve la educación financiera  
* Facilita la toma de decisiones económicas  
* Reduce el riesgo de desequilibrio financiero  
* Permite visualizar el comportamiento económico del usuario  
* Sienta bases para futuros servicios personalizados


**11\. Análisis de Afinidad**

| Categoría | Grado de afinidad | Justificación |
| ----- | ----- | ----- |
| C1: Incertidumbre (Ingresos) | Muy Alta | Impacta directamente la confiabilidad del registro de ingresos (Sprint 1), afectando toda la lógica del sistema. |
| C2: Fricción Social | Alta | Es un factor determinante en la adopción y permanencia del usuario, especialmente en contextos compartidos (parejas o grupos). |
| C3: Fugas (Gastos Invisibles) | Media-Alta | Afecta la precisión del cálculo de balance (Sprint 2), generando desviaciones en la información financiera. |
| C4: Rigor y Educación | Media | Define la capacidad del usuario para aprovechar el sistema, limitando su evolución dentro de la aplicación. |

***Tabla.1.** Tabla de análisis de afinidad que clasifica los principales factores de riesgo y comportamiento del usuario según su impacto en el sistema, priorizándolos por grado de afinidad y justificando su influencia en la confiabilidad, adopción y precisión de la información financiera.*

**12\. Asignación de Prioridades:**

| Categoría | Prioridad (1-5) | Justificación Técnica |
| ----- | :---: | ----- |
| C1: Incertidumbre (Ingresos) | 5 | Variable de entrada del sistema. Sin una correcta gestión de ingresos variables, el balance financiero pierde validez. |
| C2: Fricción Social | 4 | Representa un diferenciador clave del sistema, especialmente por la ausencia de funcionalidades colaborativas en el MVP base. |
| C3: Fugas (Gastos Invisibles) | 3 | Función de optimización que mejora la precisión del sistema, dependiente de la calidad del registro inicial. |
| C4: Rigor y Educación | 2 | Resultado del sistema, alcanzado mediante análisis y recomendaciones progresivas. |

***Tabla.2.** Tabla de priorización que organiza las categorías identificadas según su nivel de importancia dentro del sistema, acompañadas de una justificación técnica que explica su impacto en la validez del balance financiero, la diferenciación del producto y la evolución funcional de la aplicación.*

## **13\. Conclusiones del proyecto**

El desarrollo de esta aplicación representa una solución integral a los problemas de gestión financiera personal, especialmente en contextos de incertidumbre económica.

A través de un enfoque progresivo (registro, análisis y control), el sistema permite transformar datos financieros en decisiones informadas, contribuyendo significativamente a la estabilidad económica del usuario.

Además, el enfoque preventivo constituye el principal diferenciador del proyecto, ya que no se limita a mostrar información, sino que actúa como una herramienta activa de apoyo en la toma de decisiones.

##  **14\. Lluvia de problemas y Análisis sistémico**

Considerando la situación abordada (gestión financiera personal), se plantea la siguiente pregunta:

¿Cuáles son los principales problemas (vacíos, dificultades, debilidades, obstáculos) relacionados con la gestión financiera personal?

**Problemas identificados:**

* Falta de claridad sobre el dinero disponible  
* Desconocimiento de los gastos realizados  
* Ausencia de hábitos de ahorro  
* Mala planificación financiera  
* Uso impulsivo del dinero  
* Falta de control sobre ingresos variables  
* Endeudamiento frecuente  
* Dificultad para establecer presupuestos  
* Falta de seguimiento de gastos  
* Baja educación financiera  
* Falta de herramientas intuitivas  
* Ausencia de alertas ante excesos de gasto  
* Falta de análisis del comportamiento financiero  
* Toma de decisiones económicas poco informadas

##  **Agrupación de problemas en categorías**

### **CONTROL FINANCIERO**

Capacidad de gestionar, registrar y supervisar los movimientos económicos personales.

* Falta de control sobre ingresos  
* Falta de seguimiento de gastos  
* Falta de claridad del dinero disponible  
* Ausencia de herramientas de control

### **PLANIFICACIÓN**

Capacidad de organizar y proyectar el uso del dinero a futuro.

* Mala planificación financiera  
* Dificultad para establecer presupuestos  
* Ausencia de hábitos de ahorro

### **EDUCACIÓN FINANCIERA**

Nivel de conocimiento sobre el manejo del dinero.

* Baja educación financiera  
* Decisiones económicas poco informadas

### **COMPORTAMIENTO DE CONSUMO**

Forma en que el usuario utiliza el dinero en la práctica.

* Uso impulsivo del dinero  
* Endeudamiento frecuente

### **TECNOLOGÍA Y SOPORTE**

Disponibilidad de herramientas que faciliten la gestión financiera.

* Falta de herramientas intuitivas  
* Ausencia de alertas  
* Falta de análisis financiero

##  **Asignación de grados a las categorías**

Se evalúa el estado actual de cada categoría frente al problema:

* **BAJO Control Financiero (BCF)**  
* **BAJA Planificación (BPla)**  
* **BAJA Educación Financiera (BEF)**  
* **ALTO Comportamiento de Consumo (ACons)**  
* **BAJA Tecnología y Soporte (BTec)**

##  **Matriz de influencia**

Se analiza la relación entre variables mediante la escala:

0 \= Influencia nula  
 1 \= Influencia mínima  
 2 \= Influencia media  
 3 \= Influencia máxima

|  | BCF | Bpla | BEF | ACons | BTec | Total Activo | Cociente C |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| BCF |  | 2 | 2 | 3 | 2 | 9 | 1,12 |
| Bpla | 2 |  | 2 | 2 | 1 | 7 | 0,87 |
| BEF | 2 | 2 |  | 3 | 1 | 8 | 1,14 |
| ACons | 1 | 2 | 2 |  | 1 | 6 | 0,60 |
| BTec | 3 | 2 | 1 | 2 |  | 8 | 1,60 |
| Total Pasivo | 8 | 8 | 7 | 10 | 5 |  |  |
| Producto P | 72 | 56 | 56 | 60 | 40 |  |  |

***Tabla.3.** En la anterior matriz, por ejemplo, se considera que el **Bajo Control Financiero** tiene una influencia máxima en el **Alto Comportamiento de Consumo** (ver celda en rojo), lo que indica que una deficiente gestión del dinero impacta directamente en el aumento de gastos impulsivos y el endeudamiento.*

*Así mismo, se definió que el **Bajo soporte tecnológico** tiene una influencia mínima en la **Baja educación financiera** (ver celda en naranja), lo cual evidencia que, aunque la tecnología contribuye al proceso, su impacto directo sobre el conocimiento financiero del usuario es limitado.*

*Obtener el **Total Activo** permite identificar cuánta influencia ejerce una variable sobre las demás (suma por filas), mientras que el **Total Pasivo** representa el grado de influencia que tienen las demás variables sobre la analizada (suma por columnas).*

***Cociente C:** Valor obtenido al dividir la suma activa de cada elemento por su suma pasiva.*  
 *– El elemento con el cociente más alto corresponde a la variable más activa del sistema (en este caso, Tecnología y Soporte), mientras que el elemento con el menor cociente corresponde a la variable más dependiente (Comportamiento de Consumo).*

***Producto P:** Valor obtenido al multiplicar la suma activa de cada elemento por su suma pasiva.*  
 *– El elemento con el valor de producto más alto es el elemento crítico (Control Financiero), mientras que el producto menor corresponde a la variable independiente dentro del sistema.*

## **Ponderación de las variables**

**Mayor Cociente (Variable Activa):** BTec (1.60)  
**Mayor Producto (Variable Crítica):** BCF (72)

A partir de la matriz de influencia se procede a calcular el **Total Activo** (suma por filas) y el **Total Pasivo** (suma por columnas) para cada una de las variables identificadas.

Posteriormente, estas variables se ubican en un **gráfico de influencia versus dependencia**, lo que permite clasificarlas según su comportamiento dentro del sistema.

De acuerdo con la ubicación en los cuadrantes del gráfico, se identifican las siguientes categorías:

|  Activas Alta influencia, baja dependencia Corresponden a las variables que ejercen una gran influencia sobre las demás, pero que a su vez dependen poco del sistema. En este caso se identifican como variables activas: Tecnología y Soporte (BTec) Control Financiero (BCF) Estas variables son las más estratégicas para intervenir, ya que: Son controlables dentro del alcance del proyecto Generan un alto impacto con menor esfuerzo Permiten modificar el comportamiento del sistema en general   |  Críticas Alta influencia, alta dependencia Son variables que tienen una gran influencia sobre el sistema, pero también dependen significativamente de otras variables. En este análisis se identifican como variables críticas: Educación Financiera (BEF) Planificación (BPla) Estas variables requieren una intervención indirecta, ya que su comportamiento está condicionado por otros factores del sistema.  |
| ----- | ----- |
|  **Indiferentes Baja influencia, baja dependencia** Son variables que, aunque hacen parte del sistema, no tienen un impacto significativo ni son altamente afectadas por otras. En este caso, no se identifican variables claramente indiferentes dentro del sistema analizado.  |  **Reactivas Baja influencia, alta dependencia** Son variables que dependen en gran medida de otras, pero que tienen poca capacidad de influir en el sistema. En este caso se identifica como variable reactiva: **Comportamiento de Consumo (ACons)** Estas variables no son estratégicas para intervenir directamente, pero son útiles como indicadores del funcionamiento del sistema.  |

***Tabla.4.** Matriz que clasifica las variables del sistema según su influencia y dependencia, identificando las más estratégicas para intervenir, las que requieren atención indirecta y aquellas que funcionan como indicadores del comportamiento del sistema.*

**Gráfico de Influencia y Dependencia:**

![][image1]

***Image.1.** Gráfico de influencia y dependencia que posiciona las variables del sistema según su impacto y nivel de dependencia, permitiendo identificar visualmente cuáles son más estratégicas, críticas o reactivas dentro del análisis.*

##  **Conclusión**

El análisis sistémico evidencia que la problemática de la gestión financiera personal es el resultado de múltiples variables interrelacionadas.

Las variables más estratégicas para intervenir son:

* Tecnología y soporte  
* Control financiero

Actuar sobre estas variables permite generar cambios en todo el sistema, especialmente en variables reactivas como el comportamiento de consumo.

En este sentido, la aplicación propuesta constituye una solución adecuada, ya que:

* Mejora el acceso a herramientas tecnológicas  
* Fortalece el control financiero  
* Facilita la planificación  
* Genera cambios en el comportamiento del usuario

De esta forma, se logra transformar el sistema financiero personal del usuario desde un enfoque preventivo, impactando positivamente su estabilidad económica.

2. ## **Modelo conceptual (dominio)**

   

|  |
| :---- |
|                   ***Image.1**.  El diagrama MER muestra la estructura de la base de datos del sistema, incluyendo entidades,                     atributos y relaciones necesarias para gestionar la información financiera de los usuarios.* |

   

 


3. ## **Diagramas de Casos de Uso**

	![][image2]  
***Imag.2**. Los diagramas representan las principales interacciones del usuario con el sistema, incluyendo autenticación,*  
registro de transacciones y consulta del historial financiero.

4. ## **Diagrama de Procesos**

A cada historia de usuario se le implementó su diagrama de procesos, hay algunos que cuentan con subprocesos, e incluso la historia de usuario “Ver categorías disponibles” es un  subproceso de las historias de usuario “Registrar una transacción de ingreso/gasto”.

1. Crear cuenta

   ![][image3]

***Imag.3**. El diagrama muestra el proceso de inicio de sesión del usuario, incluyendo la validación de credenciales y las posibles respuestas del sistema en caso de éxito o error.*

1.1. Registrarse  
![][image4]

***Image.4.** El diagrama muestra el proceso de registro de usuario, incluyendo el ingreso de datos, su validación y la confirmación o notificación de error por parte del sistema.*

2. Registrar transacción de gasto

![][image5]  
***Image.5.** El diagrama muestra el proceso de registro de gastos, incluyendo el ingreso de los datos, su validación y la confirmación o notificación de error por parte del sistema.*

2.1. Asignar categoría a una transacción

![][image6]  
***Image.6**. El diagrama muestra el proceso de asignación de categoría a una transacción, incluyendo la selección de la categoría y la actualización de la información por parte del sistema.*

3. Registrar transacción de ingreso

![][image7]  
***Image.7.** El diagrama muestra el proceso de registro de ingresos, incluyendo el ingreso de los datos, su validación y la confirmación o notificación de error por parte del sistema.*

3.1. Asignar categoría a una transacción

*![][image8]*  
***Image.8.** El flujo inicia cuando el usuario abre la lista de categorías, luego el sistema carga las categorías disponibles. Después, el usuario selecciona la categoría más adecuada, y el proceso finaliza.*

4. Ver historial de transacciones

![][image9]  
***Image.9.** El proceso inicia cuando el sistema carga todas las transacciones. Luego, el usuario visualiza todas las transacciones y decide el tipo de transacción a filtrar. Finalmente, el sistema muestra las transacciones filtradas y el proceso termina.*

Link de BPMN (Word): [https://docs.google.com/document/d/1orwHoAggYt9\_KA44YmrRZbshIrK3uyk-YLl7QSAOz-g/edit?usp=sharing](https://docs.google.com/document/d/1orwHoAggYt9_KA44YmrRZbshIrK3uyk-YLl7QSAOz-g/edit?usp=sharing) 

# 

3. # **Requerimientos y Experiencia de Usuario**

1. ## **User Story Mapping.**

**HU 1.1.1 Crear cuenta de usuario**

**Prioridad:** 1

**Descripción:** Como usuario nuevo, quiero crear una cuenta en la aplicación, para gestionar mi información financiera.

**Criterios de aceptación:**

* **Escenario 1: Registro exitoso con datos válidos:**   
  Dado que el usuario está en la pantalla de registro, cuando ingresa un correo válido, una contraseña válida y confirma la contraseña, entonces el sistema debe crear la cuenta y mostrar un mensaje de "Registro exitoso"

* **Escenario 2: Intento de registro con correo inválido:**  
  Dado que el usuario está en la pantalla de registro, cuando ingresa un correo con formato inválido e intenta registrarse, entonces el sistema debe mostrar un mensaje indicando que el correo no es válido y no debe crear la cuenta.

* **Escenario 3: Intento de registro con correo ya registrado:**  
  Dado que el usuario está en la pantalla de registro, cuando ingresa un correo ya registrado y envía el formulario, entonces el sistema debe mostrar un mensaje indicando que el correo ya está en uso.

* **Escenario 4: Contraseñas no coinciden:**  
  Dado que el usuario está en la pantalla de registro, cuando ingresa contraseñas que no coinciden e intenta registrarse, entonces el sistema debe mostrar un mensaje indicando que las contraseñas deben coincidir y no debe crear la cuenta.

* **Escenario 5: Contraseña no cumple requisitos de seguridad:**  
  Dado que el usuario está en la pantalla de registro, cuando ingresa una contraseña que no cumple con los requisitos de seguridad o contiene caracteres inválidos, entonces el sistema debe mostrar un mensaje indicando que la contraseña es inválida y debe ingresar una contraseña válida.

* **Escenario 6: Nombre inválido:**  
  Dado que el usuario está en la pantalla de registro, cuando ingresa un nombre que no cumple con el mínimo de caracteres o contiene caracteres no válidos, entonces el sistema debe mostrar un mensaje indicando que el nombre es inválido.

* **Escenario 7: Apellido inválido:**  
  Dado que el usuario está en la pantalla de registro, cuando ingresa un apellido que no cumple con el mínimo de caracteres o contiene caracteres no válidos, entonces el sistema debe mostrar un mensaje indicando que el apellido es inválido.

* **Escenario 8: Campos obligatorios vacíos:**  
  Dado que el usuario está en la pantalla de registro, cuando intenta registrarse sin completar los campos obligatorios (nombre, apellido, correo o contraseña), entonces el sistema debe mostrar un mensaje indicando que todos los campos deben ser completados.

**HU 2.1.2 Registrar monto de un ingreso**

**Prioridad:** 1

**Descripción:** Como usuario registrado, una vez iniciada sesión quiero poder registrar el monto de un ingreso, para llevar control de mis ingresos diarios.

**Criterios de aceptación:**

**Escenario 1: Registro de monto exitoso:**  
Dado que el usuario está autenticado, cuando ingresa un monto válido (mayor que 0), entonces el sistema debe guardar el ingreso correctamente.

* **Escenario 2: Validación de monto obligatorio:**  
  Dado que el usuario autenticado está en el formulario para registrar un monto, cuando intenta guardar sin ingresar un monto, entonces el sistema debe mostrar un mensaje de error indicando que el campo es obligatorio.  
* **Escenario 3: Validación de monto exitoso:**  
  Dado que el usuario autenticado está registrando un ingreso, cuando ingresa un monto menor a igual a cero. Entonces el sistema debe rechazar el valor y mostrar un mensaje indicando que el monto debe ser mayor a cero.  
* **Escenario 4: Formato numérico válido:**  
  Dado que el usuario autenticado está registrando un ingreso, cuando el usuario ingresa un valor no numérico, el sistema debe mostrar un mensaje de error indicando que el formato es inválido.  
*  **Escenario 5: Rendimiento:**   
  Dado que el usuario está autenticado, cuando se registra un ingreso válido, entonces el sistema debe guardar la información en menos de 2 segundos.  
* **Escenario 6: Seguridad en el registro:**  
  Dado que un usuario no está autenticado, cuando intenta registrar un ingreso, el sistema debe impedir el acceso.

**HU 3.1.1 Ver historial de transacciones**

**Prioridad:** 1

Descripción: Como usuario registrado, una vez iniciada la sesión quiero ver el historial de mis transacciones, para llevar el control de mis movimientos financieros.

**Criterios de aceptación:**

* **Escenario 1: Visualización del historial:**  
  Dado que el usuario está autenticado, cuando accede a la sección del historial, entonces el sistema debe mostrar todas las transacciones registradas en el sistema.  
* **Escenario 2: Historial vacío:**  
  Dado que el usuario está autenticado y no tiene transacciones registradas, cuando accede al historial de transacciones, entonces el sistema debe mostrar un mensaje indicando que no hay transacciones disponibles.  
* **Escenario 3: Actualización del historial:**  
  Dado que el usuario está autenticado y  registró una nueva transacción, cuando consulta el historial, entonces la nueva transacción debe verse reflejada.  
* **Escenario 4: Carga rápida del historial:**  
  Dado que el usuario está autenticado, cuando accede al historial, entonces el sistema debe cargar en menos de 2 segundos.  
* **Escenario 5: Seguridad en el historial:**  
  Dado que el usuario no está autenticado, cuando intenta ingresar al historial, entonces el sistema debe denegar el acceso y solicitar la autenticación.

**HU 2.3.2 Ver categorias disponibles**

**Prioridad:** 1

**Descripción:** Como usuario registrado, una vez iniciada sesión quiero ver las categorías disponibles, para seleccionar la más apropiada al registrar mis movimientos financieros.

**Criterios de aceptación:**

* **Escenario 1: Visualización completa**  
  Dado que soy un usuario autenticado y estoy en formulario de gasto/ingreso, cuando abro lista de categorías, entonces veo todas categorías predefinidas (Alimentación, Transporte, Salud, Entretenimiento, Otros). 

* **Escenario 2: Carga rápida**  
  Dado que soy un usuario autenticado y abro lista categorías, cuando cargo la página, entonces la lista aparece en menos de 1 segundo.

* **Escenario 3: Búsqueda rápida**  
  Dado que el usuario está autenticado y existen múltiples categorías registradas, cuando ingresa un término en el campo de búsqueda, entonces el sistema debe mostrar solo las categorías que coincidan con el término ingresado.

* **Escenario 6: Móvil responsive**   
  Dado que el usuario accede desde el celular, cuando abro categorías, entonces la lista se adapta sin scroll horizontal.

* **Escenario 5: Sin categorías**   
  Dado que no hay categorías configuradas, cuando abro lista de categorías, entonces el sistema muestra “No hay categorías disponibles”.

* **Escenario 6: Selección obligatoria**  
  Dado que el usuario está en el formulario de registro de un movimiento, cuando selecciona una categoría y presiona "Guardar", entonces el sistema debe asignar la categoría correctamente al movimiento

**HU 2.2.2 Registrar monto de un gasto**

**Prioridad:** 1

**Descripción:** Como usuario registrado, una vez iniciada sesión quiero poder registrar el monto de un gasto, para llevar control de mis egresos diarios.

**Criterios de aceptación:**

* **Escenario 1: Registro exitoso**

  Dado que el usuario está autenticado y se encuentra en el formulario de "Nuevo Gasto", cuando selecciona una categoría, ingresa un monto mayor a 0 y una fecha menor o igual a la actual, entonces el sistema debe guardar el gasto correctamente.

* **Escenario 2: Rendimiento**  
  Dado que el usuario está autenticado y se encuentra en el formulario de "Nuevo Gasto", cuando completa el formulario con datos válidos y presiona "Guardar", entonces el sistema debe responder en menos de 2 segundos.

* **Escenario 3: Categoría Obligatoria**  
  Dado que el usuario está autenticado y se encuentra en el formulario de "Nuevo Gasto", cuando intenta guardar sin seleccionar una categoría, entonces el sistema debe mostrar el mensaje "Seleccione una categoría" y no debe guardar el gasto.

* **Escenario 4: Monto Inválido**  
    
  Dado que el usuario está autenticado y se encuentra en el formulario de "Nuevo Gasto", cuando ingresa un monto menor o igual a 0 o deja el campo vacío y presiona "Guardar", entonces el sistema debe mostrar el mensaje "Monto inválido" y no debe guardar el gasto.

* **Escenario 5: Verificación en historial**  
  Dado que el usuario está autenticado y el gasto fue guardado correctamente, cuando accede al historial de transacciones, entonces el gasto debe aparecer con la fecha, categoría y monto correctos.

* **Escenario 6: Responsive**

  Dado que el usuario está autenticado y accede desde un dispositivo móvil, cuando registra un gasto, entonces el sistema debe permitir la interacción de los campos de forma adecuada para pantallas táctiles.

![][image10]  
***Image.10**. Es un User Story Map donde se organizan las funcionalidades del sistema: arriba están las épicas, debajo los features que las componen, y más abajo las historias de usuario, agrupadas por releases para planificar las entregas.*

**Link de acceso al diagrama:** [USER STORY MAPPING PGLI](https://miro.com/app/board/uXjVGxgZfik=/?share_link_id=772810991770)

2. ## **Mockups y Diseño Gráfico aplicando UI/UX**

   ![][image11]

   ***Image.11**. formulario de registro, donde el usuario ingresa sus datos (nombre, apellido, correo y contraseña) para crear una cuenta.*

   

   

   ![][image12]

   ***Image.12.** Categorías disponibles, donde el usuario puede ver y buscar categorías como alimentación, transporte, salud, entretenimiento y otros para organizar sus finanzas.*

   ![][image13]

   ***Image.13.** Formulario para registrar un nuevo ingreso, donde se ingresan el monto, la categoría y la fecha, permitiendo guardar o cancelar la operación de forma rápida y sencilla*.

   ![][image14]

   

   ***Image.14.** Formulario para registrar un nuevo gasto, donde se selecciona la categoría, se ingresa el monto y la fecha, permitiendo guardar o cancelar la operación con validaciones básicas.*

   

   

   

   

   ![][image15]

   ***Image.15.** Sección que muestra el historial de ingresos y gastos registrados, con opciones de búsqueda y filtrado por tipo de transacción, indicando cuando no hay datos disponibles.*

4. # **Diseño Técnico y Arquitectura**

1. ## **Arquitectura del Sistema**

   *![][image16]*

   ***Image.16.** Representación de la arquitectura de despliegue de la aplicación de finanzas personales, mostrando la interacción entre el frontend, backend y base de datos en distintos entornos.*

   

   

   **ARQUITECTURA HEXAGONAL (CLEAN ARCHITECTURE \- ADAPTADORES Y PUERTOS)**

   

   La aplicación se fundamenta en el patrón de Arquitectura Hexagonal, propuesto originalmente por Alistair Cockburn. La premisa central de este diseño es el aislamiento absoluto de la lógica de negocio (el núcleo) respecto a los mecanismos de entrega y persistencia. 

   

1. **Distribución de Componentes por Capas**

* **Dominio (Core):** Representa el estrato de mayor abstracción. Contiene las entidades y las reglas de negocio que son independientes de cualquier tecnología. Al ser agnóstico a frameworks, se garantiza que el activo más valioso de la organización (su lógica) no sufra de obsolescencia tecnológica.  
    
* **Capa de Aplicación (Casos de Uso):** Actúa como orquestadora de los procesos. Mediante la implementación de Puertos (Interfaces), define el contrato de lo que el sistema es capaz de realizar. Esta capa asegura que la lógica de flujo sea coherente y segregada, siguiendo el Principio de Responsabilidad Única (SRP).  
    
* **Capa de Infraestructura (Adaptadores):** Constituye el borde del sistema. Aquí residen los Adaptadores, los cuales traducen los requerimientos del mundo exterior (HTTP/REST, JPA/SQL) al lenguaje del dominio. Esta separación permite que la infraestructura sea intercambiable sin afectar al núcleo.

  *![][image17]*

  ***Image.17.** Ilustración del diseño arquitectónico basado en capas, donde se separan dominio, aplicación e infraestructura, destacando la organización y responsabilidades de cada nivel.*


  


  

2. **Distribución en la Infraestructura Tecnológica**

La disposición de los componentes de software sobre la infraestructura física y lógica ha sido diseñada bajo criterios de ortogonalidad y paridad de entornos.

**Justificación del Stack Tecnológico**

| Componente | Tecnología | Justificación |
| ----- | ----- | ----- |
| **Runtime de Ejecución** | Java 21 (LTS) | El uso de la versión *Long Term Support* garantiza estabilidad. El empleo de “records” para los comandos de aplicación minimiza el estado mutable y el código redundante (*boilerplate*), favoreciendo la inmutabilidad de los datos en tránsito. |
| **Framework de Aplicación** | Spring Boot 3.x | Actúa como el facilitador de la inyección de dependencias, permitiendo un acoplamiento débil entre los componentes de infraestructura y los puertos de aplicación. |
| **Motor de Persistencia** | PostgreSQL 16 | Se optó por un sistema de gestión de bases de datos relacionales (RDBMS) para asegurar el cumplimiento de las propiedades ACID (*Atomicity, Consistency, Isolation, Durability*), críticas en el manejo de transacciones financieras. |
| **Virtualización de Entorno** | Docker & Docker Compose | La contenedorización garantiza la idempotencia del despliegue. Al encapsular el backend y la base de datos en contenedores aislados, eliminamos la deriva de configuración entre los entornos de desarrollo y producción. |

***Tabla.1.** Tabla que resume las tecnologías clave utilizadas en el sistema, junto con su propósito y justificación técnica, destacando cómo cada componente (runtime, framework, base de datos y virtualización) contribuye a la estabilidad, escalabilidad, consistencia de los datos y facilidad de despliegue de la aplicación.*

3. **Decisiones de Diseño**

**3.1. Estrategia de Desacoplamiento y Modularización de Dominios**

La arquitectura del sistema se rige por una segmentación estricta de Dominios de Negocio, lo que evita la formación de estructuras monolíticas y el fenómeno de acoplamiento accidental. Esta disposición se fundamenta en el Diseño Orientado al Dominio (DDD) y se manifiesta en dos niveles:

* **Segregación de Responsabilidades:** La distinción entre los módulos de Transaction (gestión de flujos financieros), Classification (taxonomía de categorías) e Identity (gestión de usuarios) garantiza que cada componente evolucione sin comprometer la integridad de los demás.  
    
* **Cumplimiento de SOLID (ISP):** Mediante la atomización de interfaces, tales como RegisterIncomeUseCase y RegisterExpenseUseCase, se implementa el Principio de Segregación de Interfaces. Esto asegura que las capas de infraestructura solo dependan de métodos estrictamente necesarios, mitigando la proliferación de "Clases Dios" y permitiendo una mantenibilidad granular que reduce drásticamente la deuda técnica acumulada.

**3.2. Gobernanza de API: Interoperabilidad y Seguridad Perimetral**

La comunicación entre el núcleo del sistema y los consumidores externos no se gestiona de forma ad-hoc, sino a través de una capa de gobernanza técnica ubicada en el módulo shared:

* **Contratos de Interfaz (OpenAPI):** La implementación de OpenAPI/Swagger trasciende la mera documentación; se establece como el Contrato de Integración Formal. Este enfoque permite el desarrollo asíncrono y paralelo entre equipos, donde la especificación de la API actúa como una "Única Fuente de Verdad" que garantiza la compatibilidad de esquemas de datos desde la concepción del MVP.  
    
* **Políticas de Cross-Origin (CORS):** La seguridad en la capa de transporte se robustece mediante configuraciones de CORS explícitas. Esta no es una medida utilitaria, sino una decisión de arquitectura de seguridad que define el perímetro de confianza del sistema, permitiendo la interoperabilidad segura entre dominios divergentes.

**3.3 Resiliencia y Gestión Semántica de Excepciones**

El sistema incorpora un mecanismo de Gestión de Errores Centralizada mediante el patrón *Controller Advice*, lo que garantiza un comportamiento determinista ante condiciones de fallo. Desde una perspectiva académica, este componente se justifica bajo los siguientes criterios:

* **Tolerancia a Fallos y Degradación Elegante:** Al capturar excepciones de lógica de negocio y traducirlas en respuestas estructuradas, el sistema evita la exposición de fugas de información técnica (*stacktraces*) que podrían comprometer la seguridad.  
    
* **Semántica de Respuesta:** Se asegura que el cliente reciba metadatos claros y códigos de estado HTTP precisos. Esto transforma un error crudo de ejecución en una notificación de negocio procesable, permitiendo que las capas de presentación reaccionen de manera coherente y mantengan una experiencia de usuario fluida incluso ante fallos imprevistos en la lógica de persistencia o validación.  
    
  


| *CAPA* | *MÓDULO* | *ARCHIVO* |
| ----- | ----- | ----- |
| ***DOMINIO*** | *Classification* | *Category.java* |
|  |  | *CategoryType.java* |
|  | *Identity* | *User.java* |
|  | *Transaction* | *Transaction.java* |
| ***APLICACIÓN*** | *Classification* | *ListCategoriesUseCase.java* |
|  |  | *CategoryRepositoryPort.java* |
|  |  | *ListCategoriesService.java* |
|  | *Identity* | *FindUserUseCase.java* |
|  |  | *RegisterUserUseCase.java* |
|  |  | *PasswordEncoderPort.java* |
|  |  | *UserRepositoryPort.java* |
|  |  | *FindUserService.java* |
|  |  | *RegisterUserService.java* |
|  | *Transaction* | *ListTransactionsUseCase.java* |
|  |  | *RegisterExpenseCommand.java* |
|  |  | *RegisterExpenseUseCase.java* |
|  |  | *RegisterIncomeCommand.java* |
|  |  | *RegisterIncomeUseCase.java* |
|  |  | *TransactionRepositoryPort.java* |
|  |  | *ListTransactionsService.java* |
|  |  | *RegisterExpenseService.java* |
|  |  | *RegisterIncomeService.java* |
| ***INFRAESTRUCTURA*** | *Classification* | *CategoryController.java* |
|  |  | *CategoryPersistenceAdapter.java* |
|  |  | *CategoryEntity.java* |
|  |  | *CategoryMapper.java* |
|  |  | *JpaCategoryRepository.java* |
|  | *Identity* | *UserController.java* |
|  |  | *UserRegistrationRequest.java* |
|  |  | *UserResponse.java* |
|  |  | *UserPersistenceAdapter.java* |
|  |  | *UserEntity.java* |
|  |  | *UserMapper.java* |
|  |  | *JpaUserRepository.java* |
|  |  | *BCryptPasswordEncoderAdapter.java* |
|  | *Transaction* | *TransactionController.java* |
|  |  | *RegisterExpenseRequest.java* |
|  |  | *RegisterIncomeRequest.java* |
|  |  | *TransactionResponse.java* |
|  |  | *TransactionPersistenceAdapter.java* |
|  |  | *TransactionEntity.java* |
|  |  | *TransactionMapper.java* |
|  |  | *JpaTransactionRepository.java* |
| ***TRANSVERSAL  (COMPARTIDA)*** | *Manejo Global y Configuración de Framework* | *BackendApplication.java* |
|  |  | *CorsConfig.java* |
|  |  | *OpenApiConfig.java* |
|  |  | *SecurityConfig.java* |
|  |  | *ErrorResponse.java* |
|  |  | *GlobalExceptionHandler.java* |


  ***Tabla.2.** Organiza la estructura del proyecto por capas arquitectónicas (Dominio, Aplicación, Infraestructura y Transversal), detallando los módulos y archivos que componen cada una, lo que permite visualizar claramente la separación de responsabilidades, el flujo de la lógica de negocio y la implementación técnica del sistema.*

**3.4. Conclusiones**

La arquitectura elegida trasciende la mera organización de archivos; es una declaración de diseño orientado al cambio. La distribución de componentes asegura que el sistema sea resistente a la entropía del software, facilitando la incorporación de nuevas funcionalidades (como futuros reportes analíticos o integraciones bancarias) con un impacto mínimo en la base de código existente.

2. ## **Diseño Estático \- Diagrama de Clases**

   ![][image18]

   ***Image.17.** Diagrama de clases que representa la estructura estática del sistema, mostrando las entidades principales (Usuario, Categoría y Transacción), sus atributos, métodos y las relaciones entre ellas, incluyendo la clasificación de categorías mediante un tipo enumerado.*

   

   

   

   

   *![][image19]*

   ***Image.18.** Diagrama de arquitectura basado en el patrón hexagonal (puertos y adaptadores), donde el núcleo de la aplicación (dominio y casos de uso) se mantiene aislado de los detalles externos. El sistema interactúa con el exterior a través de puertos (interfaces) y adaptadores (implementaciones concretas), permitiendo un bajo acoplamiento, mayor mantenibilidad y facilidad para cambiar tecnologías sin afectar la lógica de negocio.* 

   

   

   [*Enlace al diagrama de clases*](https://drive.google.com/file/d/1iPkTXtf_k5X_6Io_V5x4Q_sCtjGMkAWb/view?usp=sharing)

##  **Bibliografía**

RedCups (s.f.). Metodología del análisis sistémico de sensibilidad (MASS).

Vester, F. (2008). Sensitivity Model Prof. Vester®.

Ortegón, E.; Pacheco, J.F.; Prieto, A. (2005). Metodología del marco lógico.

[image1]: media/image1.png

[image2]: media/image2.png

[image3]: media/image3.png

[image4]: media/image4.png

[image5]: media/image5.png

[image6]: media/image6.png

[image7]: media/image7.png

[image8]: media/image8.png

[image9]: media/image9.png

[image10]: media/image10.png

[image11]: media/image11.png

[image12]: media/image12.png

[image13]: media/image13.png

[image14]: media/image14.png

[image15]: media/image15.png

[image16]: media/image16.png

[image17]: media/image17.png

[image18]: media/image18.png

[image19]: media/image19.jpg
