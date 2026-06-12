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

El presente proyecto consiste en el desarrollo de una aplicación de gestión financiera personal enfocada en la prevención de desequilibrios económicos y el fortalecimiento de hábitos financieros saludables. La solución busca ayudar a los usuarios a registrar, organizar, analizar y controlar sus ingresos y gastos mediante herramientas intuitivas de seguimiento financiero.

La aplicación permitirá gestionar diferentes tipos de transacciones económicas, incluyendo ingresos variables y gastos asociados a categorías como alimentación, transporte, vivienda, salud, entretenimiento, servicios, educación e inversiones. Además, incorporará funcionalidades de presupuestación inteligente, alertas preventivas y generación de reportes financieros personalizados.

El sistema tendrá un enfoque preventivo y accesible, permitiendo que los usuarios reciban notificaciones claras y no agresivas cuando sus gastos estén próximos a alcanzar el límite establecido en sus presupuestos mensuales. Asimismo, incluirá funcionalidades de accesibilidad como ajuste del tamaño del texto para usuarios con baja visión.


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

Actualmente, muchas personas presentan dificultades para administrar correctamente sus finanzas personales debido a la falta de organización, desconocimiento de sus patrones de gasto y ausencia de herramientas que permitan realizar un seguimiento adecuado de su dinero.

Aunque existen aplicaciones financieras en el mercado, muchas se enfocan únicamente en registrar datos sin ofrecer mecanismos preventivos o acompañamiento en la toma de decisiones financieras.

Este proyecto propone el desarrollo de una plataforma financiera integral que no solo permita registrar ingresos y gastos, sino también interpretar la información económica del usuario y generar alertas preventivas que ayuden a evitar excesos de gasto y desequilibrios financieros.

## **2\. Contexto del Negocio**

El mercado actual de aplicaciones de finanzas personales ha experimentado un crecimiento significativo impulsado por la necesidad de los usuarios de adquirir mayor control sobre su dinero, optimizar su liquidez y desarrollar hábitos financieros saludables. Este tipo de soluciones digitales se enmarca dentro del sector de tecnología financiera (FinTech), el cual busca facilitar la gestión económica mediante herramientas accesibles, automatizadas y orientadas al usuario final.

Dentro de este contexto, las aplicaciones existentes suelen centrarse en funciones básicas como el registro de ingresos y gastos, la categorización de transacciones y la visualización de balances generales. Sin embargo, muchas de estas soluciones presentan limitaciones estructurales importantes: carecen de profundidad analítica sobre el comportamiento financiero del usuario, no incorporan mecanismos de prevención del gasto excesivo, y no ofrecen acompañamiento continuo en la toma de decisiones económicas.

Donde la mayoría de estas soluciones presentan limitaciones importantes:

* Se enfocan únicamente en el registro de ingresos y gastos  
* No ofrecen análisis profundo del comportamiento financiero  
* No cuentan con mecanismos preventivos efectivos  
* Presentan interfaces poco intuitivas o sobrecargadas  
* No brindan acompañamiento en la toma de decisiones financieras

Esto genera una oportunidad de negocio clara: desarrollar una plataforma que no solo registre información financiera, sino que la interprete y actúe sobre ella.

Desde una perspectiva empresarial, la propuesta se orienta a:

* Mejorar la experiencia del usuario en la gestión de sus finanzas  
* Aumentar la educación financiera digital  
* Reducir el riesgo de endeudamiento mediante alertas preventivas  
* Ofrecer una solución accesible, simple y orientada al usuario promedio

La aplicación se posiciona como una herramienta de gestión financiera con valor agregado preventivo, diferenciándose de las soluciones tradicionales del mercado.

En este sentido, el problema central del mercado no es únicamente la ausencia de herramientas digitales, sino la falta de sistemas que integren tres dimensiones clave: registro de información, análisis del comportamiento financiero y mecanismos de prevención. Esta brecha funcional representa una oportunidad clara para el desarrollo de soluciones más completas e inteligentes.

Por lo tanto, la propuesta del proyecto se posiciona dentro de una oportunidad de innovación en el sector FinTech, orientándose a desarrollar una plataforma que no solo almacene datos financieros, sino que los interprete, genere alertas preventivas y apoye la toma de decisiones del usuario en tiempo real.

## **2.1\. Contexto del Problema**

Una gran parte de la población no posee claridad sobre:

* Cuánto dinero tiene disponible realmente  
* En qué categorías está gastando más dinero  
* Cómo organizar sus finanzas mensuales  
* Cómo controlar gastos impulsivos  
* Cómo establecer límites de consumo  
* Cómo ahorrar de manera efectiva

Esto genera consecuencias como:

* Endeudamiento  
* Falta de ahorro  
* Descontrol financiero  
* Estrés económico  
* Ansiedad relacionada con el dinero

Por ello surge la necesidad de desarrollar una solución tecnológica que permita administrar la liquidez personal de forma sencilla, visual y preventiva.

## **3\. Objetivo General**

Desarrollar una aplicación de gestión financiera personal que permita registrar, analizar y controlar la información económica del usuario mediante herramientas de seguimiento, presupuestación, visualización y prevención financiera.

## **4\. Objetivos Específicos**

* Implementar un sistema de autenticación y gestión de usuarios que permita el acceso seguro a la aplicación de gestión financiera personal.  
   **Indicador de logro:** Usuarios pueden registrarse e iniciar sesión correctamente.  
* Desarrollar funcionalidades para el registro de ingresos y gastos financieros del usuario.  
   **Indicador de logro:** El sistema permite almacenar transacciones con fecha, monto y categoría sin errores.  
* Implementar la gestión completa de transacciones económicas (crear, editar y eliminar registros).  
   **Indicador de logro:** El usuario puede modificar y eliminar transacciones reflejando cambios inmediatos en el sistema.  
* Clasificar automáticamente o manualmente los ingresos y gastos por categorías financieras.  
   **Indicador de logro:** Todas las transacciones quedan organizadas por categorías (alimentación, transporte, vivienda, etc.).  
* Calcular de manera automática el balance financiero del usuario a partir de sus ingresos y gastos registrados.  
   **Indicador de logro:** El sistema actualiza en tiempo real el saldo disponible del usuario.  
* Generar reportes financieros por periodos de tiempo (diario, semanal, mensual o personalizado).  
   **Indicador de logro:** El usuario puede visualizar reportes filtrados por fechas con datos consistentes.  
* Implementar dashboards con visualizaciones gráficas del comportamiento financiero del usuario.  
   **Indicador de logro:** Se muestran gráficos claros de ingresos, gastos y distribución por categorías.  
* Crear y gestionar presupuestos mensuales generales y por categoría de gasto.  
   **Indicador de logro:** El usuario puede establecer límites de gasto y el sistema los almacena correctamente.  
* Implementar un sistema de alertas preventivas cuando el usuario esté próximo a alcanzar o superar sus presupuestos.  
   **Indicador de logro:** El sistema genera notificaciones automáticas al llegar a umbrales definidos (por ejemplo 80% o 90%).  
* Incorporar recomendaciones financieras básicas basadas en el comportamiento de gasto del usuario.  
   **Indicador de logro:** El sistema muestra sugerencias automáticas relacionadas con ahorro o control de gastos.  
* Integrar funcionalidades de accesibilidad y mejora de la experiencia de usuario (como ajuste de tamaño de texto).  
   **Indicador de logro:** El usuario puede modificar la visualización de la interfaz según sus necesidades de accesibilidad.

## **5\. Alcance del Proyecto**

El presente proyecto contempla el desarrollo de un Producto Mínimo Viable (MVP) de una aplicación de gestión financiera personal, el cual se enfoca en ofrecer funcionalidades esenciales para el registro, análisis, control y prevención del comportamiento financiero del usuario.

El sistema incluirá los siguientes módulos funcionales, directamente relacionados con los objetivos específicos del proyecto:

* **Gestión de usuarios:** registro e inicio de sesión con autenticación básica.  
* **Registro y gestión de transacciones:** creación, edición y eliminación de ingresos y gastos.  
* **Clasificación de transacciones:** organización por categorías financieras definidas por el sistema.  
* **Cálculo de balances financieros:** generación automática del estado financiero del usuario.  
* **Reportes financieros:** visualización de información por periodos de tiempo definidos.  
* **Visualización de datos:** dashboards con gráficos de comportamiento financiero.  
* **Presupuestación:** creación de presupuestos mensuales generales y por categoría.  
* **Sistema de alertas preventivas:** notificaciones cuando el usuario alcance umbrales de gasto.  
* **Recomendaciones financieras básicas:** sugerencias automáticas basadas en el comportamiento del usuario.  
* **Accesibilidad:** opciones de mejora de visualización como ajuste de tamaño de fuente.

El alcance se limita exclusivamente a usuarios individuales, específicamente estudiantes, trabajadores independientes y personas con ingresos variables que requieran control básico de sus finanzas personales.

### **Exclusiones del sistema:**

El sistema no incluye:

* Integración con bancos o entidades financieras reales  
* Procesamiento de pagos o transacciones reales  
* Funcionalidades contables empresariales  
* Sistemas avanzados de inversión o trading  
* Inteligencia artificial avanzada para predicción financiera

## **6\. Idea Central Refinada (Solución propuesta)**

La solución consiste en un sistema de gestión de liquidez personal con enfoque preventivo, diseñado para ayudar al usuario a comprender su comportamiento financiero y tomar decisiones económicas más responsables.

6.1 Gestión Financiera

* Registro de ingresos variables  
* Registro de gastos  
* Clasificación de transacciones  
* Historial financiero  
* Edición y eliminación de movimientos

6.2 Categorías Financieras

* Alimentación  
* Transporte  
* Vivienda  
* Salud  
* Educación  
* Entretenimiento  
* Servicios  
* Inversiones  
* Ahorro  
* Otros gastos personalizados

6.3 Presupuestación Inteligente

* Creación de presupuestos mensuales  
* Definición de límites por categoría  
* Monitoreo de progreso financiero  
* Alertas preventivas

6.4 Sistema de Alertas

El sistema enviará notificaciones cuando:

* Se alcance el 80% del presupuesto  
* Se alcance el 100% del presupuesto  
* Exista exceso de gasto en una categoría

Ejemplo de alerta:

“Has utilizado gran parte de tu presupuesto de transporte este mes. Te recomendamos revisar tus próximos gastos para mantener un mejor control financiero.”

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
* Mejor organización financiera  
* Control de ingresos y gastos  
* Reducción de gastos innecesarios  
* Conciencia financiera  
* Cumplimiento de presupuestos  
* Mejor toma de decisiones

## **10\. Valor Agregado del Proyecto**

* Mejor organización financiera  
* Control de ingresos y gastos  
* Reducción de gastos innecesarios  
* Conciencia financiera  
* Cumplimiento de presupuestos  
* Mejor toma de decisiones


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

                    
  ![][image2]  
***Image.2**.  El diagrama MER muestra la estructura de la base de datos del sistema, incluyendo entidades,                     atributos y relaciones necesarias para gestionar la información financiera de los usuarios.* |

   

 


3. ## **Diagramas de Casos de Uso**

	![][image3]  
***Imag.3**. Los diagramas representan las principales interacciones del usuario con el sistema, incluyendo autenticación,*  
registro de transacciones y consulta del historial financiero.

4. ## **Diagrama de Procesos**

A cada historia de usuario se le implementó su diagrama de procesos, hay algunos que cuentan con subprocesos, e incluso la historia de usuario “Ver categorías disponibles” es un  subproceso de las historias de usuario “Registrar una transacción de ingreso/gasto”.

1. Crear cuenta

   ![][image4]

***Imag.4**. El diagrama muestra el proceso de inicio de sesión del usuario, incluyendo la validación de credenciales y las posibles respuestas del sistema en caso de éxito o error.*

1.1. Iniciar Sesión

![][iniciar_sesion]

***Image.5.**. El diagrama muestra el sub-proceso de inicio de sesión del usuario, incluyendo la validación de credenciales y las posibles respuestas del sistema en caso de éxito o error.*


1.2. Registrarse  
![][image6]

***Image.6.** El diagrama muestra el proceso de registro de usuario, incluyendo el ingreso de datos, su validación y la confirmación o notificación de error por parte del sistema.*

2. Registrar transacción de gasto

![][image7]  
***Image.7.** El diagrama muestra el proceso de registro de gastos, incluyendo el ingreso de los datos, su validación y la confirmación o notificación de error por parte del sistema.*

2.1. Asignar categoría a una transacción

![][image8]  
***Image.8**. El diagrama muestra el proceso de asignación de categoría a una transacción, incluyendo la selección de la categoría y la actualización de la información por parte del sistema.*

3. Registrar transacción de ingreso

![][image9]  
***Image.9.** El diagrama muestra el proceso de registro de ingresos, incluyendo el ingreso de los datos, su validación y la confirmación o notificación de error por parte del sistema.*

3.1. Asignar categoría a una transacción

*![][image10]*  
***Image.10.** El flujo inicia cuando el usuario abre la lista de categorías, luego el sistema carga las categorías disponibles. Después, el usuario selecciona la categoría más adecuada, y el proceso finaliza.*

4. Ver historial de transacciones

![][image11]  
***Image.11.** El proceso inicia cuando el sistema carga todas las transacciones. Luego, el usuario visualiza todas las transacciones y decide el tipo de transacción a filtrar. Finalmente, el sistema muestra las transacciones filtradas y el proceso termina.*


5. Creación de presupuesto 

![][creacion_presupuesto]  
***Image.12.** El proceso inicia cuando el usuario accede al módulo de presupuestos y completa el formulario “Crear Presupuesto Mensual” ingresando el mes, los ingresos esperados y el límite de gastos. Luego, el sistema valida y normaliza la información registrada, calcula el ahorro potencial y almacena el presupuesto. Finalmente, la aplicación garantiza que solo exista un presupuesto por mes para cada usuario mediante reglas de validación en la base de datos.*


6. Sistema de Alertas 

![][sistema_alertas]  
***Image.13.** El proceso inicia cuando el sistema detecta una situación financiera relevante que requiere atención del usuario. Luego, el sistema genera una alerta financiera, asocia una recomendación relacionada y aplica un diseño accesible para mostrar la notificación de manera clara y no agresiva. Posteriormente, el usuario visualiza la alerta financiera y decide si desea cerrarla. Si el usuario no la cierra, la alerta permanece visible. En caso contrario, el usuario selecciona la opción para cerrar la alerta y el sistema la oculta correctamente, finalizando el proceso.*

7. Notificaciones Preventivas 

![][notificaciones]  
***Image.14.** El proceso inicia cuando el usuario registra un gasto dentro de la aplicación. Luego, el sistema actualiza el total de gastos, consulta el presupuesto mensual y calcula el porcentaje consumido del presupuesto disponible. Posteriormente, el sistema evalúa si los gastos alcanzan o superan el 90% del presupuesto establecido. Si no se supera el límite, el proceso continúa normalmente. En caso contrario, el sistema genera una notificación de advertencia, envía la notificación al usuario y muestra una alerta de presupuesto, finalizando el flujo con la notificación enviada.*


8. Ajustes de Texto 

![][ajustes_texto]  
***Image.15.** El proceso inicia cuando el usuario accede a las opciones de accesibilidad de la aplicación. Posteriormente, el usuario decide si desea aumentar o disminuir el tamaño del texto. Según la opción seleccionada, el sistema incrementa o reduce el tamaño de la letra y actualiza la interfaz de usuario. Finalmente, el sistema conserva la configuración visual aplicada, guarda la preferencia de accesibilidad y el proceso termina con la configuración correctamente aplicada.*


