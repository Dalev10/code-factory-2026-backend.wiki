# 📚 Estructura de la Wiki - PGLI

## Descripción General

La presente wiki documenta de forma integral el proyecto **PGLI (Plataforma de Gestión de Liquidez Individual)**, una aplicación de gestión financiera personal con enfoque preventivo.

El documento original ha sido dividido en **4 módulos principales**, cada uno disponible como una página independiente, manteniendo la estructura original del proyecto, incluyendo todas las referencias a imágenes, tablas y diagramas.

---

## 📂 Estructura de Módulos

### 1️⃣ [Contexto y Objetivos](./1-Contexto-y-Objetivos)

**Contenido:**
- Propósito del Proyecto
- Usuarios e Interesados (Perfil, Necesidades, Obstáculos)
- Objetivos del Sistema y Alcance del Módulo
- Visión del Producto

**Relevancia:** Proporciona el contexto estratégico y los objetivos que guían todo el desarrollo del sistema.

---

### 2️⃣ [Análisis del Problema](./2-Analisis-del-Problema)

**Contenido:**
- Problemas principales identificados
- Análisis sistémico de la situación problemática
- Matriz de Influencia y Análisis de Variables
- Modelo Conceptual (Diagrama MER)
- Diagramas de Casos de Uso
- Diagramas de Procesos (BPMN):
  - Crear cuenta / Registrarse
  - Registrar transacción de gasto
  - Asignar categoría a una transacción
  - Registrar transacción de ingreso
  - Ver historial de transacciones

**Relevancia:** Desglosa la problemática de la gestión financiera personal y propone una solución estructurada basada en análisis sistémico.

---

### 3️⃣ [Requerimientos y Experiencia de Usuario](./3-Requerimientos-y-Experiencia-de-Usuario)

**Contenido:**
- User Story Mapping
- Historias de Usuario con Criterios de Aceptación:
  - HU 1.1.1: Crear cuenta de usuario
  - HU 2.1.2: Registrar monto de un ingreso
  - HU 3.1.1: Ver historial de transacciones
  - HU 2.3.2: Ver categorías disponibles
  - HU 2.2.2: Registrar monto de un gasto
- Mockups y Diseño Gráfico aplicando UI/UX
- Referencias a Figma y prototipos interactivos

**Relevancia:** Define los requerimientos funcionales desde la perspectiva del usuario y muestra la interfaz visual propuesta.

---

### 4️⃣ [Diseño Técnico y Arquitectura](./4-Diseño-Técnico-y-Arquitectura)

**Contenido:**
- Arquitectura del Sistema (Arquitectura Hexagonal)
- Distribución de Componentes por Capas
- Stack Tecnológico:
  - Java 21 (LTS)
  - Spring Boot 3.x
  - PostgreSQL 16
  - Docker & Docker Compose
- Decisiones de Diseño:
  - Desacoplamiento y Modularización de Dominios
  - Gobernanza de API (OpenAPI/Swagger)
  - Resiliencia y Gestión de Excepciones
- Estructura del Proyecto (Tabla de Capas, Módulos y Archivos)
- Diseño Estático - Diagrama de Clases

**Relevancia:** Proporciona la visión técnica y arquitectónica del proyecto para desarrolladores y arquitectos.

---

## 📊 Recursos Visuales

Todas las imágenes, tablas y diagramas se encuentran en la carpeta `./media/` y son referenciadas correctamente en cada módulo:

- **Imágenes de Análisis:** image6.png, image13.png, image10.png
- **Diagramas MER:** image18.png
- **Diagramas de Casos de Uso:** image20.png
- **Diagramas de Procesos:** image16.png, image7.png, image9.png, image14.png, image4.png, image15.png
- **Mockups y Diseño:** image12.png, image2.png, image11.png, image8.png, image17.png, image22.png
- **Arquitectura:** image19.jpg, image21.png, image3.png, image1.png

---

## 🔗 Navegación Rápida

- **[Home](./Home)** - Página principal
- **[Entrega Sprint 1 - Documento Original](./Entrega%20Sprint%201%20-%20A%26D2%20-%20V2026-1)** - Documento completo sin dividir
- **[PGLI - Información General](./PGLI--(-Plataforma-de-Gestión-de-Liquidez-Individual))** - Detalles del proyecto

---

## 📝 Notas Importantes

1. **Estructura Modular:** Cada página puede consultarse de forma independiente sin perder contexto.
2. **Referencias Cruzadas:** Se mantienen los links originales a recursos externos (Miro, Google Drive, etc.).
3. **Imágenes:** Todas las referencias a imágenes han sido actualizadas a rutas relativas (`./media/`).
4. **Compatibilidad:** La estructura respeta el formato Markdown estándar de GitHub Wiki.

---

## 🎯 Cómo Usar Esta Wiki

1. **Para Contexto Inicial:** Comienza con [Contexto y Objetivos](./1-Contexto-y-Objetivos)
2. **Para Entender el Problema:** Revisa [Análisis del Problema](./2-Analisis-del-Problema)
3. **Para Ver Requerimientos:** Consulta [Requerimientos y Experiencia de Usuario](./3-Requerimientos-y-Experiencia-de-Usuario)
4. **Para Implementación:** Lee [Diseño Técnico y Arquitectura](./4-Diseño-Técnico-y-Arquitectura)

---

**Última Actualización:** 2026-04-12

**Equipo:** EBP09
- María Camila Cabarcas Berrío (1000899809)
- Cristian Sánchez García (1020108044)
- Anderson Valencia Bermúdez (1000869230)
- Diego Alejandro Vergara Ruiz (1052412265)

