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

<img src="./media/image6.png" style="width:6.1378in;height:3.61111in" />

***Tabla.1.** Tabla de análisis de afinidad que clasifica los principales factores de riesgo y comportamiento del usuario según su impacto en el sistema, priorizándolos por grado de afinidad y justificando su influencia en la confiabilidad, adopción y precisión de la información financiera.*

<img src="./media/image13.png" style="width:6.1378in;height:3.26389in" />

***Tabla.2.** Tabla de priorización de asignación de prioridades que organiza las categorías identificadas según su nivel de importancia dentro del sistema, acompañadas de una justificación técnica que explica su impacto en la validez del balance financiero, la diferenciación del producto y la evolución funcional de la aplicación.*

**Matriz de Influencia**

Se analiza la relación entre variables mediante la escala:

0 = Influencia nula
1 = Influencia mínima
2 = Influencia media
3 = Influencia máxima

<img src="./media/image10.png" style="width:6.1378in;height:2.79167in" />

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

> <img src="./media/image18.png" style="width:6.76042in;height:4.00659in" alt="El diagrama MER muestra la estructura de la base de datos del sistema, incluyendo entidades, atributos y relaciones necesarias para gestionar la información financiera de los usuarios. " />

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"></th>
</tr>
<tr>
<th style="text-align: left;"><p><em><strong>Image.1</strong>. El diagrama MER muestra la estructura de la base de datos del sistema, incluyendo entidades,</p>
<p>atributos y relaciones necesarias para gestionar la información financiera de los usuarios.</em></p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

## Diagramas de Casos de Uso

<img src="./media/image20.png" style="width:2.52482in;height:7.83315in" />

> ***Imag.2**. Los diagramas representan las principales interacciones del usuario con el sistema, incluyendo autenticación,*
>
> registro de transacciones y consulta del historial financiero.

## Diagrama de Procesos

A cada historia de usuario se le implementó su diagrama de procesos, hay algunos que cuentan con subprocesos, e incluso la historia de usuario "Ver categorías disponibles" es un subproceso de las historias de usuario "Registrar una transacción de ingreso/gasto".

1.  Crear cuenta\
    \
    <img src="./media/image16.png" style="width:6.1378in;height:3.09722in" />

***Imag.3**. El diagrama muestra el proceso de inicio de sesión del usuario, incluyendo la validación de credenciales y las posibles respuestas del sistema en caso de éxito o error.*

1.1. Registrarse

<img src="./media/image7.png" style="width:6.1378in;height:3.375in" />

***Image.4.** El diagrama muestra el proceso de registro de usuario, incluyendo el ingreso de datos, su validación y la confirmación o notificación de error por parte del sistema.*

2.  Registrar transacción de gasto

<img src="./media/image9.png" style="width:6.1378in;height:3.125in" />

***Image.5.** El diagrama muestra el proceso de registro de gastos, incluyendo el ingreso de los datos, su validación y la confirmación o notificación de error por parte del sistema.*

2.1. Asignar categoría a una transacción

<img src="./media/image14.png" style="width:6.1378in;height:4.80556in" />

***Image.6**. El diagrama muestra el proceso de asignación de categoría a una transacción, incluyendo la selección de la categoría y la actualización de la información por parte del sistema.*

3.  Registrar transacción de ingreso

<img src="./media/image4.png" style="width:6.1378in;height:3.11111in" />

***Image.7.** El diagrama muestra el proceso de registro de ingresos, incluyendo el ingreso de los datos, su validación y la confirmación o notificación de error por parte del sistema.*

3.1. Asignar categoría a una transacción

<img src="./media/image14.png" style="width:6.1378in;height:4.80556in" />

***Image.8.** El flujo inicia cuando el usuario abre la lista de categorías, luego el sistema carga las categorías disponibles. Después, el usuario selecciona la categoría más adecuada, y el proceso finaliza.*

4.  Ver historial de transacciones

<img src="./media/image15.png" style="width:6.1378in;height:4.59722in" />

***Image.9.** El proceso inicia cuando el sistema carga todas las transacciones. Luego, el usuario visualiza todas las transacciones y decide el tipo de transacción a filtrar. Finalmente, el sistema muestra las transacciones filtradas y el proceso termina.*

Link de BPMN (Word): [https://docs.google.com/document/d/1orwHoAggYt9_KA44YmrRZbshIrK3uyk-YLl7QSAOz-g/edit?usp=sharing](https://docs.google.com/document/d/1orwHoAggYt9_KA44YmrRZbshIrK3uyk-YLl7QSAOz-g/edit?usp=sharing)