Link de BPMN (Word): [https://docs.google.com/document/d/14ut0lPSZi9rNfAg4nwnBJYvBcwDYtBSH/edit?usp=sharing&ouid=117142189639286414663&rtpof=true&sd=true](https://docs.google.com/document/d/14ut0lPSZi9rNfAg4nwnBJYvBcwDYtBSH/edit?usp=sharing&ouid=117142189639286414663&rtpof=true&sd=true) 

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

![][image16]  
***Image.16**. Es un User Story Map donde se organizan las funcionalidades del sistema: arriba están las épicas, debajo los features que las componen, y más abajo las historias de usuario, agrupadas por releases para planificar las entregas.*

**Link de acceso al diagrama:** [USER STORY MAPPING PGLI](https://miro.com/app/board/uXjVGxgZfik=/?share_link_id=772810991770)

## 3.2 Requerimientos y Experiencia de Usuario

Esta sección articula, a través de una narrativa estructurada, el flujo de experiencia de usuario del MVP de PGLI: una aplicación web orientada a la gestión financiera personal. Para cada pantalla se describe el contexto en el que aparece, los elementos de interfaz que la componen, las acciones disponibles para el usuario y las reglas de negocio que la rigen. El objetivo es proporcionar un documento de referencia que conecte los mockups de diseño con la lógica del backend ya implementado, facilitando la comunicación entre el equipo de producto, desarrollo y pruebas.

El flujo cubre los siguientes módulos en el orden en que el usuario los experimenta: registro de cuenta, visualización de categorías, gestión de transacciones (ingresos y gastos), gestión del historial y, finalmente, gestión de presupuestos mensuales incluyendo asignaciones por categoría y seguimiento de progreso.


### 3.2.1. Pantalla: Crear Cuenta

La pantalla de registro es el primer contacto del usuario con la aplicación. Se presenta como un formulario vertical centrado en pantalla, encabezado por un ícono de perfil sobre fondo azul que refuerza visualmente la acción de crear una identidad dentro del sistema. El subtítulo "Completa tus datos para registrarte" orienta al usuario sin ambigüedades sobre la tarea que está a punto de realizar.

El formulario solicita cinco campos: Nombre, Apellido, Correo Electrónico, Contraseña y Confirmación de Contraseña. Los campos de contraseña cuentan con un botón de visibilidad (ícono de ojo) que permite al usuario verificar lo que está escribiendo, reduciendo errores de tipeo. Bajo el campo de contraseña se muestra un texto de ayuda que comunica los requisitos mínimos: al menos 8 caracteres, una mayúscula, una minúscula y un número. Esta validación ocurre tanto en el frontend como en el backend, donde el campo se almacena cifrado con BCrypt.

El CTA principal ("Registrarse") tiene fondo azul sólido y ocupa el ancho completo del formulario, asegurando visibilidad y facilidad de acción. En la parte inferior, un enlace de texto ("¿Ya tienes una cuenta? Inicia sesión") permite a usuarios que llegaron por error redirigirse al login sin fricción.


   ![][image17]

   ***Image.17**. formulario de registro, donde el usuario ingresa sus datos (nombre, apellido, correo y contraseña) para crear una cuenta.*

   
   ### 3.2.2. Pantalla: Catálogo de Categorías

Tras completar el registro (o al navegar a la sección "Categorías" desde el menú principal), el usuario accede al catálogo de categorías predefinidas del sistema. Esta vista tiene un rol fundamentalmente informativo: presenta al usuario las etiquetas con las que podrá clasificar todas sus transacciones.

La pantalla se organiza en dos zonas: una cabecera que incluye el título "Categorías Disponibles" con su ícono violeta y el subtítulo "5 categorías predefinidas para organizar tus finanzas", y un cuerpo con un campo de búsqueda seguido de una cuadrícula de tarjetas. Cada tarjeta contiene un emoji representativo de la categoría, su nombre en negrita y la descripción "Disponible para ingresos y gastos", lo que comunica que el mismo catálogo aplica a ambos tipos de transacción.

Las cinco categorías del sistema son: Alimentación 🍔, Transporte 🚗, Salud ⚕, Entretenimiento 🎮 y Otros 📦. En el modelo de datos corresponden a registros de la tabla categories con user\_id nulo, lo que las distingue de las futuras categorías personalizadas. La barra de búsqueda permite filtrar por nombre, útil cuando el catálogo se amplíe en versiones posteriores del producto.



   ![][image18]

   ***Image.18.** Categorías disponibles, donde el usuario puede ver y buscar categorías como alimentación, transporte, salud, entretenimiento y otros para organizar sus finanzas.*


### 3.2.3. Pantalla: Registrar Ingreso

El formulario "Registrar Ingreso" se activa al seleccionar "Agregar Ingreso" en la barra de navegación principal. Está señalizado con un ícono de flecha ascendente sobre fondo verde, reforzando la asociación cromática entre el color verde y los flujos positivos de dinero que se mantiene consistente en toda la aplicación.

El formulario consta de tres campos obligatorios marcados con asterisco: Monto (con prefijo de signo $), Categoría (desplegable que lista las categorías disponibles) y Fecha (campo de fecha con selector de calendario, pre-completado con la fecha del día). El diseño prioriza el monto en primera posición dado que es el dato más relevante para el usuario al momento de registrar un ingreso.

Al pulsar "Guardar Ingreso", el sistema envía los datos al endpoint correspondiente. Si la operación es exitosa, el usuario es redirigido al historial de transacciones donde puede ver el nuevo registro reflejado. El botón "Cancelar" descarta la acción y regresa al estado anterior sin guardar cambios.


   ![][image19]

   ***Image.19.** Formulario para registrar un nuevo ingreso, donde se ingresan el monto, la categoría y la fecha, permitiendo guardar o cancelar la operación de forma rápida y sencilla*.


   ### 3.2.4. Pantalla: Registrar Gasto

Simétrico al formulario de ingreso, el formulario "Registrar Gasto" utiliza rojo como color dominante: el ícono de flecha descendente, el botón principal "Guardar Gasto" y la señalización visual comunican de forma inmediata al usuario que está registrando una salida de dinero. Este contraste cromático verde/rojo es un patrón de diseño deliberado que se replica en el historial y en el resumen del presupuesto.

A diferencia del formulario de ingresos, aquí el campo Categoría aparece en primera posición, seguido del Monto y la Fecha. Bajo el campo de fecha se muestra el texto de validación "La fecha debe ser menor o igual a la actual", explicitando una restricción que en el formulario de ingresos estaba implícita. Esta asimetría refleja que el campo de gastos fue desarrollado en una iteración posterior con mayor atención a la comunicación de las reglas de validación.

El flujo de confirmación es idéntico al de ingresos: al guardar exitosamente, el usuario es redirigido al historial donde el nuevo gasto aparece reflejado de inmediato con signo negativo y color rojo.

   ![][image20]

   

   ***Image.20.** Formulario para registrar un nuevo gasto, donde se selecciona la categoría, se ingresa el monto y la fecha, permitiendo guardar o cancelar la operación con validaciones básicas.*

   

   

   ### 3.2.5. Pantalla: Historial de Transacciones (estado vacío)

El historial de transacciones en su estado inicial presenta un patrón de "empty state" diseñado para no dejar al usuario en un callejón sin salida. En lugar de mostrar una lista vacía, la pantalla comunica activamente el estado ("0 transacciones registradas") y proporciona orientación: "Comienza agregando tu primer ingreso o gasto".

La pantalla incluye desde el primer momento la barra de filtros con los tres segmentos: Todas, Ingresos y Gastos. El segmento "Todas" aparece seleccionado por defecto (fondo azul). También está presente la barra de búsqueda por categoría. Estos elementos están visibles incluso cuando no hay datos, anticipando el comportamiento que tendrán una vez que el usuario comience a registrar movimientos.

El ícono de reloj con flecha circular que aparece tanto en la cabecera como en el centro del área vacía actúa como señal visual consistente que el usuario aprenderá a asociar con el historial a medida que use la aplicación.


   ![][image21]

   ***Image.21.** Sección que muestra el historial de ingresos y gastos registrados, con opciones de búsqueda y filtrado por tipo de transacción, indicando cuando no hay datos disponibles.*


### 3.2.6. Pantalla: Historial con transacciones registradas

Una vez que el usuario ha registrado al menos una transacción, el historial cobra vida. Cada entrada se presenta como una fila con el ícono del tipo de transacción (flecha verde ascendente para ingresos, roja descendente para gastos), el nombre de la categoría con su badge de tipo, la fecha de la transacción, el monto con signo (+ verde para ingresos, – rojo para gastos) y dos iconos de acción: editar (lápiz) y eliminar (papelera roja).

En la parte inferior de la pantalla se despliega el panel "Resumen del Filtro" que muestra en tiempo real el conteo de transacciones visibles, el total de ingresos y el total de gastos. Este resumen se actualiza dinámicamente al cambiar el filtro activo o realizar una búsqueda por categoría, dando al usuario retroalimentación inmediata sobre su situación financiera en el período visible.

La barra de navegación superior confirma que el usuario está autenticado, mostrando su nombre ("juan perez") y el enlace de cierre de sesión. Los atajos de "Agregar Ingreso" y "Agregar Gasto" en la barra de navegación permiten añadir nuevas transacciones sin necesidad de salir del historial.


   ![][transacciones_registradas]

   ***Image.22.** Lista cronológica de movimientos financieros con badges de tipo, montos codificados por color (verde/rojo) y botones de acción; incluye una barra superior de usuario y un panel inferior de "Resumen del Filtro" que calcula totales en tiempo real.*


### 3.2.7. Pantalla: Editar Categoría de una Transacción

Al pulsar el ícono de lápiz junto a una transacción en el historial, se despliega un modal "Editar Categoría". El diseño de este modal toma una decisión consciente: solo expone el campo de categoría como editable, no el monto ni la fecha. Esta restricción refleja la filosofía de integridad del registro financiero: los datos económicos registrados deben ser inmutables para garantizar la trazabilidad, mientras que la clasificación (categoría) puede corregirse sin comprometer la veracidad del movimiento.

El modal muestra en la sección superior, sobre fondo gris claro, el contexto de la transacción que se está editando: categoría actual y monto. Esto previene errores al asegurarse de que el usuario sabe exactamente qué transacción está modificando. El único campo editable es el desplegable "Nueva categoría", que lista todas las categorías disponibles. Los botones "Cancelar" y "Guardar" cierran o confirman la acción respectivamente.

   ![][editar_categoria]

   ***Image.23.** Modal interactivo de corrección que muestra en un bloque superior gris el contexto inmutable de la transacción (categoría actual y monto) para evitar equivocaciones, habilitando únicamente un menú desplegable para asignar la nueva categoría.*


### 3.2.8. Pantalla: Confirmar Eliminación de Transacción

La eliminación de una transacción es la acción más irreversible dentro del módulo de transacciones. Por ello, el sistema implementa un modal de confirmación con doble mecanismo de seguridad: primero, muestra un resumen completo de la transacción que va a eliminarse (Tipo, Categoría, Monto y Fecha) para que el usuario pueda verificar que es la correcta; segundo, solicita la contraseña del usuario para confirmar su identidad antes de proceder.

Este patrón de "confirmación con contraseña" va más allá del típico diálogo "¿Estás seguro?" y ofrece una capa adicional de protección contra eliminaciones accidentales, especialmente importante en un contexto financiero donde la pérdida de un registro puede tener consecuencias para la contabilidad del usuario. El botón "Eliminar" solo se activa cuando el campo de contraseña tiene contenido.

Los botones "Cancelar" (neutro) y "Eliminar" (rojo con ícono de papelera) mantienen la consistencia cromática de peligro establecida en el resto de la aplicación.

   ![][eliminar_transaccion]

   ***Image.24.** Ventana emergente de seguridad para borrado irreversible; despliega el resumen completo del movimiento (Tipo, Categoría, Monto y Fecha) y exige la contraseña del usuario como doble factor de confirmación antes de activar el botón de eliminar.*


### 3.2.9. Pantalla: Crear Presupuesto Mensual

El módulo de presupuestos comienza con el formulario "Crear Presupuesto Mensual", accesible desde el ítem "Presupuestos" de la barra de navegación. El encabezado con ícono de signo $ y el subtítulo "Organiza tus finanzas y controla tus gastos" comunican claramente la propuesta de valor de esta funcionalidad.

El formulario solicita tres datos fundamentales: el Mes al que aplica el presupuesto (selector de fecha que el sistema normaliza internamente al primer día del mes), los Ingresos Esperados (total de ingresos que el usuario anticipa recibir ese mes) y el Límite de Gastos (techo máximo que el usuario se permite gastar). La diferencia entre ambos valores representa el ahorro potencial del período.

Esta estructura de dos cifras (ingreso esperado vs. límite de gasto) es el núcleo del modelo presupuestario de la aplicación y corresponde directamente a los campos total\_income y expense\_limit de la tabla budgets en el backend. El sistema impone la regla de que solo puede existir un presupuesto por mes por usuario, garantizada mediante una constraint UNIQUE(user\_id, month) en la base de datos.

   ![][crear_presupuesto]

   ***Image.25.** Formulario base del módulo presupuestario; solicita la selección del Mes correspondiente, los Ingresos Esperados y el Límite de Gastos global, asegurando la regla de negocio de un único presupuesto por período mensual.*


### 3.2.10. Pantalla: Asignación por Categoría

Una vez creado el presupuesto global, el usuario puede distribuir el límite de gasto entre las distintas categorías disponibles. Esta pantalla presenta el panel "Asignación por Categoría" con dos elementos clave: en la esquina superior derecha el indicador "Disponible: $250,000.00" que muestra el saldo del expense\_limit aún sin asignar, y debajo, la lista de las cinco categorías, cada una con su monto asignado actual ($0.00 inicialmente) y un ícono de edición.

El modelo de datos que soporta esta pantalla es la tabla budget\_allocations, que actúa como tabla pivote entre budgets y categories. Cada fila de la lista corresponde a un registro potencial en budget\_allocations; al editar el monto de una categoría, el sistema crea o actualiza el registro correspondiente. El invariante central que el backend protege es que la suma de todos los amounts de las asignaciones de un presupuesto no puede superar el expense\_limit del presupuesto padre.

El indicador de disponible se actualiza dinámicamente conforme el usuario va asignando montos a las categorías, proporcionando retroalimentación inmediata sobre el saldo restante por distribuir. Esta vista es, en esencia, la herramienta de planeación financiera que permite al usuario decidir cuánto de su techo de gasto destinará a cada área de su vida.

   ![][asignacion_categoria]

   ***Image.26.** Panel de planificación y distribución financiera; expone en la esquina superior derecha un indicador dinámico del saldo "Disponible" restante del techo de gasto y lista las categorías con sus respectivos montos asignados y controles de edición.*

### 3.2.11. Pantalla: Editar Presupuesto Mensual

El modal "Editar Presupuesto Mensual" permite al usuario modificar los dos valores monetarios del presupuesto: Ingresos Esperados y Límite de Gastos. La pantalla muestra los valores actuales pre-cargados en los campos (en el ejemplo, $1,300,000 y $540,000 respectivamente), lo que facilita la edición incremental sin necesidad de recordar los valores anteriores.

Nótese que el campo Mes no es editable: la identidad de un presupuesto está definida por el mes al que pertenece, y modificarla equivaldría a crear un presupuesto diferente. Esta restricción está implícita en el diseño del modal al no incluir dicho campo, y está reforzada en el backend donde el UPDATE no acepta cambios en el campo month.

Una validación crítica ocurre en el backend al actualizar el límite de gastos: si el nuevo expense\_limit es menor a la suma de las asignaciones por categoría ya existentes, el sistema rechaza la operación con un mensaje descriptivo que incluye tanto el nuevo límite propuesto como el total ya asignado. Esto protege la coherencia entre el presupuesto global y sus distribuciones por categoría.


   ![][editar_presupuesto]

   ***Image.27.** Modal de modificación incremental que precarga las cifras vigentes de ingresos estimados y límite de gastos, manteniendo bloqueado el campo de Mes para preservar la identidad y coherencia del registro con las asignaciones previas.*


### 3.2.12. Pantalla: Confirmar Eliminación de Presupuesto

Al igual que con las transacciones, la eliminación de un presupuesto requiere confirmación explícita. El modal muestra el resumen del presupuesto a eliminar: mes, monto del presupuesto (expense\_limit) e ingresos esperados (total\_income). La información presentada permite al usuario verificar que está eliminando el presupuesto correcto.

Lo que distingue este modal del de eliminación de transacciones es la advertencia adicional en texto rojo: "Esta acción no se puede deshacer. Todas las asignaciones por categoría también se eliminarán." Esta advertencia comunica explícitamente el efecto en cascada: al eliminar un presupuesto se eliminan automáticamente todos sus registros asociados en budget\_allocations. El usuario comprende así las consecuencias completas de la acción antes de confirmarla.

A diferencia del modal de eliminación de transacciones, este no solicita contraseña. La confirmación se da simplemente pulsando el botón "Eliminar", lo que sugiere una oportunidad de mejora en términos de seguridad para versiones futuras, especialmente si los presupuestos tienen asignaciones significativas.


   ![][eliminar_presupuesto]

   ***Image.28.** Cuadro de diálogo de confirmación que resume los datos del presupuesto e incorpora una advertencia destacada en color rojo que notifica la eliminación automática en cascada de todas las asignaciones por categoría vinculadas.*


### 3.2.13. Pantalla: Visualización del estado presupuestal

El panel "Progreso del Presupuesto" es la vista de cierre del módulo presupuestario y la más rica en información. Presenta cuatro tarjetas métricas en la parte superior: Ingresos Esperados (en violeta), Presupuesto Total/expense\_limit (en azul), Total Gastado (en rojo, calculado en tiempo real sumando las transacciones de tipo EXPENSE del mes), y Presupuesto Restante (en verde cuando es positivo, en rojo cuando se ha superado el límite).

Debajo de las tarjetas, la sección "Progreso General" muestra una barra de progreso que representa el porcentaje del límite de gasto consumido. En el mockup, la barra está al 0.0% porque no hay transacciones de gasto registradas para ese mes. A medida que el usuario registre gastos, la barra irá avanzando y cambiando de color (verde → amarillo → rojo) para señalizar visualmente el nivel de riesgo de sobrepasar el presupuesto.

La barra de acciones en la parte superior del panel (Editar, Eliminar, Nuevo Presupuesto) pone los controles de gestión al alcance inmediato del usuario sin necesidad de navegar a otra pantalla. Esta decisión de diseño reduce la fricción para las operaciones de mantenimiento del presupuesto y refleja que esta vista es el hub central desde el que el usuario administra su presupuesto mensual.

   ![][estado_presupuestal]

   ***Image.29.** Hub central y vista de cierre del módulo; integra cuatro tarjetas de métricas por colores (Ingresos, Presupuesto Total, Total Gastado y Restante), una barra de progreso general de riesgo de consumo y una barra de acciones rápidas de gestión.*


## 3.3 Requerimientos y Experiencia de Usuario: Lineamientos de Diseño Gráfico

El sistema de diseño de PGLI se construye sobre una paleta cromática reducida y semánticamente cargada, donde el color no es decoración sino lenguaje. El azul primario \#2563EB (Tailwind blue-600, equivalente al token por defecto de shadcn/ui) opera como el color del sistema: aparece en el botón de registro, en el filtro activo del historial, en el botón "Nuevo Presupuesto" y en los enlaces de navegación de la marca. 

No representa un estado financiero, sino la identidad de la aplicación y las acciones principales del sistema. Sobre ese azul se construye un eje binario que es el verdadero motor visual de la app: el verde \#16A34A (green-600) para todo lo relacionado con ingresos, saldos positivos y acciones de guardado favorable, y el rojo \#DC2626 (red-600) para gastos, eliminaciones y estados de exceso presupuestal. Este par cromático se mantiene sin excepción en todas las pantallas revisadas — botones, montos, íconos de tendencia, badges de tipo — y debe tratarse como un contrato de diseño irrompible para cualquier pantalla futura. 

Como color de acento secundario aparece el violeta \#7C3AED (violet-700), utilizado exclusivamente para el módulo de categorías y para el valor de ingresos esperados en el panel de progreso, aportando una tercera dimensión cromática sin interferir con el eje financiero verde-rojo. Los fondos del sistema se organizan en tres capas: blanco puro \#FFFFFF para las tarjetas y superficies interactivas, \#F8FAFC (slate-50) para el fondo de página, y una serie de tints pastel derivados de los colores semánticos — \#DCFCE7 para íconos de ingreso, \#FEE2E2 para íconos de gasto, \#EDE9FE para íconos de categoría — que contextualizan visualmente el tipo de contenido antes de que el usuario lea el texto.

La tipografía del sistema corresponde a Inter, fuente por defecto de la configuración de shadcn/ui con Tailwind CSS, en consonancia con el lineamiento del documento institucional que indica usar la fuente por defecto de la librería. Se utiliza en dos pesos únicamente: 400 para cuerpo, captions y textos de ayuda, y 500 para encabezados, labels de formulario y valores métricos destacados. La escala comienza en los títulos de pantalla a 24 píxeles con peso 500 (casos como "Crear Cuenta", "Historial de Transacciones"), desciende a 20 píxeles para encabezados de sección secundaria, a 16 píxeles para subtítulos de componente, a 14 píxeles para el cuerpo de texto general y placeholders, a 13 píxeles para los labels de formulario y el texto de navegación, a 12 píxeles para captions y textos de ayuda inline, y a 11 píxeles para metadatos como fechas de transacción o el texto de hint bajo los campos. Existe un nivel adicional para los valores monetarios en el panel de progreso, que se muestra entre 22 y 28 píxeles en peso 500 con el color semántico correspondiente a su tipo — violeta para ingresos esperados, azul para presupuesto total, rojo para gasto acumulado, verde para saldo restante — convirtiendo las cifras en indicadores de estado que se leen antes de procesar el número.

El sistema de espaciado sigue la escala base de 4 píxeles de Tailwind sin desviaciones. Los gaps mínimos entre elementos relacionados (ícono y texto) se resuelven en 4 u 8 píxeles. El espaciado interno de las tarjetas y el gap entre tarjetas de categoría operan en 12 y 16 píxeles. La separación entre campos de formulario se establece en 24 píxeles, y el padding horizontal de los contenedores principales en 32 píxeles. Las separaciones entre módulos completos de página, como la distancia entre la cabecera y el primer bloque de contenido, se resuelven en 48 píxeles. Este sistema es completamente compatible con las utilidades de espaciado de Tailwind (gap-3, p-4, px-8, py-12) sin necesidad de valores arbitrarios, lo que garantiza consistencia al generar código con V0 o Lovable.

Los radios de borde siguen una jerarquía de tres niveles que comunica la naturaleza del componente. Los modales de diálogo —como "Editar Categoría", "Confirmar Eliminación" o "Editar Presupuesto Mensual"— usan rounded-lg (12 píxeles), el nivel más generoso, que aporta suavidad a las superficies flotantes y las distingue visualmente del contenido de fondo. Las tarjetas de contenido, las tarjetas de categoría y los contenedores de sección usan rounded-md (8 píxeles), un nivel neutro que comunica estructura sin exceso de personalidad. Los campos de formulario (Input, Select) y los botones usan rounded (6 píxeles), un radio discreto que mantiene la legibilidad en elementos de interacción directa. Los badges de tipo de transacción ("Ingreso", "Gasto") usan rounded-full (9999 píxeles) como píldoras, diferenciándose intencionalmente del resto del sistema para señalizar su función de etiqueta. En ningún caso se aplican sombras de elevación (box-shadow): la jerarquía visual se construye exclusivamente con fondo, borde y radio, en línea con la estética plana que shadcn/ui establece por defecto.

Los componentes de shadcn/ui identificados en los mockups son, en orden de frecuencia de aparición: Button en sus variantes default (azul), destructive (rojo) y ghost (neutro con borde); Input como campo de texto con label flotante y hint text; Select para los desplegables de categoría y fecha; Badge en variantes personalizadas de ingreso y gasto; Dialog para todos los modales de confirmación y edición; Progress para la barra de consumo del presupuesto; y NavigationMenu para la barra superior con los accesos directos. La instrucción del lineamiento de usar Tailwind CSS solo cuando shadcn no cubra el caso es respetada por los mockups: los únicos elementos que requieren clases de Tailwind directas son los fondos de página (bg-slate-50), los grids de tarjetas de categoría (grid-cols-3) y los colores semánticos de los valores monetarios, que se implementan como clases de color directas (text-green-600, text-red-600, text-violet-700, text-blue-600).

Respecto a los lineamientos de accesibilidad del Proyecto A11Y, la evaluación de los mockups arroja un cumplimiento sólido en los criterios de nivel A más críticos, con algunas brechas identificables en nivel AA. En la dimensión de contraste de color (criterio 15 de la lista), los colores semánticos principales superan el ratio mínimo de 4.5:1 exigido por WCAG AA: el verde \#16A34A sobre blanco alcanza 4.54:1 y el rojo \#DC2626 sobre blanco alcanza 4.6:1, ambos dentro del umbral. El azul \#2563EB sobre blanco alcanza 5.9:1, ampliamente suficiente. En la dimensión de formularios (criterio 9), todos los campos presentan label visible y texto de ayuda o validación, y los campos requeridos están marcados con asterisco, aunque sería más robusto complementar el asterisco con texto aria-required="true" en el HTML. En la dimensión de encabezados (criterio 5), la jerarquía H1 → H2 → H3 se respeta sin saltar niveles en todas las pantallas revisadas. En la dimensión de controles (criterio 7), los botones de acción destructiva combinan texto y símbolo sin depender únicamente del ícono para transmitir su función.  


4. # **Diseño Técnico y Arquitectura**

1. ## **Arquitectura del Sistema**

   *![][image30]*

   ***Image.30.** Representación de la arquitectura de despliegue de la aplicación de finanzas personales, mostrando la interacción entre el frontend, backend y base de datos en distintos entornos.*

   

   

   **ARQUITECTURA HEXAGONAL (CLEAN ARCHITECTURE \- ADAPTADORES Y PUERTOS)**

   

   La aplicación se fundamenta en el patrón de Arquitectura Hexagonal, propuesto originalmente por Alistair Cockburn. La premisa central de este diseño es el aislamiento absoluto de la lógica de negocio (el núcleo) respecto a los mecanismos de entrega y persistencia. 

   

1. **Distribución de Componentes por Capas**

* **Dominio (Core):** Representa el estrato de mayor abstracción. Contiene las entidades y las reglas de negocio que son independientes de cualquier tecnología. Al ser agnóstico a frameworks, se garantiza que el activo más valioso de la organización (su lógica) no sufra de obsolescencia tecnológica.  
    
* **Capa de Aplicación (Casos de Uso):** Actúa como orquestadora de los procesos. Mediante la implementación de Puertos (Interfaces), define el contrato de lo que el sistema es capaz de realizar. Esta capa asegura que la lógica de flujo sea coherente y segregada, siguiendo el Principio de Responsabilidad Única (SRP).  
    
* **Capa de Infraestructura (Adaptadores):** Constituye el borde del sistema. Aquí residen los Adaptadores, los cuales traducen los requerimientos del mundo exterior (HTTP/REST, JPA/SQL) al lenguaje del dominio. Esta separación permite que la infraestructura sea intercambiable sin afectar al núcleo.

  *![][image31]*

  ***Image.31.** Ilustración del diseño arquitectónico basado en capas, donde se separan dominio, aplicación e infraestructura, destacando la organización y responsabilidades de cada nivel.*


  


  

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

2. # **Diseño Estático \- Diagrama de Clases**

   ![][image32]

   ***Image.32.** Diagrama de clases que representa la estructura estática del sistema, mostrando las entidades principales (Usuario, Categoría y Transacción), sus atributos, métodos y las relaciones entre ellas, incluyendo la clasificación de categorías mediante un tipo enumerado.*


   

   *![][image33]*

   ***Image.33.** Diagrama de arquitectura basado en el patrón hexagonal (puertos y adaptadores).* 



   [*Enlace al diagrama de clases*](https://drive.google.com/file/d/1iPkTXtf_k5X_6Io_V5x4Q_sCtjGMkAWb/view?usp=sharing)




## 4.3. Diseño Dinámico - Diagramas de Secuencias 

### 4.3.1. Caja Negra

El diagrama de caja negra representa el funcionamiento general de la aplicación de gestión financiera personal con enfoque preventivo. El sistema recibe como entradas los datos del usuario, ingresos, gastos, categorías, presupuestos y periodos de tiempo. A partir de esta información, el sistema procesa y analiza los datos financieros aplicando reglas de negocio como autenticación segura, validación de límites de gasto, cálculo automático de balances y gestión de presupuestos. Como resultado, la aplicación genera salidas como dashboards financieros, reportes, gráficos estadísticos, alertas preventivas, recomendaciones administrativas e historial de transacciones. Además, el sistema considera restricciones relacionadas con seguridad, privacidad, rendimiento y accesibilidad, orientándose a usuarios como estudiantes, trabajadores independientes y personas interesadas en educación financiera.

   *![][image34]*

   ***Image.34.** Diagrama de secuencia basado en la estructura de caja negra.*


### 4.3.2. Diseño Técnico y Arquitectura — Caja Blanca

### 1\. Arquitectura General

El proyecto implementa **arquitectura hexagonal estricta**. Cada módulo se divide en tres capas con una regla de dependencia clara: las capas internas nunca dependen de las externas. El dominio no conoce JPA ni Spring.

#### Capas por módulo

1. **Infrastructure (entrada):** Controller, DTO, Command  
2. **Application:** UseCase (port/in), Service, RepositoryPort (port/out)  
3. **Infrastructure (salida):** PersistenceAdapter, Mapper, JpaRepository, Base de datos

#### Flujo general de una solicitud

Client \-\> Controller \-\> UseCase (port/in) \-\> Service \-\> RepositoryPort (port/out) \-\> PersistenceAdapter \-\> JpaRepository \-\> DB

---

### 2\. Módulos

| Módulo | Responsabilidad | Paquete base |
| :---- | :---- | :---- |
| identity | Registro y consulta de usuarios | com.code\_factory.backend.identity |
| classification | Gestión de categorías | com.code\_factory.backend.classification |
| transaction | Registro y consulta de transacciones | com.code\_factory.backend.transaction |
| budgeting | Presupuestos y asignaciones por categoría | com.code\_factory.backend.budgeting |
| shared | Configuración global, manejo de excepciones | com.code\_factory.backend.shared |

---

### 3\. Modelo de Base de Datos

#### Tabla: users

| Campo | Tipo | Restricciones |
| :---- | :---- | :---- |
| id | UUID | PK |
| first\_name | VARCHAR(100) | NOT NULL |
| last\_name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(150) | NOT NULL, UNIQUE |
| password | VARCHAR | NOT NULL |

#### Tabla: categories

| Campo | Tipo | Restricciones |
| :---- | :---- | :---- |
| id | UUID | PK |
| name | VARCHAR(100) | NOT NULL, UNIQUE |
| type | VARCHAR(20) | NOT NULL — valores: INCOME, EXPENSE |
| user\_id | UUID | NULL (categoría global) o FK a users |

#### Tabla: transactions

| Campo | Tipo | Restricciones |
| :---- | :---- | :---- |
| id | UUID | PK |
| user\_id | UUID | FK a users |
| category\_id | UUID | FK a categories |
| amount | DECIMAL(15,2) | NOT NULL |
| description | VARCHAR | — |
| transaction\_date | DATE | — |
| created\_at | TIMESTAMP | Inmutable, asignado automáticamente |

#### Tabla: budgets

| Campo | Tipo | Restricciones |
| :---- | :---- | :---- |
| id | UUID | PK |
| user\_id | UUID | FK a users, NOT NULL |
| month | DATE | NOT NULL |
| total\_income | DECIMAL(15,2) | NOT NULL |
| expense\_limit | DECIMAL(15,2) | NOT NULL |
| created\_at | TIMESTAMP | Inmutable, asignado automáticamente |

Restricción única: `(user_id, month)` — un presupuesto por mes por usuario.

#### Tabla: budget\_allocations

| Campo | Tipo | Restricciones |
| :---- | :---- | :---- |
| id | UUID | PK |
| budget\_id | UUID | FK a budgets, NOT NULL |
| category\_id | UUID | FK a categories, NOT NULL |
| amount | DECIMAL(15,2) | NOT NULL |
| created\_at | TIMESTAMP | Inmutable, asignado automáticamente |

Restricción única: `(budget_id, category_id)` — una categoría por presupuesto.

#### Relaciones entre tablas

| Tabla A | Cardinalidad | Tabla B | Nota |
| :---- | :---- | :---- | :---- |
| users | 1:N | categories | userId nullable para categorías globales |
| users | 1:N | transactions | — |
| categories | 1:N | transactions | — |
| users | 1:N | budgets | — |
| budgets | 1:N | budget\_allocations | — |
| categories | 1:N | budget\_allocations | — |
| budgets | M:N | categories | Resuelta a través de budget\_allocations |

---

### 4\. Componentes por Módulo

#### Módulo identity

- **UserController** usa `RegisterUserUseCase` y `FindUserUseCase`  
- **RegisterUserService** implementa `RegisterUserUseCase`; depende de `UserRepositoryPort` y `PasswordEncoderPort`  
- **FindUserService** implementa `FindUserUseCase`; depende de `UserRepositoryPort`  
- **UserPersistenceAdapter** implementa `UserRepositoryPort`; usa `JpaUserRepository` y `UserMapper`  
- **BCryptPasswordEncoderAdapter** implementa `PasswordEncoderPort`

#### Módulo classification

- **CategoryController** usa `ListCategoriesUseCase`  
- **ListCategoriesService** implementa `ListCategoriesUseCase`; depende de `CategoryRepositoryPort`  
- **CategoryPersistenceAdapter** implementa `CategoryRepositoryPort`; usa `JpaCategoryRepository` y `CategoryMapper`

#### Módulo transaction

- **TransactionController** usa los cinco use cases del módulo  
- Los cinco servicios dependen de `TransactionRepositoryPort`, `UserRepositoryPort` y `CategoryRepositoryPort`  
- **TransactionPersistenceAdapter** implementa `TransactionRepositoryPort`; usa `JpaTransactionRepository` y `TransactionMapper`

#### Módulo budgeting

- **BudgetController** usa los use cases de creación, listado, actualización, resumen, progreso y eliminación de presupuestos  
- **BudgetAllocationController** usa los use cases de creación y actualización de asignaciones  
- Los servicios dependen de `BudgetRepositoryPort`, `BudgetAllocationRepositoryPort`, `CategoryRepositoryPort`, `UserRepositoryPort` y `ActualExpensePort`  
- **ActualExpenseAdapter** implementa `ActualExpensePort` con queries SQL nativas vía `EntityManager`

---

### 5\. Diagramas de Secuencia — Caja Blanca

Cada diagrama muestra las llamadas internas entre clases concretas para procesar un request. Los pasos están numerados en orden de ejecución.

---

#### 5.1 Registrar Usuario

**Endpoint:** `POST /api/v1/auth/register` **Body:** `{ firstName, lastName, email, password, passwordConfirmation }` **Respuesta exitosa:** 201 Created

**Pasos:**

1. El cliente envía el request al **UserController.register(UserRegistrationRequest)**.  
2. Spring valida las anotaciones Bean Validation (`@NotBlank`, `@Email`, `@Size`).  
3. El Controller valida manualmente que `password == passwordConfirmation`. Si no coinciden, lanza excepción.  
4. El Controller construye un objeto `User` con `id = UUID.randomUUID()` y llama a **RegisterUserUseCase.register(user)**, implementado por **RegisterUserService**.  
5. El Service llama a **UserRepositoryPort.existsByEmail(email)**, delegando a **UserPersistenceAdapter**, que ejecuta en la BD: `SELECT EXISTS(SELECT 1 FROM users WHERE email = ?)`. Si ya existe, lanza `RuntimeException("Email ya registrado")`.  
6. El Service llama a **PasswordEncoderPort.encode(rawPassword)**, delegando a **BCryptPasswordEncoderAdapter**, que retorna el hash BCrypt.  
7. El Service asigna la contraseña hasheada al objeto `User`.  
8. El Service llama a **UserRepositoryPort.save(user)**, delegando a **UserPersistenceAdapter**:  
   - Convierte `User` a `UserEntity` con **UserMapper.toEntity(user)**.  
   - Ejecuta en la BD: `INSERT INTO users`.  
   - Convierte `UserEntity` de vuelta a `User` con **UserMapper.toDomain(entity)**.  
9. El Controller retorna `ResponseEntity<User>(201 Created)`.

---

#### 5.2 Consultar Usuarios

**Endpoint:** `GET /api/v1/auth/users?email=&firstName=&lastName=` **Respuesta exitosa:** 200 OK

**Pasos:**

1. El cliente envía el request al **UserController.findUsers(email?, firstName?, lastName?)**.  
2. El Controller llama a **FindUserUseCase.findUsers(email, firstName, lastName)**, implementado por **FindUserService**.  
3. El Service llama a **UserRepositoryPort.findAllFiltered(email, firstName, lastName)**, delegando a **UserPersistenceAdapter**:  
   - Ejecuta **JpaUserRepository.findWithFilters(...)** con JPQL: `WHERE (email IS NULL OR email LIKE %) AND (firstName IS NULL OR firstName LIKE %) AND ...`.  
   - La BD retorna `List<UserEntity>`.  
   - Cada entidad se convierte con **UserMapper.toDomain(entity)** y se retorna como `List<User>`.  
4. El Controller mapea cada `User` a `UserResponse` (ocultando el campo password).  
5. Retorna `ResponseEntity<List<UserResponse>>(200 OK)`.

---

#### 5.3 Listar Categorías

**Endpoint:** `GET /api/v1/categories?name=&type=` **Respuesta exitosa:** 200 OK

**Pasos:**

1. El cliente envía el request al **CategoryController.getCategories(name?, type?)**.  
2. El Controller llama a **ListCategoriesUseCase.getCategories(name, type)**, implementado por **ListCategoriesService**.  
3. El Service llama a **CategoryRepositoryPort.findGlobalCategories(name, type)**, delegando a **CategoryPersistenceAdapter**:  
   - Ejecuta **JpaCategoryRepository.findGlobalWithFilters(name, type)** con JPQL: `WHERE user_id IS NULL AND (name IS NULL OR name LIKE %) AND (type IS NULL OR type = :type)`.  
   - La BD retorna `List<CategoryEntity>`.  
   - Cada entidad se convierte con **CategoryMapper.toDomain(entity)**.  
4. El Controller retorna `ResponseEntity<List<Category>>(200 OK)`.

---

#### 5.4 Registrar Ingreso

**Endpoint:** `POST /api/v1/transactions/income` **Body:** `{ userId, categoryId, amount, description, transactionDate }` **Respuesta exitosa:** 201 Created

**Pasos:**

1. El cliente envía el request al **TransactionController.registerIncome(RegisterIncomeRequest)**.  
2. Spring valida las anotaciones Bean Validation (`@NotNull`, `@Positive` en amount).  
3. El Controller construye un `RegisterIncomeCommand` y llama a **RegisterIncomeUseCase.registerIncome(command)**, implementado por **RegisterIncomeService**.  
4. El Service llama a **UserRepositoryPort.findById(userId)** — BD: `SELECT * FROM users WHERE id = ?`. Si no existe, lanza `RuntimeException("Usuario no encontrado")`.  
5. El Service llama a **CategoryRepositoryPort.findById(categoryId)** — BD: `SELECT * FROM categories WHERE id = ?`. Si no existe, lanza `RuntimeException("Categoría no encontrada")`. Si `category.type != INCOME`, lanza `RuntimeException("Categoría no es de tipo INCOME")`.  
6. El Service construye `Transaction(id = UUID.randomUUID(), userId, categoryId, amount, description, transactionDate)`.  
7. El Service llama a **TransactionRepositoryPort.save(transaction)**, delegando a **TransactionPersistenceAdapter**:  
   - Convierte a `TransactionEntity` con **TransactionMapper.toEntity(transaction)**. La anotación `@PrePersist` asigna `createdAt = LocalDateTime.now()`.  
   - BD: `INSERT INTO transactions`.  
   - Convierte de vuelta con **TransactionMapper.toDomain(entity)**.  
8. El Controller retorna `ResponseEntity<Transaction>(201 Created)`.

---

#### 5.5 Registrar Gasto

**Endpoint:** `POST /api/v1/transactions/expense` **Body:** `{ userId, categoryId, amount, description, transactionDate }` **Respuesta exitosa:** 201 Created

**Pasos:**

El flujo es idéntico al de Registrar Ingreso (5.4), con las siguientes diferencias:

- El Controller llama a **RegisterExpenseUseCase.registerExpense(command)**, implementado por **RegisterExpenseService**.  
- En el paso 5, la validación del tipo de categoría exige `category.type == EXPENSE`. Si es diferente, lanza `RuntimeException("Categoría no es de tipo EXPENSE")`.

---

#### 5.6 Historial de Transacciones

**Endpoint:** `GET /api/v1/transactions/history/{userId}?type=&limit=10&offset=0` **Respuesta exitosa:** 200 OK

**Pasos:**

1. El cliente envía el request al **TransactionController.getHistory(userId, type?, limit, offset)**.  
2. El Controller llama a **ListTransactionsUseCase.getHistoryByUserId(userId, type, limit, offset)**, implementado por **ListTransactionsService**.  
3. El Service llama a **TransactionRepositoryPort.findByUserIdAndType(userId, type, limit, offset)**, delegando a **TransactionPersistenceAdapter**:  
   - Construye un `PageRequest` con `limit` y `offset`.  
   - Ejecuta **JpaTransactionRepository.findByUserIdAndType(userId, type, pageable)** con JPQL que hace JOIN a `categories` para filtrar por tipo.  
   - BD: `SELECT t.*, c.name, c.type FROM transactions t JOIN categories c ON t.category_id = c.id WHERE t.user_id = ? AND (? IS NULL OR c.type = ?) ORDER BY t.transaction_date DESC LIMIT ? OFFSET ?`.  
   - Cada resultado se convierte con **TransactionMapper.toDomain(entity)**.  
4. El Controller mapea cada `Transaction` a `TransactionResponse` (agrega `categoryName` y `categoryType` del JOIN).  
5. Retorna `ResponseEntity<List<TransactionResponse>>(200 OK)`.

---

#### 5.7 Actualizar Categoría de Transacción

**Endpoint:** `PATCH /api/v1/transactions/{transactionId}/category` **Body:** `{ categoryId }` **Respuesta exitosa:** 200 OK

**Pasos:**

1. El cliente envía el request al **TransactionController.updateCategory(transactionId, UpdateTransactionCategoryRequest)**.  
2. El Controller construye `UpdateTransactionCategoryCommand(transactionId, categoryId)` y llama a **UpdateTransactionCategoryUseCase.execute(command)**, implementado por **UpdateTransactionCategoryService**.  
3. El Service llama a **TransactionRepositoryPort.findById(transactionId)** — BD: `SELECT * FROM transactions WHERE id = ?`. Si no existe, lanza `RuntimeException("Transacción no encontrada")`.  
4. El Service llama a **CategoryRepositoryPort.findById(categoryId)** — BD: `SELECT * FROM categories WHERE id = ?`. Si no existe, lanza `RuntimeException("Categoría no encontrada")`.  
5. El Service asigna `transaction.setCategoryId(newCategoryId)`.  
6. El Service llama a **TransactionRepositoryPort.save(transaction)** — BD: `UPDATE transactions SET category_id = ? WHERE id = ?`.  
7. El Controller retorna `ResponseEntity<Transaction>(200 OK)`.

---

#### 5.8 Eliminar Transacción

**Endpoint:** `DELETE /api/v1/transactions/{transactionId}?userId=` **Respuesta exitosa:** 204 No Content

**Pasos:**

1. El cliente envía el request al **TransactionController.deleteTransaction(transactionId, userId)**.  
2. El Controller construye `DeleteTransactionCommand(transactionId, userId)` y llama a **DeleteTransactionUseCase.deleteTransaction(command)**, implementado por **DeleteTransactionService**.  
3. El Service llama a **TransactionRepositoryPort.findById(transactionId)** — BD: `SELECT * FROM transactions WHERE id = ?`. Si no existe, lanza `RuntimeException("Transacción no encontrada")`.  
4. Si `transaction.userId != command.userId`, lanza `RuntimeException("No autorizado para eliminar esta transacción")`.  
5. Si `LocalDateTime.now() > transaction.createdAt + 48 horas`, lanza `RuntimeException("Ventana de eliminación de 48h expirada")`.  
6. El Service llama a **TransactionRepositoryPort.delete(transactionId)**, delegando a **TransactionPersistenceAdapter**:  
   - Ejecuta **JpaTransactionRepository.deleteById(transactionId)**.  
   - BD: `DELETE FROM transactions WHERE id = ?`.  
7. El Controller retorna `ResponseEntity(204 No Content)`.

---

#### 5.9 Crear Presupuesto

**Endpoint:** `POST /api/v1/budgets` **Body:** `{ userId, month, totalIncome, expenseLimit }` **Respuesta exitosa:** 201 Created

**Pasos:**

1. El cliente envía el request al **BudgetController.createBudget(CreateBudgetRequest)**.  
2. Spring valida las anotaciones Bean Validation (`@NotNull`, `@Positive` en amounts).  
3. El Controller construye `CreateBudgetCommand` y llama a **CreateBudgetUseCase.createBudget(command)**, implementado por **CreateBudgetService**.  
4. El Service llama a **UserRepositoryPort.existsById(userId)** — BD: `SELECT EXISTS(SELECT 1 FROM users WHERE id = ?)`. Si es false, lanza `RuntimeException("Usuario no encontrado")`.  
5. El Service llama a **BudgetRepositoryPort.findByUserIdAndMonth(userId, month)** — BD: `SELECT * FROM budgets WHERE user_id = ? AND month = ?`. Si ya existe, lanza `RuntimeException("Ya existe un presupuesto para este mes")`.  
6. El Service normaliza `month` al primer día del mes.  
7. El Service construye `Budget(id = UUID.randomUUID(), userId, month, totalIncome, expenseLimit)`.  
8. El Service llama a **BudgetRepositoryPort.save(budget)**, delegando a **BudgetPersistenceAdapter**:  
   - Convierte a `BudgetEntity` con **BudgetMapper.toEntity(budget)**. `@PrePersist` asigna `createdAt`.  
   - BD: `INSERT INTO budgets`.  
   - Convierte de vuelta con **BudgetMapper.toDomain(entity)**.  
9. El Controller mapea `Budget` a `BudgetResponse` y retorna `ResponseEntity<BudgetResponse>(201 Created)`.

---

#### 5.10 Listar Presupuestos de Usuario

**Endpoint:** `GET /api/v1/budgets/{userId}` **Respuesta exitosa:** 200 OK

**Pasos:**

1. El cliente envía el request al **BudgetController.getBudgetsByUser(userId)**.  
2. El Controller llama a **ListBudgetsUseCase.getBudgetsByUserId(userId)**, implementado por **ListBudgetsService**.  
3. El Service llama a **BudgetRepositoryPort.findByUserId(userId)**, delegando a **BudgetPersistenceAdapter**:  
   - BD: `SELECT * FROM budgets WHERE user_id = ?`.  
   - Cada entidad se convierte con **BudgetMapper.toDomain(entity)**.  
4. El Controller mapea cada `Budget` a `BudgetResponse` y retorna `ResponseEntity<List<BudgetResponse>>(200 OK)`.

---

#### 5.11 Actualizar Presupuesto

**Endpoint:** `PUT /api/v1/budgets/{budgetId}?userId=` **Body:** `{ newTotalIncome, newLimit }` **Respuesta exitosa:** 200 OK

**Pasos:**

1. El cliente envía el request al **BudgetController.updateBudget(budgetId, userId, UpdateBudgetRequest)**.  
2. El Controller construye `UpdateBudgetCommand` y llama a **UpdateBudgetUseCase.updateBudget(command)**, implementado por **UpdateBudgetService**.  
3. El Service llama a **BudgetRepositoryPort.findById(budgetId)** — BD: `SELECT * FROM budgets WHERE id = ?`. Si no existe, lanza `RuntimeException("Presupuesto no encontrado")`. Si `budget.userId != command.userId`, lanza `RuntimeException("No autorizado")`.  
4. Si `budget.month` es anterior al mes actual, lanza `RuntimeException("No se puede modificar un mes pasado")`.  
5. El Service llama a **BudgetAllocationRepositoryPort.sumAmountByBudgetId(budgetId)**, delegando a **BudgetAllocationPersistenceAdapter**:  
   - BD (query nativa): `SELECT SUM(amount) FROM budget_allocations WHERE budget_id = ?`. Retorna `BigDecimal totalAllocated`.  
6. Si `newLimit < totalAllocated`, lanza `RuntimeException("El nuevo límite es menor que el monto ya asignado en categorías")`.  
7. El Service asigna `budget.setTotalIncome(newTotalIncome)` y `budget.setExpenseLimit(newLimit)`.  
8. El Service llama a **BudgetRepositoryPort.save(budget)** — BD: `UPDATE budgets SET total_income = ?, expense_limit = ? WHERE id = ?`.  
9. El Controller mapea `Budget` a `BudgetResponse` y retorna `ResponseEntity<BudgetResponse>(200 OK)`.

---

#### 5.12 Resumen de Presupuesto

**Endpoint:** `GET /api/v1/budgets/{userId}/summary?month=` **Respuesta exitosa:** 200 OK

**Pasos:**

1. El cliente envía el request al **BudgetController.getBudgetSummary(userId, month)**.  
2. El Controller llama a **GetBudgetSummaryUseCase.getSummary(userId, month)**, implementado por **GetBudgetSummaryService**.  
3. El Service llama a **BudgetRepositoryPort.findByUserIdAndMonth(userId, month)** — BD: `SELECT * FROM budgets WHERE user_id = ? AND month = ?`. Si no existe, lanza `RuntimeException("No existe presupuesto para ese mes")`.  
4. El Service llama a **ActualExpensePort.sumActualExpensesByUserAndMonth(userId, month)**, delegando a **ActualExpenseAdapter**:  
   - El adapter usa `EntityManager` para ejecutar query SQL nativa:  
       
     SELECT SUM(t.amount)  
       
     FROM transactions t  
       
     JOIN categories c ON t.category\_id \= c.id  
       
     WHERE t.user\_id \= :userId  
       
       AND c.type \= 'EXPENSE'  
       
       AND t.transaction\_date \>= :start  
       
       AND t.transaction\_date \< :end  
       
   - Retorna `BigDecimal totalSpent`.  
5. El Service calcula:  
   - `remainingBalance = budget.expenseLimit - totalSpent`  
   - `isExceeded = remainingBalance < 0`  
6. El Service construye `BudgetSummary(budgetId, totalIncome, expenseLimit, totalSpent, remainingBalance, isExceeded)`.  
7. El Controller mapea a `BudgetSummaryResponse` y retorna `ResponseEntity<BudgetSummaryResponse>(200 OK)`.

---

#### 5.13 Progreso de Presupuesto por Categoría

**Endpoint:** `GET /api/v1/budgets/{userId}/progress?month=` **Respuesta exitosa:** 200 OK

**Pasos:**

1. El cliente envía el request al **BudgetController.getBudgetProgress(userId, month)**.  
2. El Controller llama a **GetBudgetProgressUseCase.getProgress(userId, month)**, implementado por **GetBudgetProgressService**.  
3. El Service llama a **BudgetRepositoryPort.findByUserIdAndMonth(userId, month)** — BD: `SELECT * FROM budgets WHERE user_id = ? AND month = ?`.  
4. El Service llama a **GetBudgetSummaryUseCase.getSummary(userId, month)** — sigue el mismo flujo que la secuencia 5.12. Retorna el `BudgetSummary` global.  
5. El Service llama a **BudgetAllocationRepositoryPort.findByBudgetId(budgetId)**, delegando a **BudgetAllocationPersistenceAdapter** — BD: `SELECT * FROM budget_allocations WHERE budget_id = ?`. Retorna `List<BudgetAllocation>`.  
6. El Service llama a **ActualExpensePort.getExpensesByCategory(userId, month)**, delegando a **ActualExpenseAdapter**:  
   - Ejecuta query SQL nativa:  
       
     SELECT t.category\_id, SUM(t.amount)  
       
     FROM transactions t  
       
     JOIN categories c ON t.category\_id \= c.id  
       
     WHERE t.user\_id \= :userId  
       
       AND c.type \= 'EXPENSE'  
       
       AND t.transaction\_date \>= :start  
       
       AND t.transaction\_date \< :end  
       
     GROUP BY t.category\_id  
       
   - Retorna `Map<UUID, BigDecimal> gastosPorCategoria`.  
7. El Service itera sobre cada `BudgetAllocation` y calcula:  
   - `spentAmount = gastosPorCategoria.getOrDefault(allocation.categoryId, 0)`  
   - `remainingAmount = allocation.amount - spentAmount`  
   - `progressPercentage = (spentAmount / allocation.amount) * 100`  
   - Construye `CategoryProgress(categoryId, categoryName, allocatedAmount, spentAmount, remainingAmount, progressPercentage)`.  
8. El Service construye `BudgetProgressReport(globalSummary, List<CategoryProgress>)`.  
9. El Controller mapea a `BudgetProgressResponse` y retorna `ResponseEntity<BudgetProgressResponse>(200 OK)`.

---

#### 5.14 Eliminar Presupuesto

**Endpoint:** `DELETE /api/v1/budgets/{id}?userId=` **Respuesta exitosa:** 200 OK

**Pasos:**

1. El cliente envía el request al **BudgetController.deleteBudget(id, userId)**.  
2. El Controller construye `DeleteBudgetCommand(budgetId, userId)` y llama a **DeleteBudgetUseCase.deleteBudget(command)**, implementado por **DeleteBudgetService**.  
3. El Service llama a **BudgetRepositoryPort.findById(budgetId)** — BD: `SELECT * FROM budgets WHERE id = ?`. Si no existe, lanza `RuntimeException("Presupuesto no encontrado")`. Si `budget.userId != command.userId`, lanza `RuntimeException("No autorizado")`.  
4. El Service llama a **BudgetRepositoryPort.deleteById(budgetId)** — BD: `DELETE FROM budgets WHERE id = ?`.  
5. El Controller retorna `ResponseEntity<String>("Presupuesto eliminado", 200 OK)`.

---

#### 5.15 Crear Asignación de Presupuesto

**Endpoint:** `POST /api/v1/budgets/{budgetId}/allocations` **Body:** `{ userId, categoryId, amount }` **Respuesta exitosa:** 201 Created

**Pasos:**

1. El cliente envía el request al **BudgetAllocationController.createAllocation(budgetId, CreateBudgetAllocationRequest)**.  
2. El Controller construye `CreateBudgetAllocationCommand` y llama a **CreateBudgetAllocationUseCase.createAllocation(command)**, implementado por **CreateBudgetAllocationService**.  
3. El Service llama a **BudgetRepositoryPort.findById(budgetId)** — BD: `SELECT * FROM budgets WHERE id = ?`. Si no existe, lanza `RuntimeException("Presupuesto no encontrado")`. Si `budget.userId != command.userId`, lanza `RuntimeException("No autorizado")`.  
4. El Service llama a **CategoryRepositoryPort.findById(categoryId)** — BD: `SELECT * FROM categories WHERE id = ?`. Si no existe, lanza `RuntimeException("Categoría no encontrada")`. Si `category.type != EXPENSE`, lanza `RuntimeException("Solo se permiten categorías de tipo EXPENSE")`.  
5. El Service llama a **BudgetAllocationRepositoryPort.findByBudgetIdAndCategoryId(budgetId, categoryId)** — BD: `SELECT * FROM budget_allocations WHERE budget_id = ? AND category_id = ?`. Si ya existe, lanza `RuntimeException("Esta categoría ya tiene una asignación en este presupuesto")`.  
6. El Service llama a **BudgetAllocationRepositoryPort.sumAmountByBudgetId(budgetId)** — BD: `SELECT SUM(amount) FROM budget_allocations WHERE budget_id = ?`. Retorna `BigDecimal totalAllocated`.  
7. Calcula `disponible = budget.expenseLimit - totalAllocated`. Si `command.amount > disponible`, lanza `RuntimeException("El monto excede el presupuesto disponible")`.  
8. El Service construye `BudgetAllocation(id = UUID.randomUUID(), budgetId, categoryId, amount)`.  
9. El Service llama a **BudgetAllocationRepositoryPort.save(allocation)**, delegando a **BudgetAllocationPersistenceAdapter**:  
   - Convierte a `BudgetAllocationEntity` con **BudgetAllocationMapper.toEntity(allocation)**. `@PrePersist` asigna `createdAt`.  
   - BD: `INSERT INTO budget_allocations`.  
   - Convierte de vuelta con **BudgetAllocationMapper.toDomain(entity)**.  
10. El Controller mapea a `BudgetAllocationResponse` y retorna `ResponseEntity<BudgetAllocationResponse>(201 Created)`.

---

#### 5.16 Actualizar Asignación de Presupuesto

**Endpoint:** `PUT /api/v1/budgets/{budgetId}/allocations/{categoryId}` **Body:** `{ userId, newAmount }` **Respuesta exitosa:** 200 OK

**Pasos:**

1. El cliente envía el request al **BudgetAllocationController.updateAllocation(budgetId, categoryId, UpdateBudgetAllocationRequest)**.  
2. El Controller construye `UpdateBudgetAllocationCommand` y llama a **UpdateBudgetAllocationUseCase.updateAllocation(command)**, implementado por **UpdateBudgetAllocationService**.  
3. El Service llama a **BudgetRepositoryPort.findById(budgetId)** — BD: `SELECT * FROM budgets WHERE id = ?`. Si `budget.userId != command.userId`, lanza `RuntimeException("No autorizado")`.  
4. El Service llama a **BudgetAllocationRepositoryPort.findByBudgetIdAndCategoryId(budgetId, categoryId)** — BD: `SELECT * FROM budget_allocations WHERE budget_id = ? AND category_id = ?`. Si no existe, lanza `RuntimeException("Asignación no encontrada")`.  
5. El Service llama a **BudgetAllocationRepositoryPort.sumAmountByBudgetId(budgetId)** — BD: `SELECT SUM(amount) FROM budget_allocations WHERE budget_id = ?`. Retorna `BigDecimal totalAllocated`.  
6. Calcula `disponible = budget.expenseLimit - (totalAllocated - allocation.amount)` (descuenta el valor actual de la asignación para no contabilizarla dos veces). Si `newAmount > disponible`, lanza `RuntimeException("El nuevo monto excede el presupuesto disponible")`.  
7. El Service asigna `allocation.setAmount(newAmount)`.  
8. El Service llama a **BudgetAllocationRepositoryPort.save(allocation)** — BD: `UPDATE budget_allocations SET amount = ? WHERE budget_id = ? AND category_id = ?`.  
9. El Controller mapea a `BudgetAllocationResponse` y retorna `ResponseEntity<BudgetAllocationResponse>(200 OK)`.

---

### 6\. Manejo Global de Errores

Todos los errores son capturados por **GlobalExceptionHandler** (`@RestControllerAdvice`).

| Excepción | Causa | Respuesta HTTP |
| :---- | :---- | :---- |
| MethodArgumentNotValidException | Falla de validación Bean Validation | 400 Bad Request con mapa de errores por campo |
| RuntimeException | Violación de regla de negocio | 400 Bad Request con el mensaje de la excepción |

La respuesta de error tiene la siguiente estructura:

{

  "message": "descripción del error",

  "status": 400,

  "timestamp": "2026-05-13T10:00:00",

  "errors": {

    "campo": "mensaje de validación"

  }

}

El campo `errors` solo aparece en errores de validación. Para `RuntimeException` viene como `null`.

---

### 7\. Configuración de CORS y Seguridad

#### Orígenes permitidos

- [http://localhost:3000](http://localhost:3000)  
- [http://localhost:5173](http://localhost:5173)  
- [https://finanzas-personales-front-one.vercel.app](https://finanzas-personales-front-one.vercel.app)

#### Métodos HTTP permitidos

GET, POST, PUT, DELETE, OPTIONS, PATCH

#### Otras configuraciones

| Parámetro | Valor |
| :---- | :---- |
| Headers permitidos | Todos (`*`) |
| Credentials | true |
| CSRF | Deshabilitado |
| Autenticación activa | No (permitAll — pendiente de implementar) |
| Patrón de endpoints | /api/v1/\*\* |
| Codificación de contraseñas | BCrypt (via BCryptPasswordEncoderAdapter) |

---

### 8\. Resumen de Endpoints

| \# | Método | Ruta | Descripción | Status exitoso |
| :---- | :---- | :---- | :---- | :---- |
| 1 | POST | /api/v1/auth/register | Registrar usuario | 201 |
| 2 | GET | /api/v1/auth/users | Consultar usuarios con filtros | 200 |
| 3 | GET | /api/v1/categories | Listar categorías globales con filtros | 200 |
| 4 | POST | /api/v1/transactions/income | Registrar transacción de ingreso | 201 |
| 5 | POST | /api/v1/transactions/expense | Registrar transacción de gasto | 201 |
| 6 | GET | /api/v1/transactions/history/{userId} | Historial con paginación y filtro de tipo | 200 |
| 7 | PATCH | /api/v1/transactions/{id}/category | Cambiar categoría de una transacción | 200 |
| 8 | DELETE | /api/v1/transactions/{id} | Eliminar transacción (ventana de 48h) | 204 |
| 9 | POST | /api/v1/budgets | Crear presupuesto mensual | 201 |
| 10 | GET | /api/v1/budgets/{userId} | Listar presupuestos de un usuario | 200 |
| 11 | PUT | /api/v1/budgets/{id} | Actualizar income y límite de gasto | 200 |
| 12 | GET | /api/v1/budgets/{userId}/summary | Resumen financiero del mes | 200 |
| 13 | GET | /api/v1/budgets/{userId}/progress | Progreso detallado por categoría | 200 |
| 14 | DELETE | /api/v1/budgets/{id} | Eliminar presupuesto | 200 |
| 15 | POST | /api/v1/budgets/{budgetId}/allocations | Crear asignación de categoría | 201 |
| 16 | PUT | /api/v1/budgets/{budgetId}/allocations/{categoryId} | Actualizar monto de asignación | 200 |




# 5. Responsabilidades e Interacciones

## 5.2 Análisis GRASP


### Introducción

GRASP (General Responsibility Assignment Software Patterns) es un conjunto de nueve principios que guían la asignación de responsabilidades a clases y objetos en el diseño orientado a objetos. Este documento analiza cómo cada principio se aplica de forma concreta en el proyecto, identificando las clases involucradas y el razonamiento detrás de cada decisión de diseño.

Los nueve principios son:

1. Experto en Información (Information Expert)  
2. Creador (Creator)  
3. Controlador (Controller)  
4. Bajo Acoplamiento (Low Coupling)  
5. Alta Cohesión (High Cohesion)  
6. Polimorfismo (Polymorphism)  
7. Fabricación Pura (Pure Fabrication)  
8. Indirección (Indirection)  
9. Variaciones Protegidas (Protected Variations)

---

### 1\. Experto en Información (Information Expert)

#### Definición

Asignar una responsabilidad a la clase que tiene la información necesaria para cumplirla.

#### Aplicación en el proyecto

**Validación de presupuesto disponible — CreateBudgetAllocationService**

`CreateBudgetAllocationService` es el experto para validar si una nueva asignación cabe dentro del presupuesto. Para tomar esa decisión necesita el presupuesto (via `BudgetRepositoryPort`) y el total ya asignado (via `BudgetAllocationRepositoryPort`). Ninguna otra clase tiene acceso simultáneo a ambas fuentes de información, por lo que la responsabilidad recae aquí.

| Información requerida | Fuente |
| :---- | :---- |
| expenseLimit del presupuesto | BudgetRepositoryPort |
| Suma de asignaciones existentes | BudgetAllocationRepositoryPort.sumAmountByBudgetId() |
| Tipo de categoría | CategoryRepositoryPort |

**Validación de la ventana de 48 horas — DeleteTransactionService**

`DeleteTransactionService` es el experto para decidir si una transacción puede eliminarse. Es quien tiene acceso al campo `createdAt` de la transacción (via `TransactionRepositoryPort`), que es la única información necesaria para calcular si la ventana de 48 horas ya venció.

**Cálculo del resumen financiero — GetBudgetSummaryService**

`GetBudgetSummaryService` es el experto para calcular `totalSpent`, `remainingBalance` e `isExceeded`. Reúne el presupuesto (via `BudgetRepositoryPort`) y los gastos reales del mes (via `ActualExpensePort`), y con esa información produce el `BudgetSummary`. Ningún otro componente tiene acceso a ambas fuentes al mismo tiempo.

**Cálculo del progreso por categoría — GetBudgetProgressService**

`GetBudgetProgressService` es el experto para producir un `BudgetProgressReport`. Combina tres fuentes de información que ninguna otra clase posee al mismo tiempo:

| Información | Fuente |
| :---- | :---- |
| Resumen global del presupuesto | GetBudgetSummaryService |
| Asignaciones por categoría | BudgetAllocationRepositoryPort |
| Gastos reales agrupados por categoría | ActualExpensePort.getExpensesByCategory() |

Con esas tres fuentes calcula para cada categoría: `spentAmount`, `remainingAmount` y `progressPercentage`.

---

### 2\. Creador (Creator)

#### Definición

Asignar la responsabilidad de crear una instancia de una clase A a la clase B cuando: B contiene o agrega A, B registra A, B usa estrechamente A, o B tiene los datos de inicialización de A.

#### Aplicación en el proyecto

**Los Controllers crean Commands a partir de DTOs**

Los controladores son responsables de construir los objetos de comando (Command) porque son quienes reciben los DTOs del cliente y tienen todos los datos de inicialización. El Command es el que viaja hacia el interior de la aplicación.

| Controller | Command que crea |
| :---- | :---- |
| TransactionController | RegisterIncomeCommand, RegisterExpenseCommand, DeleteTransactionCommand, UpdateTransactionCategoryCommand |
| BudgetController | CreateBudgetCommand, UpdateBudgetCommand, DeleteBudgetCommand |
| BudgetAllocationController | CreateBudgetAllocationCommand, UpdateBudgetAllocationCommand |

**Los Services crean objetos de dominio**

Los servicios crean las entidades de dominio porque son quienes tienen los datos validados y listos para construir el objeto completo.

| Service | Objeto de dominio que crea |
| :---- | :---- |
| RegisterUserService | User (con UUID generado y contraseña hasheada) |
| RegisterIncomeService | Transaction (tipo INCOME) |
| RegisterExpenseService | Transaction (tipo EXPENSE) |
| CreateBudgetService | Budget (con month normalizado al día 1\) |
| CreateBudgetAllocationService | BudgetAllocation |

**Las Entities crean su timestamp via @PrePersist**

`TransactionEntity`, `BudgetEntity` y `BudgetAllocationEntity` son responsables de asignar su propio `createdAt` en el momento de persistirse. Es una creación de dato que solo tiene sentido cuando la entidad se va a guardar por primera vez.

---

### 3\. Controlador (Controller)

#### Definición

Asignar la responsabilidad de recibir y coordinar un evento del sistema a una clase que represente el sistema global, un caso de uso, o una sesión.

#### Aplicación en el proyecto

El proyecto aplica el patrón Controller en dos niveles distintos.

**Nivel de entrada HTTP — Spring MVC Controllers**

Cada módulo tiene uno o más controladores que reciben los eventos del sistema (requests HTTP) y los delegan a los casos de uso. Los controladores no contienen lógica de negocio: validan el formato del request, construyen el comando, invocan el use case y transforman la respuesta.

| Controller | Ruta base | Use cases que coordina |
| :---- | :---- | :---- |
| UserController | /api/v1/auth | RegisterUserUseCase, FindUserUseCase |
| CategoryController | /api/v1/categories | ListCategoriesUseCase |
| TransactionController | /api/v1/transactions | RegisterIncomeUseCase, RegisterExpenseUseCase, ListTransactionsUseCase, UpdateTransactionCategoryUseCase, DeleteTransactionUseCase |
| BudgetController | /api/v1/budgets | CreateBudgetUseCase, ListBudgetsUseCase, UpdateBudgetUseCase, GetBudgetSummaryUseCase, GetBudgetProgressUseCase, DeleteBudgetUseCase |
| BudgetAllocationController | /api/v1/budgets/{id}/allocations | CreateBudgetAllocationUseCase, UpdateBudgetAllocationUseCase |

**Nivel de caso de uso — Use Case Interfaces**

Las interfaces de caso de uso (`RegisterUserUseCase`, `CreateBudgetUseCase`, etc.) actúan como controladores lógicos del flujo de negocio. Cada una representa un evento específico del sistema y su implementación (el Service) coordina todos los pasos necesarios para completarlo.

**Lo que los Controllers NO hacen**

Los controladores no acceden a repositorios directamente, no ejecutan reglas de negocio, no manipulan objetos de dominio y no conocen la base de datos. Toda esa responsabilidad pertenece a los servicios.

---

### 4\. Bajo Acoplamiento (Low Coupling)

#### Definición

Asignar responsabilidades de forma que el acoplamiento entre clases sea mínimo. Una clase con bajo acoplamiento no depende de muchas otras clases concretas, lo que facilita el cambio y la reutilización.

#### Aplicación en el proyecto

**Los Services dependen de interfaces (ports), no de implementaciones concretas**

Ningún servicio importa una clase de la capa de infraestructura. Todos dependen de las interfaces definidas en `application/port/out/`. Esto permite cambiar la base de datos, el ORM o el motor de búsqueda sin modificar un solo servicio.

RegisterUserService

    depende de: UserRepositoryPort (interfaz)

    depende de: PasswordEncoderPort (interfaz)

    NO conoce: UserPersistenceAdapter

    NO conoce: JpaUserRepository

    NO conoce: BCryptPasswordEncoderAdapter

**Los Controllers dependen de interfaces (use cases), no de services**

`BudgetController` declara dependencias sobre `CreateBudgetUseCase`, `ListBudgetsUseCase`, etc. No importa `CreateBudgetService`. Spring inyecta la implementación concreta en tiempo de ejecución.

**Los módulos se comunican a través de ports compartidos**

Cuando el módulo `transaction` necesita validar un usuario, no importa nada del paquete `identity.infrastructure`. Usa `UserRepositoryPort`, que es una interfaz del paquete `identity.application`. La dependencia cruzada queda en el nivel de abstracción, no en el de implementación.

| Service (módulo) | Port que usa (módulo origen) |
| :---- | :---- |
| RegisterIncomeService (transaction) | UserRepositoryPort (identity) |
| RegisterIncomeService (transaction) | CategoryRepositoryPort (classification) |
| CreateBudgetAllocationService (budgeting) | CategoryRepositoryPort (classification) |
| CreateBudgetAllocationService (budgeting) | UserRepositoryPort (identity) — vía BudgetRepositoryPort |

**Los modelos de dominio no conocen JPA**

Las clases `User`, `Category`, `Transaction`, `Budget` y `BudgetAllocation` no tienen ninguna anotación de JPA ni de Spring. Su acoplamiento con el framework es cero. Esto permite que el dominio evolucione de forma independiente a la tecnología de persistencia.

---

### 5\. Alta Cohesión (High Cohesion)

#### Definición

Asignar responsabilidades de forma que una clase tenga un conjunto relacionado y enfocado de responsabilidades. Una clase con alta cohesión hace pocas cosas, pero las hace bien y de forma relacionada entre sí.

#### Aplicación en el proyecto

**Un service, un caso de uso**

Cada servicio implementa exactamente un caso de uso. No existe un servicio genérico de transacciones que haga todo; en cambio, hay cinco servicios separados, cada uno con una responsabilidad única y acotada.

| Service | Única responsabilidad |
| :---- | :---- |
| RegisterIncomeService | Registrar una transacción de tipo INCOME |
| RegisterExpenseService | Registrar una transacción de tipo EXPENSE |
| ListTransactionsService | Consultar historial con filtros y paginación |
| UpdateTransactionCategoryService | Cambiar la categoría de una transacción existente |
| DeleteTransactionService | Eliminar una transacción respetando la ventana de 48h |

El mismo patrón se repite en el módulo `budgeting` con ocho servicios distintos.

**ActualExpenseAdapter tiene una sola razón de existir**

`ActualExpenseAdapter` implementa `ActualExpensePort` y su único propósito es ejecutar queries de agregación sobre transacciones de tipo gasto. No persiste, no busca entidades individuales, no valida reglas de negocio. Solo calcula totales de gasto.

**Los módulos agrupan conceptos cohesivos**

Cada módulo agrupa exactamente los componentes necesarios para su dominio funcional y nada más.

| Módulo | Agrupa |
| :---- | :---- |
| identity | Todo lo relacionado con usuarios: registro, consulta, seguridad de contraseña |
| classification | Todo lo relacionado con categorías: definición, listado, tipo |
| transaction | Todo lo relacionado con movimientos financieros: ingreso, gasto, historial, eliminación |
| budgeting | Todo lo relacionado con planificación: presupuestos, asignaciones, resúmenes, progreso |

**GlobalExceptionHandler tiene una sola razón de existir**

`GlobalExceptionHandler` es cohesivo porque su única responsabilidad es interceptar excepciones y transformarlas en respuestas HTTP con el formato de `ErrorResponse`. No tiene lógica de negocio ni accede a datos.

---

### 6\. Polimorfismo (Polymorphism)

#### Definición

Cuando el comportamiento varía según el tipo, asignar la responsabilidad a las clases cuyo tipo varía, usando operaciones polimórficas (interfaces, herencia) en lugar de condicionales explícitos.

#### Aplicación en el proyecto

**Las interfaces de port/in permiten intercambiar implementaciones**

Todos los use cases están definidos como interfaces. Spring inyecta la implementación correcta sin que el caller conozca la clase concreta. Si en el futuro se requiere una segunda implementación de `RegisterUserUseCase` (por ejemplo, con lógica de auditoría adicional), el Controller no cambia.

| Interfaz (port/in) | Implementación activa |
| :---- | :---- |
| RegisterUserUseCase | RegisterUserService |
| CreateBudgetUseCase | CreateBudgetService |
| GetBudgetSummaryUseCase | GetBudgetSummaryService |
| DeleteTransactionUseCase | DeleteTransactionService |

**Los ports/out permiten intercambiar la infraestructura**

`UserRepositoryPort`, `CategoryRepositoryPort`, `TransactionRepositoryPort`, `BudgetRepositoryPort`, `BudgetAllocationRepositoryPort` y `ActualExpensePort` son interfaces. Sus implementaciones actuales usan JPA, pero podrían ser reemplazadas por implementaciones con MongoDB, Redis o servicios externos sin modificar un solo service.

| Interfaz (port/out) | Implementación actual |
| :---- | :---- |
| UserRepositoryPort | UserPersistenceAdapter (JPA) |
| CategoryRepositoryPort | CategoryPersistenceAdapter (JPA) |
| TransactionRepositoryPort | TransactionPersistenceAdapter (JPA) |
| BudgetRepositoryPort | BudgetPersistenceAdapter (JPA) |
| BudgetAllocationRepositoryPort | BudgetAllocationPersistenceAdapter (JPA) |
| ActualExpensePort | ActualExpenseAdapter (SQL nativo via EntityManager) |
| PasswordEncoderPort | BCryptPasswordEncoderAdapter |

**CategoryType como variación de tipo explícita**

El enum `CategoryType` (INCOME, EXPENSE) encapsula la variación de tipo de categoría. En lugar de usar strings mágicos o condicionales dispersos, los servicios preguntan `category.getType() == CategoryType.INCOME` de forma segura en tiempo de compilación.

- `RegisterIncomeService` exige `CategoryType.INCOME`  
- `RegisterExpenseService` exige `CategoryType.EXPENSE`  
- `CreateBudgetAllocationService` exige `CategoryType.EXPENSE`

---

### 7\. Fabricación Pura (Pure Fabrication)

#### Definición

Asignar un conjunto de responsabilidades a una clase artificial que no representa un concepto del dominio del problema, con el fin de lograr bajo acoplamiento y alta cohesión. Es una "invención" del diseñador para encapsular un comportamiento técnico que no pertenece a ningún objeto de dominio.

#### Aplicación en el proyecto

**Los Mappers (UserMapper, BudgetMapper, etc.)**

`UserMapper`, `CategoryMapper`, `TransactionMapper`, `BudgetMapper` y `BudgetAllocationMapper` no representan ningún concepto del negocio (un mapeador no existe en el mundo de las finanzas personales). Son fabricaciones puras creadas para aislar la conversión entre objetos de dominio y entidades JPA, evitando que los servicios dependan de la infraestructura o que las entidades contengan lógica de dominio.

**ActualExpenseAdapter**

`ActualExpenseAdapter` no representa ningún concepto del dominio. No hay un "adaptador de gastos reales" en el mundo real. Es una fabricación pura que encapsula la complejidad de las queries SQL nativas de agregación (`SUM`, `GROUP BY`) que calculan los gastos a partir de las transacciones. Su existencia permite que los servicios de presupuesto soliciten totales de gasto a través de la interfaz `ActualExpensePort` sin saber nada de SQL.

**GlobalExceptionHandler**

El manejo centralizado de excepciones no es un concepto del dominio financiero. `GlobalExceptionHandler` es una fabricación pura de la capa de infraestructura que intercepta todas las excepciones y las transforma en respuestas HTTP con formato uniforme (`ErrorResponse`). Su existencia evita que cada Controller tenga que manejar errores de forma repetida.

**Los DTOs de Request y Response**

Clases como `CreateBudgetRequest`, `BudgetResponse`, `BudgetProgressResponse` y `TransactionResponse` no existen en el dominio; son fabricaciones puras de la capa de presentación. Permiten que el contrato HTTP evolucione de forma independiente a los modelos de dominio, y que los Controllers no expongan directamente las clases internas del sistema.

---

### 8\. Indirección (Indirection)

#### Definición

Asignar la responsabilidad de mediar entre dos componentes a un objeto intermedio, para evitar el acoplamiento directo entre ellos. La indirección es el mecanismo que hace posible el bajo acoplamiento.

#### Aplicación en el proyecto

**Los ports/out como capa de indirección entre servicios e infraestructura**

Los servicios nunca llaman directamente a los repositorios JPA. El port actúa como intermediario: el servicio solo conoce la interfaz, y el adapter es quien traduce esa llamada a la tecnología concreta.

RegisterUserService  \-\>  UserRepositoryPort  \-\>  UserPersistenceAdapter  \-\>  JpaUserRepository  \-\>  DB

Si mañana se cambia la base de datos de PostgreSQL a MongoDB, solo cambia `UserPersistenceAdapter`. `RegisterUserService` no se toca.

**ActualExpensePort como indirección para queries nativas**

Los servicios de presupuesto (`GetBudgetSummaryService`, `GetBudgetProgressService`) necesitan calcular gastos reales a partir de transacciones. En lugar de consultar directamente `JpaTransactionRepository` y mezclar responsabilidades entre módulos, se usa `ActualExpensePort` como intermediario. Este port oculta completamente el SQL nativo y el `EntityManager` detrás de una interfaz limpia.

GetBudgetSummaryService  \-\>  ActualExpensePort  \-\>  ActualExpenseAdapter  \-\>  EntityManager (SQL nativo)

**PasswordEncoderPort como indirección para la seguridad**

`RegisterUserService` necesita hashear contraseñas pero no debe depender de BCrypt directamente. `PasswordEncoderPort` actúa como intermediario, permitiendo que el algoritmo de hashing cambie sin modificar el servicio.

RegisterUserService  \-\>  PasswordEncoderPort  \-\>  BCryptPasswordEncoderAdapter  \-\>  BCryptPasswordEncoder

**Los Use Case Interfaces como indirección entre Controllers y Services**

Los Controllers no instancian ni referencian directamente los servicios. Dependen de la interfaz del caso de uso, y Spring resuelve la implementación concreta en tiempo de ejecución. Esto permite que un Controller coexista con múltiples implementaciones del mismo caso de uso sin saberlo.

BudgetController  \-\>  CreateBudgetUseCase (interfaz)  \-\>  CreateBudgetService (inyectado por Spring)

---

### 9\. Variaciones Protegidas (Protected Variations)

#### Definición

Identificar los puntos de variación o inestabilidad previstos en el sistema y asignar responsabilidades de forma que rodeen esos puntos con una interfaz estable. Los cambios en la parte variable no afectan a los componentes que dependen de la interfaz estable.

#### Aplicación en el proyecto

**Los modelos de dominio están protegidos de los cambios de JPA**

Los puntos de variación más probables en un proyecto Spring son los cambios al esquema de base de datos: se renombran columnas, se agregan campos, se cambia el ORM. El proyecto protege el dominio de esas variaciones separando los modelos de dominio (`User`, `Budget`, `Transaction`, etc.) de las entidades JPA (`UserEntity`, `BudgetEntity`, `TransactionEntity`, etc.). Un cambio en la columna `first_name` de la tabla `users` solo afecta a `UserEntity` y `UserMapper`. `User`, `RegisterUserService` y `UserController` no se modifican.

| Punto de variación | Componentes protegidos | Componentes que absorben el cambio |
| :---- | :---- | :---- |
| Cambio en el esquema de la BD | Modelos de dominio, Services, Controllers | Entities JPA, Mappers, Adapters |
| Cambio en el algoritmo de hashing | RegisterUserService | BCryptPasswordEncoderAdapter |
| Cambio en la tecnología de persistencia | Todos los Services | PersistenceAdapters, JpaRepositories |
| Cambio en el formato de la respuesta HTTP | Modelos de dominio | DTOs de Response, Controllers |
| Cambio en las reglas de agregación SQL | GetBudgetSummaryService, GetBudgetProgressService | ActualExpenseAdapter |

**CategoryType protege el sistema de tipos inválidos**

El uso del enum `CategoryType` en lugar de strings libres protege a todos los componentes que validan el tipo de categoría. Si se agrega un nuevo tipo (por ejemplo, `SAVINGS`), el compilador marcará todos los puntos del código que necesitan actualizarse. Sin el enum, esa validación sería frágil y dependiente de comparaciones de strings.

**Los ports/out protegen los servicios de cambios de infraestructura**

Cada port es un punto de estabilidad alrededor de un punto de variación esperado (la infraestructura). Los servicios dependen del punto estable (la interfaz), no del punto variable (la implementación). Esta es la materialización directa del principio de Variaciones Protegidas en el proyecto.

**GlobalExceptionHandler protege a los Controllers del manejo de errores**

El manejo de excepciones es un punto de variación: los tipos de error pueden cambiar, el formato de la respuesta puede variar. `GlobalExceptionHandler` centraliza esa variación. Si se cambia el formato de `ErrorResponse`, solo se modifica el handler; ningún Controller se ve afectado.

**SecurityConfig y CorsConfig protegen la aplicación de cambios en políticas de acceso**

Las reglas de CORS y seguridad están aisladas en clases de configuración. Si los orígenes permitidos cambian o se activa autenticación JWT, solo se modifican `SecurityConfig` y `CorsConfig`. Ningún Controller, Service ni Adapter necesita cambiar.

---

### Resumen General

| Principio GRASP | Clases principales donde aplica | Impacto en el diseño |
| :---- | :---- | :---- |
| Experto en Información | GetBudgetSummaryService, GetBudgetProgressService, CreateBudgetAllocationService, DeleteTransactionService | Cada cálculo o validación compleja está en la clase que tiene todos los datos necesarios |
| Creador | Controllers (crean Commands), Services (crean objetos de dominio), Entities (crean timestamps) | La creación de objetos siempre ocurre donde existe la información de inicialización |
| Controlador | UserController, TransactionController, BudgetController, BudgetAllocationController, CategoryController | Los controllers coordinan sin ejecutar lógica de negocio |
| Bajo Acoplamiento | Todos los Services y Controllers | Dependencias siempre sobre interfaces, nunca sobre implementaciones concretas |
| Alta Cohesión | Separación en un service por caso de uso, modularización por dominio | Cada clase tiene una razón de cambio única y bien delimitada |
| Polimorfismo | Use case interfaces, port/out interfaces, CategoryType enum | El comportamiento varía por tipo sin condicionales explícitos en el caller |
| Fabricación Pura | Mappers, ActualExpenseAdapter, GlobalExceptionHandler, DTOs | Comportamiento técnico encapsulado en clases artificiales que no representan el dominio |
| Indirección | Todos los ports/out, PasswordEncoderPort, ActualExpensePort, use case interfaces | Cada acoplamiento problemático tiene un intermediario que lo desacopla |
| Variaciones Protegidas | Separación Domain/Entity, ports/out, CategoryType, GlobalExceptionHandler, SecurityConfig | Los puntos de variación previstos están rodeados por interfaces estables |



## 5.2. Patrones GoF

### Patrón Creacional: Builder

Aplicado en prácticamente todos los modelos de dominio y DTOs. El caso más representativo es Budget, BudgetAllocation, User y sus respectivos DTOs de respuesta, donde Lombok genera el builder con @Builder. El uso más explícito y manual ocurre en los services, como CreateBudgetService y UpdateBudgetService. Con el objetivo de evidenciar lo mencionado, se realiza una comparación entre lo que sería el servicio CreateBudgetService.java sin el patrón (caso de uso pedagógico) y el servicio con la implementación del patrón (Caso real):

**Sin patrón**

```java
// CreateBudgetService.java — sin patrón
public Budget createBudget(CreateBudgetCommand cmd) {
    userRepositoryPort.findById(cmd.userId())
        .orElseThrow(() -> new RuntimeException(
            "Usuario no encontrado"));
    LocalDate first = cmd.month().withDayOfMonth(1);
    budgetRepositoryPort
        .findByUserIdAndMonth(cmd.userId(), first)
        .ifPresent(b -> { throw new RuntimeException(
            "Ya existe un presupuesto"); });
    // Constructor con 5 args: orden importa y es frágil
    Budget budget = new Budget(
        UUID.randomUUID(),
        cmd.userId(),
        first,
        cmd.totalIncome(),
        cmd.expenseLimit()
        // ¿createdAt? ¿en qué posición?
    );
    return budgetRepositoryPort.save(budget);
}
```

 

**Con patrón**

```java
// CreateBudgetService.java — con Builder
public Budget createBudget(CreateBudgetCommand cmd) {
    userRepositoryPort.findById(cmd.userId())
        .orElseThrow(() -> new RuntimeException(
            "Usuario no encontrado"));
    LocalDate first = cmd.month().withDayOfMonth(1);
    budgetRepositoryPort
        .findByUserIdAndMonth(cmd.userId(), first)
        .ifPresent(b -> { throw new RuntimeException(
            "Ya existe un presupuesto"); });
    // Cada campo nombrado explícitamente
    Budget budget = Budget.builder()
        .id(UUID.randomUUID())
        .userId(cmd.userId())
        .month(first)
        .totalIncome(cmd.totalIncome())
        .expenseLimit(cmd.expenseLimit())
        .build();
    return budgetRepositoryPort.save(budget);
}
```

**Análisis**

| Dimensión | Sin patrón | Con Builder |
| ----- | ----- | ----- |
| **Legibilidad** | El orden de los args del constructor es implícito; un cambio en la firma rompe silenciosamente la asignación | Cada campo se nombra en el sitio de construcción; el código es auto-documentado |
| **Evolución** | Agregar un campo requiere actualizar todos los constructores y cada punto de instanciación | Campos nuevos con valor por defecto no rompen los builders existentes |
| **Objetos parciales** | Imposible construir objetos con subconjunto de campos sin proliferar sobrecargas | El builder acumula solo los campos necesarios; el resto queda null o en su default |
| **Inmutabilidad** | El constructor puede requerir setters mutables para completar el objeto | @Builder \+ @Getter sin @Setter produce objetos finales inmutables |

### Patrón Estructural: Adapter

Implementado explícitamente en toda la capa de infraestructura. Los PersistenceAdapter adaptan la interfaz de JPA (mundo de entidades JPA) a la interfaz de puerto de salida que espera el dominio (mundo de modelos de dominio). El ejemplo más claro es UserPersistenceAdapter y BudgetPersistenceAdapter que implementan los puertos UserRepositoryPort y BudgetRepositoryPort respectivamente. Con el objetivo de evidenciar lo mencionado, se realiza una comparación entre lo que sería el servicio RegisterUserService.java sin el patrón (caso de uso pedagógico) y el servicio UserPersistenceAdapter.java con la implementación del patrón (Caso real):

**Sin patrón**

```java
// RegisterUserService.java — sin Adapter
@Service
@RequiredArgsConstructor
public class RegisterUserService {
    // El dominio conoce directamente JPA
    private final JpaUserRepository jpaRepo;
    private final PasswordEncoder encoder;
    
    public UserEntity register(UserEntity entity) {
        if (jpaRepo.existsByEmail(entity.getEmail()))
            throw new RuntimeException("Email ya existe");
        // Cifrado acoplado a BCrypt directamente
        entity.setPassword(
            encoder.encode(entity.getPassword()));
        // El dominio devuelve entidad JPA, no modelo
        return jpaRepo.save(entity);
    }
}
```

 

**Con patrón**

```java
// UserPersistenceAdapter.java — el Adapter
@Component
@RequiredArgsConstructor
public class UserPersistenceAdapter implements UserRepositoryPort {
    private final JpaUserRepository jpaRepo;
    private final UserMapper mapper;
    
    @Override
    public User save(User user) {
        var entity = mapper.toEntity(user);
        var saved  = jpaRepo.save(entity);
        return mapper.toDomain(saved);
    }
    // RegisterUserService sólo ve UserRepositoryPort
    // Nunca toca JPA ni UserEntity directamente
}
```

```java
// RegisterUserService.java — usa el puerto
@Service
@RequiredArgsConstructor
public class RegisterUserService implements RegisterUserUseCase {
    private final UserRepositoryPort repo;
    private final PasswordEncoderPort enc;
    
    public User register(User user) {
        if (repo.existsByEmail(user.getEmail()))
            throw new RuntimeException("Email ya existe");
        user.setPassword(enc.encode(user.getPassword()));
        return repo.save(user);
    }
}
```

**Análisis**

| Dimensión | Sin patrón | Con Adapter |
| ----- | ----- | ----- |
| **Acoplamiento** | El dominio importa clases JPA; cambiar ORM exige reescribir los servicios | El dominio solo conoce la interfaz de puerto; JPA es un detalle de infraestructura sustituible |
| **Testabilidad** | Los tests del servicio necesitan una BD real o un mock muy específico de JPA | Basta un mock del puerto: UserRepositoryPort es una interfaz Java pura |
| **Seguridad de tipos** | El servicio manipula UserEntity (objeto de infraestructura con anotaciones JPA) | El servicio manipula User (objeto de dominio limpio, sin dependencias de framework) |
| **Sustitución** | Migrar de PostgreSQL a MongoDB requiere cambiar los servicios | Basta con implementar un nuevo UserRepositoryPort para MongoDB; los servicios no cambian |

### Patrón de Comportamiento: Template Method

Presente de forma implícita en los servicios de validación de propiedad de presupuesto. Los servicios UpdateBudgetService, DeleteBudgetService, CreateBudgetAllocationService y UpdateBudgetAllocationService repiten exactamente el mismo esqueleto de pasos (buscar presupuesto → validar propiedad → lógica específica → guardar), variando solo el paso intermedio. Este esqueleto compartido no está extraído a una clase base, lo que constituye el "antes" — la oportunidad de aplicar el patrón formalmente.

**Sin patrón**

```java
// UpdateBudgetService.java
public Budget updateBudget(UpdateBudgetCommand cmd) {
    // Paso 1: buscar (duplicado)
    Budget b = repo.findById(cmd.budgetId())
        .orElseThrow(() -> new RuntimeException(
            "Presupuesto no encontrado"));
    // Paso 2: validar propiedad (duplicado)
    if (!b.getUserId().equals(cmd.userId()))
        throw new RuntimeException("Sin permiso");
    // Paso 3: lógica específica de UPDATE
    ...
}
```

```java
// DeleteBudgetService.java — mismos pasos 1 y 2
public void deleteBudget(DeleteBudgetCommand cmd) {
    Budget b = repo.findById(cmd.id())
        .orElseThrow(() -> new RuntimeException(
            "Presupuesto no encontrado"));
    if (!b.getUserId().equals(cmd.userId()))
        throw new RuntimeException("Sin permiso");
    // Paso 3: lógica específica de DELETE
    repo.deleteById(cmd.id());
}
```

 

**Con patrón**

```java
// BudgetOperationTemplate.java — clase abstracta
public abstract class BudgetOperationTemplate<C, R> {
    protected final BudgetRepositoryPort repo;
    
    public final R execute(C command) {
        // Paso 1: invariable — buscar
        Budget budget = findBudget(getBudgetId(command));
        // Paso 2: invariable — validar propiedad
        validateOwnership(budget, getUserId(command));
        // Paso 3: variable — delegar a subclase
        return doExecute(budget, command);
    }
    
    private Budget findBudget(UUID id) {
        return repo.findById(id).orElseThrow(
            () -> new RuntimeException(
                "Presupuesto no encontrado"));
    }
    
    private void validateOwnership(Budget b, UUID uid) {
        if (!b.getUserId().equals(uid))
            throw new RuntimeException("Sin permiso");
    }
    
    protected abstract UUID getBudgetId(C command);
    protected abstract UUID getUserId(C command);
    protected abstract R doExecute(Budget b, C command);
}
```

```java
// DeleteBudgetService.java — solo el paso variable
public class DeleteBudgetService 
    extends BudgetOperationTemplate<DeleteBudgetCommand, Void> {
    
    @Override
    protected UUID getBudgetId(DeleteBudgetCommand c) {
        return c.id();
    }
    
    @Override
    protected UUID getUserId(DeleteBudgetCommand c) {
        return c.userId();
    }
    
    @Override
    protected Void doExecute(Budget b, DeleteBudgetCommand c) {
        repo.deleteById(c.id());
        return null;
    }
}
```

**Análisis**

| Dimensión | Sin patrón | Con Template Method |
| ----- | ----- | ----- |
| **Duplicación** | Los pasos "buscar" y "validar propiedad" están literalmente copiados en 4 services distintos | El esqueleto vive en un solo lugar; una corrección (ej. mensaje de error) se propaga automáticamente |
| **Consistencia** | Cualquier service nuevo puede olvidar el paso de validación de propiedad introduciendo un bug de seguridad | El template impone el orden; una subclase no puede saltarse la validación de propiedad |
| **Extensibilidad** | Agregar un paso nuevo (ej. auditoría) exige modificar cada service por separado | El paso nuevo se agrega una sola vez en el template y todas las subclases lo heredan |
| **Complejidad** | Código plano, más fácil de leer en aislamiento | Introduce jerarquía de clases; requiere que el equipo conozca el patrón para no romper el contrato |

### Cinco patrones GoF a implementar

| Comportamiento 1\. Strategy — validación de transacciones por tipo |
| :---- |
| Hoy RegisterIncomeService y RegisterExpenseService duplican la lógica de validación (usuario existe, categoría existe, tipo correcto) variando solo la comprobación del CategoryType. Strategy permite encapsular cada variante en una clase intercambiable: IncomeValidationStrategy y ExpenseValidationStrategy implementarían la misma interfaz TransactionValidationStrategy. Cuando llegue un tercer tipo de transacción (ej. transferencia), basta con implementar una nueva estrategia sin tocar los services existentes. RegisterIncomeService · RegisterExpenseService |

| Comportamiento 2\. Observer — disparo de notificaciones y recomendaciones IA |
| :---- |
| El flujo MVP requiere que, cuando se registra una transacción o se supera el límite de presupuesto, el sistema notifique al usuario y eventualmente dispare el agente de recomendaciones. Sin Observer, esa lógica se acoplaría directamente a RegisterExpenseService. Con Observer, los listeners BudgetAlertListener y AiRecommendationTrigger se suscriben al evento TransactionRegisteredEvent y actúan de forma desacoplada. Spring ya ofrece ApplicationEventPublisher como infraestructura para esto. RegisterExpenseService · NotificationService (pendiente) · AiRecommendationService (pendiente) |

| Creacional 3\. Factory Method — creación de transacciones por tipo |
| :---- |
| TransactionController recibe dos endpoints distintos (/income y /expense) que construyen un objeto Transaction con los mismos campos pero con semántica diferente. Un TransactionFactory con métodos createIncome(command) y createExpense(command) centraliza la construcción, garantiza que el CategoryType correcto esté siempre asignado, y evita que la lógica de instanciación se disperse entre controller y service. Si en el futuro se añade validación de monto mínimo por tipo, el cambio ocurre en un único lugar. TransactionController · RegisterIncomeService · RegisterExpenseService |

| Comportamiento 4\. Chain of Responsibility — pipeline de validaciones en presupuesto |
| :---- |
| CreateBudgetAllocationService realiza cuatro validaciones secuenciales (presupuesto existe → es del usuario → categoría es EXPENSE → no está duplicada → hay saldo disponible). Encadenadas como bloques if/orElseThrow en un único método, son difíciles de reordenar o desactivar individualmente. Con Chain of Responsibility, cada validación es un eslabón independiente: BudgetOwnershipValidator → CategoryTypeValidator → DuplicateAllocationValidator → AvailableBalanceValidator. Agregar una validación nueva no exige modificar el service sino insertar un eslabón en la cadena. CreateBudgetAllocationService · UpdateBudgetAllocationService |

| Estructural 5\. Decorator — enriquecimiento de respuestas en el controller |
| :---- |
| En TransactionController.getHistory() el código combina la lista de transacciones con el nombre y tipo de categoría mediante un stream con llamada al repositorio por cada elemento. Esa lógica de "enriquecer" la transacción con datos de categoría puede crecer: mañana podría agregarse el saldo acumulado, el emoji de categoría o la alerta de límite. Un TransactionDecorator envuelve el objeto base y agrega capas de información de forma componible sin modificar Transaction ni los services que lo producen. TransactionController · TransactionResponse |

### Notas

* Sobre el Builder y Lombok. La anotación @Builder es azúcar sintáctico que genera en tiempo de compilación exactamente lo que el patrón GoF describe: una clase interna estática Builder con métodos encadenables por campo y un build() final. No son atajos al patrón, es el patrón. Lo mismo aplica a @RequiredArgsConstructor, que es en realidad el mecanismo de inyección de dependencias de Spring funcionando como una forma de Dependency Injection — que se puede considerar una variante del patrón Factory/Service Locator.  
* Sobre el Adapter y la arquitectura hexagonal. El patrón no es accidental: la arquitectura hexagonal (Ports & Adapters) que usa el proyecto tiene al Adapter GoF como pieza fundamental. Cada \*PersistenceAdapter es literalmente un Adapter entre el mundo JPA y el mundo del dominio. El hecho de que también exista BCryptPasswordEncoderAdapter — que adapta PasswordEncoder de Spring Security a la interfaz PasswordEncoderPort del dominio — confirma que el patrón se aplica con consistencia en toda la capa de infraestructura.  
* Sobre el Template Method implícito. Es el hallazgo más interesante porque el código lo necesita pero no lo aplica todavía. La duplicación de los pasos "buscar presupuesto" y "validar propiedad del usuario" en cuatro services distintos es precisamente el tipo de deuda técnica que Template Method resuelve sin añadir complejidad innecesaria. El riesgo real hoy es que un quinto service olvide la validación de propiedad, abriendo una brecha de autorización.


## **Antipatrones evitados**

#### **Antipatrón 1: "God Object" (Objeto Dios) / "Fat Controller" (Controlador Obeso)**

* **¿Qué es?** Consiste en tener una única clase o controlador que concentra demasiada responsabilidad: maneja peticiones HTTP, realiza validaciones de negocio complejas, y se comunica directamente con la base de datos.

* **Cómo se evitó:** El proyecto implementó de forma muy rigurosa la Arquitectura Hexagonal (Puertos y Adaptadores). Se puede observar una clara separación de responsabilidades:

  * Los controladores (BudgetController) son muy delgados; solo reciben la petición HTTP, instancian un "Command" y delegan la ejecución.

  * La lógica de negocio vive en casos de uso específicos (ej. DeleteBudgetService, GetBudgetProgressUseCase), respetando el Principio de Responsabilidad Única (SRP).

#### **Antipatrón 2: "Entity Exposing" (Fuga de Entidades) o "Leaky Abstraction"**

* **¿Qué es?** Ocurre cuando se envían las entidades de la base de datos (anotadas con @Entity) directamente como respuesta en los endpoints REST. Esto acopla fuertemente la base de datos con el frontend y puede exponer datos sensibles.

* **Cómo se evitó:** El proyecto utiliza consistentemente el patrón DTO (Data Transfer Object) y Mappers (BudgetMapper, BudgetAllocationMapper). Por ejemplo, en lugar de devolver un BudgetEntity, la API construye y retorna objetos específicos para la vista, como BudgetSummaryResponse o BudgetProgressResponse. El dominio y la persistencia están completamente aislados del exterior.

#### **Antipatrón 3: "Spaghetti Code" (Código Espagueti)**

* **¿Qué es?** Un flujo de ejecución enredado, difícil de seguir, sin una estructura de capas clara, donde un servicio llama a otro servicio que a su vez llama a un repositorio y luego vuelve a otro servicio de forma caótica.

* **Cómo se evitó:** Al emplear una arquitectura basada en Casos de Uso (Use Cases) y Puertos (Ports), el flujo de dependencias es estrictamente unidireccional y predecible: Adapter In (Web) \-\> Application Port (Use Case) \-\> Domain \-\> Adapter Out (Persistence). Esta Inversión de Dependencias evita que el código se enrede.

#### **Antipatrón 4: "Magic Numbers / Magic Strings" (Números o Cadenas Mágicas)**

* **¿Qué es?** Escribir letras de texto o números directamente en la lógica del código (ej. if (status \== 1\) o new BigDecimal("0")), lo cual hace que el código sea difícil de mantener y propenso a errores tipográficos.

* **Cómo se evitó:** En el código observado se utilizan constantes provistas por el lenguaje (como BigDecimal.ZERO en lugar de instanciar un cero manual) y se hace uso de validaciones semánticas con anotaciones (como @Positive(message \= "El valor debe ser mayor a 0")), delegando los mensajes y las reglas a mecanismos formales de validación (Jakarta Validation) en lugar de usar cadenas mágicas en condicionales if.

#### **Antipatrón 5: "Shotgun Surgery" (Cirugía de Escopeta)**

* **¿Qué es?** Un problema de diseño donde hacer un pequeño cambio conceptual (como agregar un nuevo campo al presupuesto) requiere ir a modificar docenas de archivos dispersos por todo el proyecto.

* **Cómo se evitó:** Gracias al uso del patrón Command (DeleteBudgetCommand, CreateBudgetCommand), los parámetros que viajan entre capas están encapsulados en un solo objeto. Si mañana se requiere un nuevo parámetro para eliminar o actualizar un presupuesto, solo se añade al Command y el cambio se propaga de manera limpia sin tener que alterar las firmas de decenas de interfaces a lo largo de las capas.

### **Evidencia de Antipatrones y Errores de Diseño Corregidos**

#### **Antipatrón 1: "Zombie Data" o Falso Borrado Lógico (Mutación a Cero)**

**Ocurrencia:** En el servicio de borrado de presupuestos, en lugar de eliminar el registro de la base de datos o aplicar un borrado lógico estándar (ej. campo deleted\_at), el desarrollador estaba sobrescribiendo los valores del presupuesto (ingresos y gastos) a cero y guardando el registro nuevamente. Esto es un antipatrón grave de integridad de datos, ya que deja registros "zombies" que ensucian la base de datos y distorsionan reportes o métricas futuras.  
**Antes (Evidencia en DeleteBudgetService.java):**

```java
// 🔥 crear nuevo presupuesto en 0 (inmutable)
Budget updatedBudget = Budget.builder()
       .id(budget.getId())
       .userId(budget.getUserId())
       .month(budget.getMonth())
       .totalIncome(BigDecimal.ZERO)
       .expenseLimit(BigDecimal.ZERO)
       .createdAt(budget.getCreatedAt())
       .build();
budgetRepositoryPort.save(updatedBudget);
return true;
```

**Después (Corregido en commit 320b810):**

```java
budgetRepositoryPort.deleteById(budgetId);
return true;
```

**Justificación de la corrección:** Se eliminó la mutación destructiva y se reemplazó por la eliminación real a través del repositorio (deleteById). Si las reglas de negocio exigen mantener el historial, la corrección debió ser un borrado lógico formal (flag isActive \= false), pero nunca falsear las métricas con valores en cero.

#### **Antipatrón 2: IDOR (Insecure Direct Object Reference) / Control de Acceso Roto**

**Ocurrencia:** El endpoint para eliminar un presupuesto recibía un ID y procedía a eliminarlo ciegamente sin verificar si el presupuesto pertenecía al usuario que realizaba la petición. Un atacante o usuario malintencionado podría adivinar el ID de otro presupuesto y eliminarlo impunemente.  
**Antes (Evidencia):**

```java
public void deleteBudget(DeleteBudgetCommand command) {
   // Se elimina el presupuesto usando solo el ID del request
   budgetRepositoryPort.deleteById(command.id());
}
```

**Después (Corregido en commit 320b810):**

```java
public void deleteBudget(DeleteBudgetCommand command) {
   var budget = budgetRepositoryPort.findById(command.id())
           .orElseThrow(() -> new RuntimeException("Presupuesto no encontrado"));
   // Se verifica la propiedad del recurso antes de accionar
   if (!budget.getUserId().equals(command.userId())) {
       throw new RuntimeException("No tienes permiso para eliminar este presupuesto");
   }
   budgetRepositoryPort.deleteById(command.id());
}
```

**Justificación de la corrección:** Se aplicó el principio de "Autorización a nivel de recurso". Ahora, el sistema primero recupera la entidad y valida explícitamente que el userId asociado al presupuesto coincida con el userId del usuario autenticado/solicitante.

#### **Antipatrón 3: Riesgo de Sobre-borrado (Over-deletion) / Falta de Granularidad**

**Ocurrencia:** Inicialmente, el repositorio y los puertos de dominio estaban diseñados para borrar presupuestos basándose en el userId. Si un usuario tenía múltiples presupuestos (por ejemplo, un presupuesto histórico por cada mes), invocar la acción de borrado eliminaría todos sus presupuestos en cascada, en lugar de borrar un presupuesto específico.  
**Antes (Evidencia en BudgetRepositoryPort.java y repositorios JPA):**

```java
public interface BudgetRepositoryPort {
   Optional<Budget> findById(UUID id);
   boolean existsByUserId(UUID userId);
  
   // Antipatrón: Borrado masivo no intencional
   void deleteByUserId(UUID userId);
}
```

**Después (Corregido en commit dbee32d):**

```java
public interface BudgetRepositoryPort {
   Optional<Budget> findById(UUID id);
  
   // Corrección: Borrado granular por ID de recurso
   void deleteById(UUID id);
}
```

**Justificación de la corrección:** Se refactorizó el diseño para que las operaciones de mutación apunten exclusivamente a identificadores únicos de recursos (budgetId), previniendo la pérdida masiva de datos y mejorando la cohesión del diseño REST.

#### **Antipatrón 4: Chatty API / Fragmentación de DTOs (Duplicación de Código)**

**Ocurrencia:** Existían múltiples DTOs redundantes (UpdateExpenseLimitRequest, UpdateIncomeRequest) con estructuras idénticas, y el controlador tenía lógicas separadas para actualizar cada campo del mismo recurso, generando una API fragmentada.  
**Antes (Evidencia):** Existían archivos como UpdateIncomeRequest y UpdateExpenseLimitRequest que solo envolvían un userId y un campo decimal, obligando al frontend a hacer múltiples peticiones para configurar un mismo presupuesto.  
**Después (Corregido en commit 1103df5 y c5708fd):**

```java
// Se consolidó todo en UpdateBudgetRequest
public class UpdateBudgetRequest {
   @NotNull(message = "El nuevo ingreso total es obligatorio")
   @Positive(message = "El ingreso total debe ser mayor a cero")
   private BigDecimal newTotalIncome;
   @NotNull(message = "El nuevo límite de gastos es obligatorio")
   @Positive(message = "El valor debe ser mayor a cero")
   private BigDecimal newLimit;
}
```

**Justificación de la corrección:** Al unificar las solicitudes, se redujo el acoplamiento, se eliminaron clases sin uso (Dead Code) y se mejoró la eficiencia de la red, permitiendo actualizar el recurso de forma atómica.

### **Propuestas para Evitar Antipatrones**

Para asegurar que estos antipatrones y errores no vuelvan a aparecer en el futuro del desarrollo, recomiendo y documento las siguientes 5 estrategias:

1. **Estrategia contra "Zombie Data" (Auditoría y Borrado Lógico a nivel de Framework):**

En lugar de delegar el borrado lógico a la lógica de negocio (donde los desarrolladores pueden cometer errores como poner variables en cero), utilizar las anotaciones nativas de JPA/Hibernate: @SQLDelete(sql \= "UPDATE budget SET deleted \= true WHERE id=?") y @Where(clause \= "deleted=false"). Esto asegura que el borrado lógico sea transparente e imposible de corromper manualmente.

2. **Estrategia contra IDOR (Centralización del Control de Acceso):**

Evitar hacer las comprobaciones de propiedad (if (\!budget.getUserId().equals(command.userId()))) manualmente en cada servicio. Configurar Spring Security a nivel de método utilizando AOP (Aspect-Oriented Programming). Por ejemplo, decorando los métodos con @PreAuthorize("@securityEvaluator.isOwner(authentication, \#budgetId)"). Si se nos olvida la anotación, se deniega por defecto (Zero Trust).

3. **Estrategia contra Sobre-borrado (Identificadores Opacos y Diseño de API RESTful):**

Establecer como regla de arquitectura (comprobable mediante ArchUnit o revisiones de PR) que las operaciones de DELETE, PUT y PATCH en los repositorios solo puedan recibir el identificador único del recurso (UUID/PK), nunca llaves foráneas (userId, companyId), a menos que sea un "Bulk Endpoint" explícitamente documentado.

4. **Estrategia contra Chatty APIs y "Anemic Domain Models" (Modelos ricos basados en Command Pattern):**

Consolidar las mutaciones de estado mediante el patrón CQRS (Command Query Responsibility Segregation). Diseñar los Commands (UpdateBudgetCommand) basándose en intenciones de negocio ("ConfigurarPresupuestoMensual") y no en un mapeo 1:1 de los campos de la base de datos. Esto evita tener decenas de DTOs inútiles y obliga a pensar atómicamente.

5. **Estrategia contra el "Dead Code" e Inconsistencias (Análisis Estático Continuo):**

Integrar herramientas como SonarQube en el pipeline de CI/CD para detectar código "muerto" (como los DTOs obsoletos que quedaron antes del commit c5708fd), métodos no utilizados, y falta de validaciones. Bloquear los Pull Requests automáticamente si la calidad del código no cumple con las reglas establecidas o si se detectan vulnerabilidades de tipo IDOR.



## 6. Calidad, Seguridad y Gestión

Esta sección consolida los atributos de calidad, las decisiones de seguridad y las prácticas de gestión que rigen el desarrollo de **PGLI** durante el Sprint 3\. A diferencia de los sprints anteriores, donde estos aspectos aparecían de forma transversal en las secciones técnicas, aquí se presentan de manera unificada para servir como referencia explícita del nivel de madurez del sistema y como guía de trabajo para el equipo.

### Estrategia de Calidad del Software

La calidad en PGLI no se aborda como una actividad aislada al final del ciclo de desarrollo, sino como una propiedad emergente de las decisiones arquitectónicas y de diseño tomadas desde el Sprint 1\. La **Arquitectura Hexagonal** es, en este sentido, la principal habilitadora de calidad: al aislar la lógica de negocio de los detalles de infraestructura (JPA, Spring, drivers de base de datos), el núcleo del sistema puede ser probado de forma determinista, sin dependencia de servidores externos ni bases de datos reales.

#### Estado actual de pruebas automatizadas

En el Sprint 3, el proyecto cuenta con una prueba de contexto básica (`contextLoads()`) que verifica que el contexto de Spring Boot levanta correctamente. Las pruebas unitarias y de integración representan una **deuda técnica identificada** que se abordará de forma incremental. La arquitectura hexagonal sienta las bases para que este esfuerzo sea manejable: los `Services` dependen exclusivamente de interfaces `RepositoryPort`, lo que permite sustituirlas por implementaciones en memoria (con Mockito) sin modificar ninguna línea de lógica de negocio.

#### Trabajo técnico pendiente en calidad

| Nivel | Herramientas propuestas | Alcance prioritario |
| :---- | :---- | :---- |
| **Unitario** | JUnit 5 \+ Mockito | Services críticos: `CreateBudgetAllocationService`, `DeleteTransactionService`, `LoginUserService` |
| **Integración** | Spring Boot Test \+ Testcontainers (PostgreSQL) | Flujos de presupuesto (cálculos `SUM`, restricciones `UNIQUE`) y autenticación JWT |
| **Contrato de API** | MockMvc | Endpoints de autenticación y resumen financiero |

La introducción de estas pruebas no requiere cambios arquitectónicos: la estructura de puertos y adaptadores ya está diseñada para ello.

**Validaciones multicapa.** El sistema implementa una estrategia de validación en tres capas independientes, de modo que ninguna depende exclusivamente de las anteriores:

1. **Capa de entrada (DTOs):** Bean Validation (`@NotNull`, `@Email`, `@Size`, `@Positive`, `@DecimalMin`) rechaza requests malformados antes de que lleguen a la lógica de negocio.  
2. **Capa de aplicación (Services):** Validaciones de negocio que requieren consultar el estado del sistema (ej: verificar que un presupuesto no está sobreasignado, que la transacción pertenece al usuario, que no existe duplicado de presupuesto en el mismo mes).  
3. **Capa de persistencia (Base de datos):** Constraints `UNIQUE(user_id, month)` en `budgets`, `UNIQUE(budget_id, category_id)` en `budget_allocations`, y llaves foráneas con integridad referencial como red de seguridad final.

**Manejo centralizado de errores.** El componente `GlobalExceptionHandler` (módulo `shared`) intercepta todas las excepciones no controladas y produce una respuesta uniforme:

{

  "message": "Descripción legible del error",

  "status": 400,

  "timestamp": "2026-06-10T14:32:00Z",

  "errors": \["campo: restricción violada"\]

}

Esta estructura tiene dos propósitos simultáneos: mejora la experiencia del desarrollador frontend (respuesta predecible) y protege la seguridad del sistema al evitar la exposición de stacktraces, mensajes internos de JPA o detalles de la estructura de la base de datos.

**Principios de diseño que soportan la calidad.** La aplicación de los nueve principios **GRASP** y los patrones **GoF** (detallados en las secciones 5.1 y 5.2) no es un ejercicio académico aislado: tiene consecuencias directas sobre la mantenibilidad y la verificabilidad del sistema. La **Alta Cohesión** (un `Service` implementa exactamente un caso de uso) reduce el riesgo de efectos secundarios inesperados al modificar una funcionalidad. El **Bajo Acoplamiento** (dependencias a través de `ports`, no implementaciones concretas) hace que los cambios de tecnología o de proveedor no se propaguen a la lógica de negocio. Esta misma propiedad es la que hace viable introducir pruebas unitarias sin refactorizar el código de producción.

### Seguridad

El sistema maneja datos financieros personales — ingresos, gastos, presupuestos, hábitos de consumo — cuya exposición o manipulación no autorizada representa un riesgo directo para los usuarios. La estrategia de seguridad de PGLI se construye en capas sucesivas, donde cada capa mitiga una amenaza específica.

#### Protección de credenciales

Las contraseñas de los usuarios **nunca se almacenan en texto plano**. El sistema utiliza **BCrypt** para el hashing, un algoritmo diseñado específicamente para credenciales: es lento por diseño (dificulta ataques de fuerza bruta), incorpora un salt aleatorio por cada hash (evita ataques de tabla arcoíris), y es resistente a colisiones.

Los requisitos de complejidad para contraseñas —mínimo 8 caracteres, al menos una mayúscula, una minúscula, un número y un carácter especial— se validan en el DTO de registro mediante una expresión regular (`@Pattern`) antes de que el hash sea calculado. El módulo `identity` expone un `PasswordEncoderPort` como abstracción de infraestructura, lo que permite reemplazar BCrypt por otro algoritmo en el futuro sin afectar los servicios de negocio.

#### Autenticación y autorización

El sistema implementa **JSON Web Tokens (JWT)** como mecanismo de autenticación sin estado (*stateless*) mediante Spring Security:

| Aspecto | Decisión |
| :---- | :---- |
| **Emisión** | Al hacer login exitoso (`POST /api/v1/auth/login`), el servidor retorna un JWT firmado con clave secreta |
| **Validación** | Cada request a endpoints protegidos debe incluir el token en el header `Authorization: Bearer <token>` |
| **Expiración** | Configurable vía variable de entorno; por defecto 24 horas |
| **Contenido del payload** | `jti` (ID único de sesión), `sub` (email), `userId`, `iat`, `exp` |
| **Firmado** | HMAC-SHA con clave secreta leída desde variable de entorno `JWT_SECRET` (no en el código fuente) |
| **Revocación** | Cada token tiene un `jti` único registrado en la tabla `active_sessions`; al hacer logout la sesión se marca como revocada |

El flujo de validación en `JwtAuthenticationFilter` es: extraer token del header → validar firma → buscar sesión en BD por `jti` → verificar que no esté revocada → actualizar `lastActivityAt` → establecer autenticación en el `SecurityContext`. Si cualquier paso falla, retorna `401 Unauthorized` sin invocar ningún servicio de negocio.

**Protección adicional contra fuerza bruta.** `LoginUserService` implementa bloqueo de cuenta: tras 3 intentos fallidos consecutivos, la cuenta queda bloqueada por 15 minutos. El campo `blockedUntil` en la entidad `User` almacena el momento de desbloqueo, y cada intento sobre una cuenta bloqueada retorna `403 Forbidden` con la fecha de liberación.

#### Autorización y propiedad de recursos

PGLI implementa un principio de **aislamiento total de datos por usuario**: ningún endpoint permite acceder a recursos ajenos, incluso con un token válido. Este control se aplica en la capa de aplicación (Services), no en la de infraestructura, para que sea parte verificable de la lógica de negocio.

Ejemplos concretos:

- `DeleteTransactionService` verifica que el `userId` extraído del token coincida con el `user_id` de la transacción antes de proceder.  
- `GetBudgetSummaryService` no acepta un `userId` como parámetro libre del request; extrae el identificador del token para garantizar que solo el propietario consulte su propio resumen.  
- `CreateBudgetAllocationService` valida que el presupuesto al que se asigna una categoría pertenezca al mismo usuario que realiza la operación.

Esta validación es una defensa contra **IDOR** (*Insecure Direct Object Reference*), uno de los vectores de ataque más comunes en APIs REST.

#### Protección de la integridad de datos financieros

Dado que los datos de PGLI representan el historial financiero real del usuario, se aplican restricciones específicas para preservar su integridad:

- **Inmutabilidad parcial de transacciones:** Una vez registrada, una transacción no puede cambiar su monto, categoría de ingreso/gasto ni fecha. Solo puede actualizarse la subcategoría de destino. Esto protege la trazabilidad del historial.  
- **Ventana de eliminación de 48 horas:** Una transacción solo puede eliminarse dentro de las 48 horas siguientes a su creación (`created_at`). La validación en `DeleteTransactionService` compara `createdAt` con `LocalDateTime.now().minusHours(48)`. Esto previene borrados accidentales tardíos y discrepancias entre el historial y los reportes.  
- **`created_at` inmutable en base de datos:** Las entidades usan `@Column(updatable = false)` combinado con `@PrePersist` para asignar el timestamp una única vez. Ninguna operación de actualización posterior puede sobreescribir ese valor.  
- **Propiedades ACID de PostgreSQL:** Todas las operaciones que modifican múltiples tablas (ej: eliminar un presupuesto con sus asignaciones en cascada) se ejecutan dentro de transacciones de base de datos. Si cualquier paso falla, el estado previo se restaura completamente.

#### Seguridad perimetral de la API

| Mecanismo | Configuración | Propósito |
| :---- | :---- | :---- |
| **CORS** | Orígenes: `localhost:3000`, `localhost:5173`, `https://finanzas-personales-front-one.vercel.app` | Impedir que aplicaciones de terceros consuman la API desde el navegador |
| **CSRF** | Deshabilitado | No aplica para APIs stateless con JWT (no se usan cookies de sesión) |
| **Exposición de errores** | Solo `message` y `status`; sin stacktraces ni SQL | Evitar filtración de información sobre la estructura interna |
| **Variables sensibles** | `JWT_SECRET`, `SPRING_DATASOURCE_URL/USERNAME/PASSWORD` en variables de entorno | No almacenar secretos en el código fuente ni en el repositorio |
| **Headers de caché** | `Cache-Control: no-store`, `Pragma: no-cache` vía `SecurityHeadersFilter` | Impedir que navegadores almacenen datos financieros sensibles |
| **HTTPS** | Obligatorio en despliegue productivo | Cifrado en tránsito de tokens y datos financieros |

---

### Gestión del Proyecto

#### Metodología y herramientas

El equipo EBP09 trabaja bajo un enfoque **Kanban adaptado**, gestionado a través de **Azure DevOps**. El tablero refleja el estado real del trabajo en curso y permite identificar cuellos de botella antes de que afecten las entregas. Cada ítem del backlog está vinculado a un módulo del sistema y a los requerimientos funcionales documentados en esta wiki.

El flujo de trabajo del tablero sigue las etapas:

Backlog → En progreso → En revisión → Completado

Los ítems en revisión implican, como mínimo, una revisión de código por parte de otro integrante del equipo antes de hacer merge a la rama principal.

#### Roadmap incremental

El desarrollo de PGLI está estructurado en tres sprints de complejidad creciente, donde cada uno entrega valor independiente y sirve de base para el siguiente:

| Sprint | Enfoque | Módulos principales | Valor entregado |
| :---- | :---- | :---- | :---- |
| **Sprint 1** | Núcleo de Registro | `identity`, `classification`, `transaction` | Usuario puede registrar y consultar transacciones |
| **Sprint 2** | Análisis Financiero | `budgeting` (presupuestos y asignaciones) | Usuario puede planificar y monitorear su presupuesto mensual |
| **Sprint 3** | Control y Prevención | `alerting` (nuevo), `reporting` (nuevo) | Sistema detecta desvíos y genera recomendaciones preventivas |

Esta progresión garantiza que al final de cada sprint el sistema sea funcional y demostrable, evitando entregas de valor diferido.

#### Control de versiones y colaboración

El repositorio en **GitHub** sigue una estrategia de ramas por funcionalidad:

- Cada nueva funcionalidad se desarrolla en una rama dedicada (`feature/<nombre-del-módulo>`).  
- Los merges a `master` pasan por revisión de código.


#  **7\. Organización y Cronograma del Proyecto**

## **7.1 Organización del Equipo de Trabajo**

El desarrollo de la Aplicación de Gestión Financiera Personal se llevó a cabo (generalmente) mediante una metodología ágil basada en Scrum, permitiendo una planificación iterativa e incremental del producto. Esta metodología facilitó la organización del trabajo en ciclos de desarrollo denominados sprints, promoviendo la colaboración constante entre los integrantes y la entrega continua de valor.

## El equipo de trabajo estuvo conformado por los siguientes integrantes:

### **Responsables**

1000899809 \- María Camila Cabarcas Berrío

1020108044 \- Cristian Sánchez García

1000869230 \- Anderson Valencia Bermúdez

1052412265 \- Diego Alejandro Vergara Ruiz

Durante el proyecto, las responsabilidades fueron distribuidas de acuerdo con las capacidades y disponibilidad de los integrantes, manteniendo una comunicación constante para garantizar el cumplimiento de los objetivos definidos en cada sprint.

## **7.2 Planificación General del Proyecto**

El proyecto fue estructurado en tres sprints consecutivos, cada uno orientado a la construcción progresiva de funcionalidades que aportaran valor al usuario final.

### **Sprint 1 – Funcionalidades Base del Sistema**

#### **Periodo:** 10/03/2026 – 07/04/2026

**Objetivo:** Implementar las funcionalidades fundamentales que permitieran el acceso al sistema y la gestión inicial de información financiera.

#### **Historias de Usuario desarrolladas:**

* HU 1.1.1 Crear cuenta de usuario

* HU 2.1.2 Registrar monto de un ingreso

* HU 3.1.1 Ver historial de transacciones

* HU 2.3.2 Ver categorias disponibles

* HU 2.2.2 Registrar monto de un gasto

**Hito alcanzado:** Implementación de la base operativa de la plataforma, permitiendo una gestión general de transacciones financieras.

 

### **Sprint 2 – Análisis Financiero y Gestión Administrativa**

#### **Periodo:** 14/04/2026 – 05//05/2026

**Objetivo:** Incorporar herramientas de análisis financiero y funcionalidades administrativas para mejorar la gestión de la plataforma.

#### **Historias de Usuario desarrolladas:**

* HU 3.2.3 Confirmar eliminación de transacción (Historia de seguridad)

* HU 3.2.2 Editar categoría de transacciones

* HU 5.3.2 Eliminar presupuesto mensual

* HU 5.3.1 Editar presupuesto mensual

* HU 3.2.1 Eliminar una transacción

* HU 5.1.1 Crear un presupuesto mensual

* HU 5.1.2 Asignar presupuesto por categoría

* HU 5.2.1 Ver progreso del presupuesto

* HU 5.2.2 Ver presupuesto restante

**Hito alcanzado:** Implementación de funcionalidades de análisis financiero, monitoreo de actividad y administración de usuarios.
 

### **Sprint 3 – Consolidación y Mantenimiento de Información**

#### **Periodo:** 12/05/2026 – 02/06/2026

**Objetivo:** Fortalecer la experiencia de usuario mediante funcionalidades de actualización, almacenamiento y protección de su información, y notificaciones.

#### **Historias de Usuario desarrolladas:**

* HU 6.1.7 Ver recomendaciones personalizadas de ahorro

* HU 6.1.6 Recibir alerta cuando este cerca del límite del presupuesto

* HU 6.1.9 Configurar límite de alerta de gasto

* HU 6.1.8 Activar o desactivar alertas financieras

* HU 1.2.3 Recuperar contraseña (Historia de seguridad)

* HU 1.2.1 Iniciar sesión (Historia de seguridad)

* HU 1.2.2 Cerrar sesión (Historia de seguridad)

**Hito alcanzado:** Consolidación del producto mediante funcionalidades de mantenimiento, actualización y seguridad de la información del usuario.

 

## **7.3 Cronograma General del Proyecto**

| Fase | Actividad Principal | Responsable | Fecha Inicio | Fecha Fin |
| :---- | :---- | :---- | :---- | :---- |
| Inicio | Definición del proyecto y levantamiento de requisitos | Todo el equipo | 10/03/2026 | 17/03/2026 |
| Planeación | Construcción y priorización del Product Backlog | Todo el equipo | 17/03/2026 | 17/03/2026 |
| Sprint 1 | Desarrollo de funcionalidades base | Equipo de desarrollo |  20/03/2026 | 04/04/2026 |
| Revisión Sprint 1 | Validación y presentación del incremento | Todo el equipo | 07/04/2026 | 07/04/2026 |
| Sprint 2 | Desarrollo de funcionalidades de análisis y administración | Equipo de desarrollo | 14/04/2026 | 02//05/2026 |
| Revisión Sprint 2 | Validación y presentación del incremento | Todo el equipo | 05//05/2026 | 05//05/2026 |
| Sprint 3 | Desarrollo de funcionalidades de consolidación y mantenimiento | Equipo de desarrollo | 12/05/2026 | 30/05/2026 |
| Revisión Sprint 3 | Validación y presentación final | Todo el equipo | 02/06/2026 | 02/06/2026 |
| Cierre | Elaboración de documentación final y entrega del proyecto | Todo el equipo | 2/06/2026 | 12/06/2026 |

# 

## **7.4 Dependencias y Seguimiento**

La planificación del proyecto se realizó considerando dependencias funcionales entre los distintos módulos. Las funcionalidades desarrolladas durante el Sprint 1 constituyeron la base necesaria para la implementación de las capacidades analíticas incorporadas en el Sprint 2\. De igual forma, las funcionalidades desarrolladas en el Sprint 3 dependieron de la existencia previa de registros financieros, presupuestos y perfiles de usuario implementados en los sprints anteriores.

El seguimiento del avance se realizó mediante reuniones periódicas del equipo, revisión de tareas pendientes y validación continua de las historias de usuario comprometidas en cada sprint, garantizando el cumplimiento de los objetivos definidos y la entrega incremental del producto.

 

 

# **8\. Presupuesto y Recursos**

## **8.1 Presupuesto Global del Proyecto**

Para la ejecución de la **Aplicación de Gestión Financiera Personal** se realizó una estimación de los recursos humanos, tecnológicos y operativos necesarios para completar las actividades de análisis, diseño, desarrollo, pruebas, documentación y despliegue del sistema.

Dado que se trata de un proyecto académico desarrollado por estudiantes, gran parte de los recursos utilizados provienen de aportes propios del equipo, incluyendo tiempo de trabajo, equipos personales y herramientas de software de uso gratuito o con licencias académicas. Sin embargo, para efectos de estimación y evaluación de viabilidad, se presentan valores aproximados que reflejan el costo que tendría desarrollar una solución similar en un entorno profesional.

## **8.2 Presupuesto Estimado**

| RUBROS | Recursos Propios (COP) | Otras Fuentes (Licencias académicas, servicios gratuitos, etc.) (COP) | TOTAL (COP) |
| :---- | :---- | :---- | :---- |
| PERSONAL | $12.000.000 | $0 | $12.000.000 |
| EQUIPOS | $4.500.000 | $0 | $4.500.000 |
| SOFTWARE | $500.000 | $1.500.000 | $2.000.000 |
| MATERIALES | $150.000 | $0 | $150.000 |
| SALIDAS DE CAMPO | $0 | $0 | $0 |
| MATERIAL BIBLIOGRÁFICO | $100.000 | $300.000 | $400.000 |
| PUBLICACIONES, PATENTES O REGISTRO DE SOFTWARE | $0 | $0 | $0 |
| SERVICIOS TÉCNICOS | $300.000 | $200.000 | $500.000 |
| VIAJES | $0 | $0 | $0 |
| **TOTAL** | **$17.550.000** | **$2.000.000** | **$19.550.000** |

## **8.3 Justificación de los Recursos**

### **Personal**

El recurso más importante del proyecto corresponde al trabajo realizado por los integrantes del equipo durante los tres sprints de desarrollo. La estimación considera actividades de:

* Levantamiento y análisis de requisitos.  
* Diseño de la solución.  
* Desarrollo de funcionalidades.  
* Pruebas funcionales.  
* Elaboración de documentación.  
* Preparación de presentaciones y entregables.

Para efectos de estimación, se consideró el equivalente a aproximadamente **400 horas de trabajo acumuladas** entre todos los integrantes del equipo.

### **Equipos**

Se utilizaron equipos de cómputo personales para el desarrollo y ejecución del proyecto.

Los recursos empleados incluyen:

* Computadores portátiles.  
* Conexión a internet.  
* Dispositivos móviles para pruebas.  
* Periféricos de apoyo.

Aunque los equipos pertenecen a los integrantes del proyecto, se incluye una estimación de su costo como parte de los recursos utilizados.

### **Software**

El proyecto fue desarrollado utilizando herramientas tecnológicas que en su mayoría cuentan con versiones gratuitas o académicas.

Entre ellas:

* Java.  
* Spring Boot.  
* MySQL.  
* Visual Studio Code / IntelliJ IDEA Community.  
* Git.  
* GitHub.  
* Postman.  
* Herramientas de diseño colaborativo.

Aunque muchas herramientas no generaron costos directos, se estimó el valor comercial de licencias equivalentes para reflejar un escenario profesional.

### **Materiales**

Incluye gastos menores relacionados con:

* Impresiones.  
* Papelería.  
* Material de apoyo para reuniones y presentaciones.

### **Material Bibliográfico**

Corresponde a los recursos utilizados para investigación y consulta:

* Documentación oficial de tecnologías.  
* Libros digitales.  
* Artículos académicos.  
* Recursos de aprendizaje especializados.

### **Servicios Técnicos**

Incluye servicios complementarios requeridos para el desarrollo del sistema:

* Hospedaje temporal para despliegue.  
* Servicios en la nube para pruebas.  
* Herramientas de monitoreo o respaldo.

## **8.4 Recursos Tecnológicos Utilizados**

La siguiente tabla resume los principales recursos tecnológicos empleados durante el proyecto.

| Recurso | Uso dentro del proyecto |
| :---- | :---- |
| Java | Desarrollo backend |
| Spring Boot | Implementación de la lógica de negocio |
| MySQL | Gestión de base de datos |
| Git y GitHub | Control de versiones |
| Postman | Pruebas de servicios |
| IntelliJ IDEA Community / VS Code | Desarrollo del software |
| Navegadores web | Validación y pruebas funcionales |
| Plataforma de despliegue | Publicación de la solución |

---

## **8.5 Viabilidad del Proyecto**

A partir de la estimación realizada, se concluye que el proyecto es técnicamente y económicamente viable. El uso de herramientas de código abierto, recursos tecnológicos propios y metodologías ágiles permitió reducir significativamente los costos de implementación sin afectar la calidad de la solución desarrollada.

Además, la arquitectura construida facilita futuras ampliaciones y el crecimiento de la plataforma, permitiendo incorporar nuevas funcionalidades sin requerir inversiones significativas en infraestructura o software especializado.


## **9. Régimen de Propiedad Intelectual, Licenciamiento y Derechos.**

### **9.1 Marco Legal y Contexto del Proyecto**

La **Aplicación de Gestión Financiera Personal** ha sido concebida como un ecosistema tecnológico orientado a la optimización de flujos de caja y mitigación de la incertidumbre económica para estudiantes y trabajadores independientes. Al ser un desarrollo gestado en el marco académico de **CodeF@ctory 2026-1**, resulta indispensable formalizar las pautas normativas que regulan los derechos de explotación, uso y distribución de los componentes lógicos, esquemas de diseño y documentación técnica arquitectónica producidos por el equipo.

Este apartado establece formalmente las fronteras de protección legal sobre el código fuente y el valor intelectual derivado del modelado del negocio (procesos BPMN, diagramas de persistencia MER, metodologías analíticas y arquitectura orientada a servicios).

### **9.2 Titularidad y Autoría de la Plataforma**

Los derechos morales y de propiedad intelectual de este sistema pertenecen de manera exclusiva, conjunta y soberana al equipo técnico de **CodeFactory2026**, constituido por los desarrolladores e ingenieros de diseño:**EBP9**.

En consecuencia, el equipo retiene el reconocimiento inalienable sobre los siguientes activos estratégicos:

* **Estructura Lógica y de Servicios:** Código correspondiente al backend en Spring Boot, microservicios de cálculo de balance, seguridad y la capa cliente.  
* **Gobierno de Datos:** El Modelo Entidad-Relación (MER) optimizado, diccionarios de datos y los scripts DDL/DML de persistencia.  
* **Planificación Estructural:** Historias de usuario parametrizadas, flujos transaccionales en BPMN y el diseño evolutivo de los Sprints 1, 2 y 3\.  
* **Planos de Ingeniería de Software:** Diagramas de Clases, interacciones dinámicas mediante Diagramas de Secuencia (Caja Blanca/Negra), asignación estructural bajo principios GRASP y patrones de diseño GoF aplicados.

Queda terminantemente prohibida la apropiación indebida, la supresión de firmas de autoría o la reutilización total o parcial de estos artefactos por parte de terceros sin el consentimiento expreso y por escrito de sus autores.

### **9.3 Términos de Explotación del Código Fuente (Licencia MIT)**

Para la distribución y consulta del motor de software de la aplicación, se ha seleccionado la **Licencia MIT**. Este esquema proporciona un entorno abierto y colaborativo para la revisión del código en ámbitos de ingeniería, permitiendo su estudio y reutilización, a la vez que blinda jurídicamente al equipo creador ante fallos de terceros.

**Exención de Responsabilidad:** El software se entrega de forma complementaria "en el estado en que se encuentra". Los autores declinan cualquier responsabilidad civil, comercial o legal ante posibles discrepancias en los balances financieros generados, omisiones del motor de alertas de gastos o configuraciones erróneas del presupuesto por parte del usuario final.

| Operación sobre el Software | Política de Permisos y Restricciones |
| :---- | :---- |
| **Ejecución del Sistema** | **Totalmente libre;** exige la permanencia del encabezado de derechos de autor original. |
| **Derivación de Código (Forks)** | **Permitido;** obliga a heredar e incluir el archivo de licencia MIT original en el nuevo repositorio. |
| **Redistribución de Fuentes** | **Autorizado;** supeditado a incorporar de forma íntegra el archivo LICENSE en la raíz del proyecto. |
| **Apropiación Comercial** | **Válido bajo términos MIT;** el equipo desarrollador queda eximido de cualquier reclamo financiero secundario. |
| **Uso sin Acreditación / Plagio** | **Prohibido;** invalida inmediatamente los términos de uso y se sancionará según las directrices institucionales. |

### **9.4 Protección de Artefactos de Diseño y Modelado de Negocio**

El análisis conceptual, los algoritmos preventivos de la matriz de influencia y las interfaces del dashboard financiero constituyen el *core conceptual* diferenciador de la plataforma. Por ello, se ha determinado salvaguardarlos bajo la licencia internacional Creative Commons Atribución-NoComercial-SinDerivadas 4.0 (CC BY-NC-ND 4.0).

Esta decisión legal permite la consulta formativa y la descarga de los esquemas arquitectónicos, pero restringe severamente su alteración, modificación estructural o explotación con fines lucrativos por entidades externas.

**Ámbito de aplicación estricto de la licencia CC BY-NC-ND 4.0:**

* La Matriz de Influencia y el Análisis de Resultados para la gestión de fugas financieras y flujos irregulares.  
* Diagramas conceptuales de Casos de Uso y flujos operacionales del sistema.  
* Maquetación visual, wireframes de la experiencia de usuario (UX) e interfaces del Dashboard interactivo.  
* Documentación de mitigación de antipatrones de diseño y aseguramiento de la calidad.

### **9.5 Declaración de Dependencias de Terceros y Componentes Open Source**

La plataforma se despliega integrando diferentes librerías y componentes tecnológicos propiedad de terceros. El equipo desarrollador reconoce los derechos correspondientes de dichas tecnologías y se acoge a las regulaciones específicas de cada proveedor:

| Infraestructura / Recurso | Rol en el Ecosistema Financiero | Gobierno de Licencia / Estado Actual |
| :---- | :---- | :---- |
| **Azure DevOps** | Control de versiones corporativo y gestión ágil del Backlog. | Acuerdo de servicios de Microsoft / Licencia Académica. |
| **Java 17 / OpenJDK** | Entorno de ejecución y motor del lenguaje backend. | GNU GPLv2 con Classpath Exception. |
| **Spring Boot Ecosistema** | Núcleo de inyección de dependencias y lógica transaccional. | Apache License 2.0. |
| **Spring Security & JWT** | Control de acceso perimetral, cifrado de sesiones y perfiles. | Apache License 2.0. |
| **Swagger / OpenAPI 3.0** | Consola de pruebas, especificación de API y testeo de endpoints. | Apache License 2.0. |
| **PostgreSQL Engine** | Base de datos relacional robusta para la persistencia del MER. | PostgreSQL License (Estructura permisiva abierta). |
| **Project Lombok** | Optimización sintáctica y automatización del boilerplate code. | Licencia MIT. |
| **JUnit 5 & Mockito** | Pruebas de integración, aserciones y aislamiento de servicios. | Eclipse Public License v2.0 / Licencia MIT. |
| **GitHub Enterprise / Drive** | Hosting de documentación, Wiki del sistema y control de cambios. | Términos de Servicio generales de las plataformas. |
| **Figma / Lucidchart** | Prototipado rápido de interfaces y modelado estructural de procesos. | Planes de uso educativo para diseño técnico. |

### 

### **9.6 Directrices de Seguridad y Distribución en Repositorios**

Para garantizar el cumplimiento ético y técnico durante el ciclo de vida del proyecto en **CodeFactory 2026-1**, el código alojado en Azure y GitHub estará sujeto a los siguientes controles obligatorios:

1. **Gobernanza de Secretos (Sanitización):** Queda terminantemente prohibido realizar *commits* que expongan contraseñas de bases de datos, firmas privadas de tokens JWT o credenciales de servicios. Toda configuración sensible se inyectará dinámicamente mediante variables de entorno (.env).  
2. **Control de Cambios Críticos:** Las modificaciones aplicadas sobre las reglas de negocio del Sprint 3 (alertas de tope presupuestal y algoritmos de recomendación) requerirán auditoría previa mediante *Pull Requests* firmados por el área de calidad del equipo.  
3. **Preservación de Trazabilidad:** Las ramificaciones o adaptaciones del código con fines de investigación técnica deberán conservar un enlace explícito a esta Wiki como fuente primaria de la arquitectura.

### **9.7 Conclusión Operativa del Licenciamiento**

La implementación de este esquema dual de licenciamiento confiere un blindaje profesional y formal a la Aplicación de Gestión Financiera Personal. Al segregar de forma inteligente la flexibilidad del código fuente (vía Licencia MIT) de la rigidez de los modelos conceptuales de negocio (vía Creative Commons BY-NC-ND), el equipo de desarrollo de **CodeFactory2026** resguarda el valor de su ingeniería frente a usos no autorizados.

Este marco legal no solo da cumplimiento a los requerimientos de entrega, sino que define de manera clara los cimientos normativos para una eventual evolución de la plataforma hacia un modelo de producción o comercialización real.




##  **Bibliografía**

RedCups (s.f.). Metodología del análisis sistémico de sensibilidad (MASS).

Vester, F. (2008). Sensitivity Model Prof. Vester®.

Ortegón, E.; Pacheco, J.F.; Prieto, A. (2005). Metodología del marco lógico.

[image1]: media/image_1.png

[image2]: media/image_2.png

[image3]: media/image_3.png

[image4]: media/image_4.png

[iniciar_sesion]: media/Iniciar_sesion.png

[image6]: media/image_5.png

[image7]: media/image_6.png

[image8]: media/image_7.png

[image9]: media/image_8.png

[image10]: media/image_7.png

[image11]: media/image_10.png

[creacion_presupuesto]: media/Creacion_presupuesto.png 

[sistema_alertas]: media/Alertas.png 

[notificaciones]: media/Notificaciones_preventivas.png

[ajustes_texto]: media/Ajuste_texto.png

[image16]: media/image_11.png

[image17]: media/image_12.png

[image18]: media/image_13.png

[image19]: media/image_14.png

[image20]: media/image_15.png

[image21]: media/image_16.png

[transacciones_registradas]: media/transacciones_registradas.png //Descripción

[editar_categoria]: media/editar_categoria.png

[eliminar_transaccion]: media/eliminar_transaccion.png

[crear_presupuesto]: media/crear_presupuesto.png

[asignacion_categoria]: media/asignacion_por_categoria.png

[editar_presupuesto]: media/editar_presupuesto.png

[eliminar_presupuesto]: media/eliminar_presupuesto.png

[estado_presupuestal]: media/estado_presupuestal.png

[image30]: media/image_17.jpg

[image31]: media/image_18.png

[image32]: media/image_19.png

[image33]: media/image_20.png

[image34]: media/Caja_Negra.png

