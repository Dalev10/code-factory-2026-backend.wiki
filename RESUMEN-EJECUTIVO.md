# 📊 Resumen Ejecutivo - PGLI

## Visión General del Proyecto

**PGLI (Plataforma de Gestión de Liquidez Individual)** es una aplicación web de gestión financiera personal diseñada para ayudar a usuarios a organizar, analizar y controlar su información económica de manera sencilla e intuitiva.

---

## 🎯 Propósito

Resolver la problemática generalizada de la **mala gestión de finanzas personales**, especialmente en personas con:
- Ingresos variables
- Poca educación financiera
- Ausencia de hábitos de control económico

---

## 👥 Usuarios Objetivo

- **Estudiantes** con presupuesto limitado
- **Jóvenes adultos** con ingresos variables
- **Personas** con baja educación financiera
- **Usuarios** que buscan mejorar su estabilidad económica

---

## ⚡ Funcionalidades Principales (MVP)

### Fase 1: Registro Financiero
- ✅ Crear cuenta de usuario
- ✅ Registrar ingresos
- ✅ Registrar gastos
- ✅ Clasificar transacciones por categorías

### Fase 2: Análisis de Datos
- ✅ Ver historial de transacciones
- ✅ Filtrar por tipo y categoría
- ✅ Cálculo automático de balances

### Fase 3: Control Preventivo
- 🔄 Generar alertas de gasto
- 🔄 Recomendaciones personalizadas
- 🔄 Análisis de hábitos de consumo

---

## 🏗️ Arquitectura Técnica

### Stack Tecnológico
| Componente | Tecnología |
|-----------|-----------|
| **Runtime** | Java 21 (LTS) |
| **Framework** | Spring Boot 3.x |
| **Base de Datos** | PostgreSQL 16 |
| **Infraestructura** | Docker & Docker Compose |

### Patrón Arquitectónico
- **Hexagonal Architecture (Clean Architecture)**
- **Domain-Driven Design (DDD)**
- **SOLID Principles**

### Módulos del Sistema
1. **Classification** - Gestión de categorías
2. **Identity** - Autenticación y usuarios
3. **Transaction** - Registro de transacciones
4. **Shared** - Configuración global y manejo de errores

---

## 📊 Modelo de Datos

### Entidades Principales
- **User** - Usuarios del sistema
- **Transaction** - Ingresos y gastos
- **Category** - Categorías predefinidas (Alimentación, Transporte, Salud, Entretenimiento, Otros)

---

## 📱 Interfaz de Usuario

### Pantallas Principales
1. **Registro e Inicio de Sesión** - Creación de cuenta y autenticación
2. **Dashboard** - Resumen de finanzas
3. **Registrar Ingreso** - Formulario para ingresos
4. **Registrar Gasto** - Formulario para gastos
5. **Historial de Transacciones** - Visualización de movimientos
6. **Categorías** - Lista de categorías disponibles

---

## 🔄 Flujos de Procesos Principales

### 1. Crear Cuenta
```
Usuario nuevo → Ingresa datos → Validación → Cuenta creada → Acceso al sistema
```

### 2. Registrar Transacción
```
Usuario → Selecciona tipo (ingreso/gasto) → Selecciona categoría → 
Ingresa monto y fecha → Validación → Se registra en BD
```

### 3. Ver Historial
```
Usuario → Accede a historial → Sistema carga transacciones → 
Opción de filtrar por tipo → Visualiza resultados
```

---

## 💡 Problemas que Resuelve

| Problema | Solución |
|----------|----------|
| Falta de control sobre ingresos/gastos | Registro centralizado de transacciones |
| Desconocimiento del estado económico | Dashboard con información consolidada |
| Gastos impulsivos | Categorización y análisis de hábitos |
| Mala planificación | Alertas y recomendaciones |
| Baja educación financiera | Interfaz intuitiva y educativa |

---

## 📈 Análisis Sistémico

El proyecto identifica 5 variables críticas del problema:

