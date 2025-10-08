# 🗺️ Plan de Implementación  
## Mapa Interactivo UC Temuco  

**Fecha:** Octubre 2025  
**Versión:** 1.0  
**Duración Total:** 8 semanas  

---

## 👥 Equipo de Desarrollo

| Nombre | Rol | Email | GitHub |
|--------|-----|-------|--------|
| [Marcos Godoy] | **Dev Lead / Desarrollador Full-Stack** | mgodoy2025@alu.uct.cl | [@Marcos0o0](https://github.com/Marcos0o0) |
| [Alvaro Sandoval] | **Fotógrafo y Documentador** | asandoval2025@alu.uct.cl | [@Alvaro-Sandovvval](https://github.com/Alvaro-Sandovvval) |
| [Martin Valdebenito] | **Desarrollador Full-Stack** | mvaldebenito2025@alu.uct.cl | [@xroMartin1](https://github.com/xroMartin1) |
| [Vicente Ortiz] | **Desarrollador Front-End** | vortiz2025@alu.uct.cl | [@vicentemauricio2002-sudo](https://github.com/vicentemauricio2002-sudo) |

---

## 1. Resumen Ejecutivo

Este documento detalla el plan de implementación para el desarrollo del sistema de **Mapa Interactivo de la UC Temuco**.  
El proyecto se ejecutará en **5 fases principales durante 8 semanas**, siguiendo una **metodología ágil** con entregas incrementales.

---

## 2. Stack Tecnológico

### Stack

- **Framework:** Astro  
- **Mapas 2D:** Leaflet 1.9  
- **Vista 360°:** Pannellum 2.5  
- **Estilos:** Tailwind CSS 4  

---

## 4. Fases de Implementación

### **FASE 1: Estructura del Proyecto y Configuración Inicial (Semanas 1-2)**

**Objetivo:** Configurar la base del proyecto y definir la estructura visual y de componentes del mapa.

#### Tareas

| ID | Tarea | Responsable | Estimación | Prioridad |
|----|--------|--------------|-------------|------------|
| T1.1 | Configurar proyecto Astro y estructura inicial | Dev Lead | 6h | Alta |
| T1.2 | Integrar Tailwind CSS y componentes base | Front-End | 6h | Alta |
| T1.3 | Configurar Leaflet en el entorno del cliente | Full-Stack | 8h | Alta |
| T1.4 | Crear componentes base (header, footer, layout general) | Front-End | 8h | Alta |
| T1.5 | Crear diseño base del mapa y estilos iniciales | Front-End | 6h | Alta |
| T1.6 | Documentar estructura del proyecto y dependencias | Fotógrafo / Documentador | 4h | Media |

**Total estimado:** 38 horas (2 semanas)

**Entregables:**
- Proyecto Astro configurado  
- Integración de Leaflet y Tailwind CSS  
- Estructura de componentes base  
- Documentación técnica inicial  

---

### **FASE 2: Visualización del Mapa (Semanas 3-4)**

**Objetivo:** Implementar la visualización del mapa 2D y la vista 360° de forma funcional e interactiva.

#### Tareas

| ID | Tarea | Responsable | Estimación | Prioridad |
|----|--------|--------------|-------------|------------|
| T2.1 | Integrar Leaflet para mapa 2D | Full-Stack | 8h | Alta |
| T2.2 | Implementar marcadores interactivos en mapa 2D | Full-Stack | 6h | Alta |
| T2.3 | Integrar Pannellum para vista 360° | Full-Stack | 8h | Media |
| T2.4 | Crear componente de cambio de vista (2D / 360°) | Front-End | 4h | Alta |
| T2.5 | Implementar sistema de zoom y navegación | Front-End | 6h | Alta |
| T2.6 | Optimizar carga de recursos (lazy loading) | Dev Lead | 6h | Media |
| T2.7 | Pruebas de integración visual | Todos | 6h | Media |

**Total estimado:** 44 horas (2 semanas)

**Entregables:**
- Mapa 2D funcional  
- Vista 360° de edificios clave  
- Alternancia fluida entre vistas  

---

### **FASE 3: Búsqueda y Navegación (Semana 5)**

**Objetivo:** Implementar funcionalidades visuales de búsqueda y navegación dentro del mapa.

#### Tareas

| ID | Tarea | Responsable | Estimación | Prioridad |
|----|--------|--------------|-------------|------------|
| T3.1 | Crear barra de búsqueda con autocompletado (mock data) | Front-End | 6h | Alta |
| T3.2 | Implementar resaltado de edificio en resultados | Front-End | 4h | Alta |
| T3.3 | Crear panel de detalles del edificio seleccionado | Full-Stack | 6h | Alta |
| T3.4 | Crear filtros de búsqueda (servicios, facultad, piso) | Full-Stack | 6h | Media |
| T3.5 | Pruebas de funcionalidad de búsqueda | Todos | 4h | Media |

**Total estimado:** 26 horas (1 semana)

**Entregables:**
- Barra de búsqueda con autocompletado  
- Resaltado de resultados  
- Panel de información de edificios  

---

### **FASE 4: Testing, Optimización y Despliegue (Semanas 6-8)**

**Objetivo:** Asegurar la calidad visual y técnica del sistema, optimizar rendimiento y preparar el despliegue en entorno de demostración.

#### Tareas

| ID | Tarea | Responsable | Estimación | Prioridad |
|----|--------|--------------|-------------|------------|
| T4.1 | Ejecutar pruebas funcionales | Todos | 6h | Alta |
| T4.2 | Pruebas de usabilidad con usuarios | Dev Lead | 6h | Alta |
| T4.3 | Optimización de carga de assets (imágenes, 360°) | Dev Lead | 5h | Media |
| T4.4 | Preparar versión de demostración (build optimizado) | Dev Lead | 4h | Alta |
| T4.5 | Deploy del sitio estático en entorno público | Dev Lead | 4h | Alta |
| T4.6 | Monitoreo visual y corrección de bugs | Todos | 6h | Alta |
| T4.7 | Documentación final de usuario | Fotógrafo / Documentador | 4h | Media |

**Total estimado:** 35 horas (3 semanas)

**Entregables:**
- Sistema completamente testeado  
- Despliegue público funcional  
- Documentación de uso  
- Mapa optimizado y fluido  

---

## 5. Cronograma Detallado

| Semana | Fase | Hitos | Fecha Límite |
|--------|------|--------|---------------|
| 1-2 | Fase 1: Configuración | Proyecto Astro y mapa base | 22 oct 2025 |
| 3-4 | Fase 2: Visualización | Mapa 2D y vista 360° funcionales | 5 nov 2025 |
| 5 | Fase 3: Búsqueda | Búsqueda y navegación operativas | 12 nov 2025 |
| 6-8 | Fase 4: Testing | Despliegue final y documentación | 26 nov 2025 |

---

## 6. Criterios de Aceptación por Fase

### Fase 1
- ✅ Proyecto Astro funcional  
- ✅ Leaflet y Tailwind integrados  
- ✅ Componentes base creados  

### Fase 2
- ✅ Mapa 2D y vista 360° operativos  
- ✅ Cambio entre vistas 2D / 360°  
- ✅ Marcadores interactivos  

### Fase 3
- ✅ Búsqueda con autocompletado  
- ✅ Resaltado de edificios  
- ✅ Panel de detalles informativo  

### Fase 4
- ✅ Sistema optimizado y funcional  
- ✅ Despliegue sin errores visuales  
- ✅ Carga del mapa <3 segundos  

---

## 7. Gestión de Riesgos

| Riesgo | Probabilidad | Impacto | Mitigación | Responsable |
|--------|---------------|----------|-------------|--------------|
| Problemas con Pannellum (vista 360°) | Media | Medio | Realizar pruebas anticipadas | Dev Lead |
| Recursos pesados (imágenes panorámicas) | Media | Medio | Lazy loading y compresión | Dev Lead |
| Retrasos en diseño visual | Media | Medio | Revisión semanal y priorización | Dev Lead |
| Bugs visuales en distintos navegadores | Media | Medio | Pruebas en navegadores principales | Todos |

---

## 8. Métricas de Éxito

- **Tiempo de carga del mapa:** <3 segundos  
- **Interactividad fluida en vistas 2D/360°**  
- **Satisfacción del usuario:** >4/5  
- **Bugs visuales críticos:** 0  

---

## 9. Próximos Pasos Post-Lanzamiento

1. Recopilar feedback de usuarios durante las primeras semanas  
2. Optimizar rendimiento en dispositivos móviles  
3. Agregar más edificios y puntos de interés  
4. Incluir animaciones de eventos y horarios  
5. Considerar versión móvil nativa (React Native o Flutter)  

---
