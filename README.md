# 🗺️ Mapa Interactivo UC Temuco

Sistema de navegación y orientación interactivo para el campus de la Universidad Católica de Temuco, con visualización 2D y vistas panorámicas 360°.

---

## 📋 Información del Proyecto

**Universidad:** Universidad Católica de Temuco  
**Curso:** [Desarrollo y diseño de software]  
**Profesor:** [Cristian Iglesias]  
**Fecha:** Octubre 2025
**Versión:** 1.0

---

## 👥 Equipo de Desarrollo

| Nombre | Rol | Email | GitHub |
|--------|-----|-------|--------|
| [Marcos Godoy] | Dev Lead y Diseñador UML | mgodoy2025@alu.uct.cl | @Marcos0o0 |
| [Alvaro Sandoval] | Fotografo y Analista de requisitos | asandoval2025@alu.uct.cl | @Alvaro-Sandovvval |
| [Martin Valdebenito] | Desarrollador Full-Stack | mvaldebenito2025@alu.uct.cl | @xroMartin1 |
| [Vicente Ortiz] | Desarrollador Front-End | vortiz2025@alu.uct.cl | @vicentemauricio2002-sudo |

---

## 🎯 Descripción del Proyecto

El Mapa Interactivo UC Temuco es una aplicación web que permite a estudiantes, funcionarios y visitantes navegar eficientemente por el campus universitario. Ofrece tres modos de visualización:

- **🌍 Vista 2D:** Mapa estilo Google Maps con marcadores interactivos
- **📸 Vista 360°:** Panoramas inmersivos de edificios clave

### Funcionalidades Principales

1. **Búsqueda inteligente** de edificios y servicios
2. **Información detallada** de edificios, aulas y servicios
3. **Múltiples vistas** intercambiables (2D/360°)

---

## 🏗️ Arquitectura del Sistema

### Stack Tecnológico

#### Frontend
- Astro
- Leaflet 1.9 (Mapas 2D)
- Pannellum 2.5 (Vista 360°)
- Tailwind CSS 4

#### Backend (A futuro)
- Base de datos MySQL

---

## 📁 Estructura del Repositorio

```
mapa-uc-temuco/
│
├── README.md                          # Este archivo
├── requirements.md                    # Documento de requisitos funcionales
├── implementation_plan.md             # Plan de implementación detallado
├── repo_url.txt                       # URL del repositorio
│
├── diagrams/                          # Diagramas UML
│   ├── usecases.puml                  # Diagrama de casos de uso (PlantUML)
│   ├── usecases.png                   # Exportación PNG del diagrama de casos de uso
│   ├── classes.puml                   # Diagrama de clases (PlantUML)
│   └── classes.png                    # Exportación PNG del diagrama de clases
│
├── slides/                            # Presentación
    └── presentation.pdf               # Slide deck para exposición
```

---

## 🚀 Instalación y Ejecución

### Prerrequisitos

- Node.js 18+

### Opción 1: Instalación Local

```bash
# Clonar el repositorio
git clone https://github.com/marcos0o0/uct-map-web.git
cd UCT-Map-Web

# Instalar dependencias
npm install

# Iniciar servidor web
npm run dev
```

La aplicación estará disponible en:
- http://localhost:4321

---

## 📊 Documentación Técnica

### Diagramas UML

Los diagramas están disponibles en la carpeta `/diagrams`:

1. **Diagrama de Casos de Uso** (`usecases.puml` / `usecases.png`)
   - Muestra actores: Estudiante, Funcionario, Administrador
   - 13 casos de uso principales
   - Relaciones include/extend

2. **Diagrama de Clases** (`classes.puml` / `classes.png`)
   - 8 clases principales con atributos y métodos
   - Relaciones de herencia, composición y asociación
   - Cardinalidades especificadas

### Documentos de Diseño

- **requirements.md:** Requisitos funcionales detallados con especificación de casos de uso
- **implementation_plan.md:** Plan de implementación en 6 fases con tareas, estimaciones y cronograma

---

## 🗺️ Roadmap

### Fase 1: Interfaz (✅ Completada)

### Fase 2: Vista de mapas (✅ Completada )
- Vista 2D con Leaflet
- Vista 360° con Pannellum

### Fase 3: Búsqueda y Navegación (📅 Planificada)
- Motor de búsqueda

### Fase 4: Testing y Deploy (📅 Planificada)
- Testing completo
- Optimización
- Despliegue en producción

---

## 📝 Casos de Uso Implementados

| ID | Caso de Uso | Estado |
|----|-------------|--------|
| CU-01 | Ver Mapa General | 📅 Planificado |
| CU-02 | Buscar Edificio | 📅 Planificado |
| CU-03 | Ver Detalles de Edificio | 📅 Planificado |
| CU-04 | Cambiar Vista 2D/360° | 📅 Planificado |
| CU-05 | Buscar Servicios | 📅 Planificado |
| CU-06 | Ver Lista de Edificios | 📅 Planificado |

---

## 📄 Licencia

Este proyecto es desarrollado con fines académicos para la Universidad Católica de Temuco.

---

## 📚 Referencias

- [Leaflet Documentation](https://leafletjs.com/)
- [Tailwind Documentation] (https://tailwindcss.com/docs/installation/using-vite)
- [Astro Documentation](https://docs.astro.build/en/getting-started)
- [Panellum](https://pannellum.org/documentation/overview)

---

## 🙏 Agradecimientos

- [Cristian Iglesias] por la guía y supervisión del proyecto
- Comunidad de código abierto por las herramientas utilizadas

---

**Última actualización:** Octubre 2025