1. **Bajo Control Financiero (BCF)** ⭐ Variable más crítica
2. **Baja Educación Financiera (BEF)** 
3. **Baja Planificación (BPla)**
4. **Alto Consumo Impulsivo (ACons)**
5. **Bajo Soporte Tecnológico (BTec)** 🚀 Variable más activa

La solución interviene directamente en **BTec** y **BCF**, impactando indirectamente en las demás.

---

## 📋 Historias de Usuario (5 Principales)

| ID | Título | Prioridad |
|----|--------|-----------|
| HU 1.1.1 | Crear cuenta de usuario | 1 |
| HU 2.1.2 | Registrar monto de un ingreso | 1 |
| HU 2.2.2 | Registrar monto de un gasto | 1 |
| HU 2.3.2 | Ver categorías disponibles | 1 |
| HU 3.1.1 | Ver historial de transacciones | 1 |

---

## 🎨 Principios de Diseño

- **Minimalista** - Interfaz limpia y directa
- **Intuitivo** - Fácil de usar sin capacitación
- **Responsivo** - Funciona en mobile y desktop
- **Accesible** - Cumple estándares WCAG

---

## 🔐 Seguridad

- ✅ Contraseñas encriptadas con BCrypt
- ✅ Validación de datos de entrada
- ✅ CORS configurado
- ✅ Propiedades ACID en transacciones financieras

---

## 📊 Métricas de Rendimiento

| Métrica | Objetivo |
|---------|----------|
| Tiempo de carga | < 2 segundos |
| Carga de categorías | < 1 segundo |
| Disponibilidad | 99.9% uptime |
| Compatibilidad | Chrome, Firefox, Safari, Edge |

---

## 🚀 Roadmap

### Sprint 1 (Actual)
- ✅ Análisis y Diseño
- ✅ Setup de infraestructura
- ⏳ Implementación de base

### Sprint 2
- Desarrollo de módulos core
- Testing y QA

### Sprint 3
- Deployment y refinamiento
- Capacitación de usuarios

### Futuro
- Integraciones bancarias
- IA para recomendaciones
- Reportes avanzados

---

## 📊 Dependencias Clave

```
┌─────────────────────────────────────────────┐
│         Backend (Java/Spring)               │
├─────────────────────────────────────────────┤
│ • Authentication & Authorization            │
│ • Transaction Management                    │
│ • Category Management                       │
│ • Error Handling & Logging                  │
└────────────────┬────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────┐
│      Database (PostgreSQL)                  │
├─────────────────────────────────────────────┤
│ • Users Table                               │
│ • Transactions Table                        │
│ • Categories Table                          │
│ • Audit Logs                                │
└─────────────────────────────────────────────┘
```

---

## ✅ Criterios de Éxito

- [ ] Sistema funcional con 5 historias de usuario implementadas
- [ ] 95% de criterios de aceptación cumplidos
- [ ] Tiempo de respuesta < 2 segundos
- [ ] Cobertura de tests > 80%
- [ ] Documentación completa
- [ ] Deploy en entorno de producción

---

## 📞 Contacto y Referencias

**Equipo:** EBP09
- María Camila Cabarcas Berrío
- Cristian Sánchez García
- Anderson Valencia Bermúdez
- Diego Alejandro Vergara Ruiz

**Documentación Completa:**
- [Entrega Sprint 1 - A&D2 - V2026-1](./Entrega%20Sprint%201%20-%20A%26D2%20-%20V2026-1)

---

## 🔗 Recursos Externos

- **User Story Map:** [Miro Board](https://miro.com/app/board/uXjVGxgZfik=/?share_link_id=772810991770)
- **Diagrama de Clases:** [Google Drive](https://drive.google.com/file/d/1iPkTXtf_k5X_6Io_V5x4Q_sCtjGMkAWb/view?usp=sharing)
- **BPMN Diagrams:** [Google Doc](https://docs.google.com/document/d/1orwHoAggYt9_KA44YmrRZbshIrK3uyk-YLl7QSAOz-g/edit?usp=sharing)

---

**Estado del Proyecto:** 🟢 En Desarrollo

*Última actualización: 2026-04-12*

