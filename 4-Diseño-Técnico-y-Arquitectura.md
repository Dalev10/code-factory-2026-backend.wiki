# Diseño Técnico y Arquitectura

## Arquitectura del Sistema

> <img src="./media/image19.jpg" style="width:5.80729in;height:3.70833in" />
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

> <img src="./media/image21.png" style="width:6.1378in;height:3.875in" />
>
> ***Image.17.** Ilustración del diseño arquitectónico basado en capas, donde se separan dominio, aplicación e infraestructura, destacando la organización y responsabilidades de cada nivel.*

2.  **Distribución en la Infraestructura Tecnológica**

La disposición de los componentes de software sobre la infraestructura física y lógica ha sido diseñada bajo criterios de ortogonalidad y paridad de entornos.

**Justificación del Stack Tecnológico**

| **Componente** | **Tecnología** | **Justificación** |
|----|----|----|
| **Runtime de Ejecución** | Java 21 (LTS) | El uso de la versión *Long Term Support* garantiza estabilidad. El empleo de "records" para los comandos de aplicación minimiza el estado mutable y el código redundante (*boilerplate*), favoreciendo la inmutabilidad de los datos en tránsito. |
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

> <img src="./media/image3.png" style="width:6.1378in;height:7.73611in" />
>
> ***Image.17.** Diagrama de clases que representa la estructura estática del sistema, mostrando las entidades principales (Usuario, Categoría y Transacción), sus atributos, métodos y las relaciones entre ellas, incluyendo la clasificación de categorías mediante un tipo enumerado.*
>
> <img src="./media/image1.png" style="width:6.1378in;height:1.09722in" />
>
> ***Image.18.** Diagrama de arquitectura basado en el patrón hexagonal (puertos y adaptadores), donde el núcleo de la aplicación (dominio y casos de uso) se mantiene aislado de los detalles externos. El sistema interactúa con el exterior a través de puertos (interfaces) y adaptadores (implementaciones concretas), permitiendo un bajo acoplamiento, mayor mantenibilidad y facilidad para cambiar tecnologías sin afectar la lógica de negocio.*
>
> [*Enlace al diagrama de clases*](https://drive.google.com/file/d/1iPkTXtf_k5X_6Io_V5x4Q_sCtjGMkAWb/view?usp=sharing)

