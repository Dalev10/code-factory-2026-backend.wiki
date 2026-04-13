# 🗺️ Mapa de Referencias - PGLI

## Interconexiones entre Módulos

Este documento muestra cómo se relacionan los diferentes módulos del proyecto y facilita la navegación.

---

## 📊 Flujo de Lectura Recomendado

```
┌─────────────────────────────────────────┐
│  1. Contexto y Objetivos                │
│  ├─ ¿Por qué existe el proyecto?        │
│  ├─ ¿Quién lo va a usar?                │
│  └─ ¿Qué se quiere lograr?              │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  2. Análisis del Problema               │
│  ├─ ¿Cuál es el problema real?          │
│  ├─ Análisis sistémico                  │
│  ├─ Modelo de datos (MER)               │
│  └─ Procesos del sistema (BPMN)         │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  3. Requerimientos y UX                 │
│  ├─ Historias de usuario                │
│  ├─ Criterios de aceptación             │
│  ├─ Diseño visual (mockups)             │
│  └─ Experiencia del usuario             │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  4. Diseño Técnico y Arquitectura       │
│  ├─ Stack tecnológico                   │
│  ├─ Arquitectura hexagonal              │
│  ├─ Estructura del código               │
│  └─ Diagramas de clases                 │
└─────────────────────────────────────────┘
```

---

## 🔗 Referencias Cruzadas

### Desde "Contexto y Objetivos" →

**Se vincula con:**
- **Análisis del Problema:** Los usuarios y objetivos identificados se analizan en profundidad
- **Requerimientos y UX:** Los objetivos se traducen en historias de usuario
- **Diseño Técnico:** Las necesidades guían las decisiones técnicas

**Conceptos clave:**
- Usuarios: Estudiantes, personas con ingresos variables, usuarios con baja educación financiera
- Objetivos: Registrar, analizar, controlar información financiera
- Alcance: MVP con funcionalidades básicas

---

### Desde "Análisis del Problema" →

**Depende de:**
- **Contexto y Objetivos:** Proporciona el marco de referencia

**Alimenta:**
- **Requerimientos y UX:** Los procesos BPMN se traducen en historias de usuario
- **Diseño Técnico:** El modelo MER define la estructura de datos

**Elementos clave:**
- Variables del sistema: BCF, BPla, BEF, ACons, BTec
- Diagrama MER: Entidades (User, Category, Transaction)
- Diagramas de procesos: 4 procesos principales + subprocesos

---

### Desde "Requerimientos y UX" →

**Depende de:**
- **Contexto y Objetivos:** Define el contexto de uso
- **Análisis del Problema:** Basa los requerimientos en los problemas identificados

**Alimenta:**
- **Diseño Técnico:** Las HU se implementan mediante casos de uso

**Elementos clave:**
- 5 historias de usuario principales (HU 1.1.1, HU 2.1.2, HU 3.1.1, HU 2.3.2, HU 2.2.2)
- Criterios de aceptación (8 escenarios por HU)
- Mockups: 5 interfaces principales

---

### Desde "Diseño Técnico y Arquitectura" →

**Depende de:**
- **Contexto y Objetivos:** Para entender los requisitos estratégicos
- **Análisis del Problema:** Para comprender el modelo de datos
- **Requerimientos y UX:** Para implementar los casos de uso

**Elementos clave:**
- Arquitectura: Hexagonal (Clean Architecture)
- Stack: Java 21, Spring Boot 3, PostgreSQL 16, Docker
- Módulos: Classification, Identity, Transaction

---

## 📋 Mapeo de Conceptos

### Usuarios (Contexto) → Historias de Usuario (Requerimientos)

| Usuario | Necesidad | Historia de Usuario |
|---------|-----------|----------------------|
| Usuario nuevo | Crear cuenta | HU 1.1.1 Crear cuenta |
| Usuario registrado | Registrar ingresos | HU 2.1.2 Registrar ingreso |
| Usuario registrado | Registrar gastos | HU 2.2.2 Registrar gasto |
| Usuario registrado | Ver categorías | HU 2.3.2 Ver categorías |
| Usuario registrado | Ver historial | HU 3.1.1 Ver historial |

---

### Procesos (Análisis) → Casos de Uso (Técnico)

| Proceso BPMN | Entidades | Casos de Uso | Stack |
|--------------|-----------|-------------|----|
| Crear cuenta | User | RegisterUserUseCase | Java, Spring |
| Registrar ingreso | Transaction, Category | RegisterIncomeUseCase | Java, Spring |
| Registrar gasto | Transaction, Category | RegisterExpenseUseCase | Java, Spring |
| Ver categorías | Category | ListCategoriesUseCase | Java, Spring |
| Ver historial | Transaction | ListTransactionsUseCase | Java, Spring |

---

### Problemas (Análisis) → Soluciones (Diseño)

| Problema | Variable | Solución Técnica | Módulo |
|----------|----------|------------------|--------|
| Bajo Control Financiero | BCF | Registro de transacciones | Transaction |
| Baja Educación Financiera | BEF | Interfaz intuitiva | UI/UX |
| Baja Planificación | BPla | Análisis de datos | Futuro |
| Alto Consumo Impulsivo | ACons | Alertas preventivas | Futuro |
| Bajo Soporte Tecnológico | BTec | Arquitectura escalable | Sistema completo |

---

## 🎯 Objetos del Dominio

Estos elementos aparecen en múltiples módulos:

### User (Usuario)
- **Mencionado en:** Contexto (perfil), Análisis (MER), Requerimientos (HU 1.1.1), Diseño (UserEntity)
- **Atributos:** id, nombre, apellido, email, contraseña

### Transaction (Transacción)
- **Mencionado en:** Contexto (objetivo), Análisis (MER, procesos), Requerimientos (HU 2.1.2, HU 2.2.2, HU 3.1.1), Diseño (TransactionEntity)
- **Atributos:** id, monto, tipo (ingreso/gasto), fecha, categoría, usuario

### Category (Categoría)
- **Mencionado en:** Análisis (procesos), Requerimientos (HU 2.3.2), Diseño (CategoryEntity)
- **Valores:** Alimentación, Transporte, Salud, Entretenimiento, Otros

---

## 📚 Recursos Externos Referenciados

| Recurso | Ubicación | Módulo |
|---------|-----------|--------|
| Google Doc BPMN | https://docs.google.com/document/d/... | Análisis del Problema |
| Miro - User Story Map | https://miro.com/app/board/uXjVGxgZfik=/ | Requerimientos y UX |
| Google Drive - Diagrama Clases | https://drive.google.com/file/d/1iPkTXtf_k5X_... | Diseño Técnico |

---

## 🔄 Ciclo de Desarrollo

```
Contexto → Análisis → Requerimientos → Diseño → Implementación
   ↑                                              ↓
   └──────────────────────────────────────────────┘
                 (Iteración y Refinamiento)
```

---

## 📖 Matriz de Trazabilidad

| Contexto | Análisis | Requerimientos | Diseño |
|----------|----------|--|----------|
| Objetivo: Registrar | Proceso: Crear Tx | HU: Registrar | UseCase: RegisterTx |
| Objetivo: Analizar | Matriz: Influencia | Criterios: Validación | Adapter: Persistence |
| Objetivo: Controlar | Proceso: Ver Histórico | Criterios: Performance | Controller: REST |

---

**Última Actualización:** 2026-04-12

**Nota:** Este mapa facilita la navegación y comprensión de cómo se relacionan los diferentes aspectos del proyecto.

