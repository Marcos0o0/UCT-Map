# Documento de Requisitos Funcionales
## Mapa Interactivo UC Temuco

**Fecha:** Octubre 2025  
**Versión:** 1.0  
**Equipo:** [Marcos Godoy, Martin Valdebenito, Vicente Ortin, Alvaro Sandoval]

---

## 1. Scope (Alcance)

### 1.1 Propósito del Sistema
Desarrollar una aplicación web interactiva que permita a la comunidad universitaria de la UC Temuco orientarse y navegar eficientemente dentro del campus, proporcionando información actualizada sobre edificios, aulas y servicios disponibles.

### 1.2 Usuarios Objetivo
- **Estudiantes:** Personas matriculadas en la universidad que necesitan ubicar aulas, bibliotecas y servicios.
- **Funcionarios:** Personal administrativo y docente que requiere localizar oficinas, departamentos y salas.
- **Visitantes:** Personas externas que visitan el campus y necesitan orientación.
- **Administradores:** Personal técnico encargado de mantener actualizada la información del sistema.

### 1.3 Funcionalidades Principales (Core Features)

1. **Visualización Interactiva del Campus**
   - Mapa 2D estilo Google Maps
   - Vistas panorámicas 360°

2. **Búsqueda y Localización**
   - Búsqueda de edificios por nombre o código
   - Localización de servicios (cafeterías, bibliotecas, baños)

3. **Información Detallada**
   - Detalles de edificios (horarios, servicios, accesibilidad)
   - Horarios de servicios

---

## 2. Actores del Sistema

| Actor | Descripción | Responsabilidades |
|-------|-------------|-------------------|
| **Estudiante** | Usuario estudiante de la universidad | - Buscar edificios y aulas<br>- Visualizar el mapa<br>- Consultar servicios disponibles |
| **Funcionario** | Personal administrativo o docente | - Buscar oficinas y departamentos<br>- Localizar salas de reuniones<br>- Navegar por el campus<br>- Consultar información de instalaciones |
| **Administrador** | Personal técnico del sistema | - Agregar, modificar y eliminar edificios<br>- Gestionar información de servicios<br>- Actualizar mapas y ubicaciones<br>- Cargar imágenes y contenido multimedia |

---

## 3. Casos de Uso

### 3.1 Tabla de Casos de Uso

| ID | Caso de Uso | Actor(es) | Prioridad | Descripción Breve |
|----|-------------|-----------|-----------|-------------------|
| CU-01 | Ver Mapa General | Estudiante, Funcionario | Alta | Visualizar el campus completo con opciones de vista 2D o 360° |
| CU-02 | Buscar Edificio | Estudiante, Funcionario | Alta | Localizar un edificio específico por nombre, código o características |
| CU-03 | Ver Detalles de Edificio | Estudiante, Funcionario | Alta | Consultar información detallada: horarios, servicios, accesibilidad |
| CU-04 | Cambiar Vista (2D/360°) | Estudiante, Funcionario | Media | Alternar entre diferentes modos de visualización del mapa |
| CU-05 | Buscar Servicios | Estudiante, Funcionario | Media | Localizar servicios específicos (cafetería, biblioteca, baños, etc.) |
| CU-06 | Ver Lista de Edificios | Estudiante, Funcionario | Media | Consultar catálogo completo de edificios del campus |

### 3.2 Especificación Detallada de Casos de Uso Principales

#### CU-01: Ver Mapa General

**Objetivo:** Permitir al usuario visualizar el campus completo de manera interactiva.

**Precondiciones:**
- El usuario ha accedido a la aplicación
- Existe información de edificios en el sistema

**Postcondiciones:**
- El mapa se muestra con todos los edificios disponibles
- El usuario puede interactuar con el mapa (zoom, desplazamiento)

**Flujo Principal:**
1. El usuario accede a la página principal de la aplicación
2. El sistema carga y muestra el mapa del campus en vista 2D por defecto
3. El sistema muestra todos los edificios como marcadores en el mapa
4. El usuario puede hacer zoom, desplazarse y hacer clic en edificios
5. El sistema responde a las interacciones del usuario

**Flujo Alternativo 1 - Cambio de Vista:**
- En el paso 2, el usuario puede seleccionar vista 360°
- El sistema renderiza el mapa en el modo seleccionado

---

#### CU-02: Buscar Edificio

**Objetivo:** Permitir al usuario encontrar un edificio específico mediante búsqueda.

**Precondiciones:**
- El usuario está en la vista del mapa
- Existen edificios registrados en el sistema

**Postcondiciones:**
- El edificio encontrado se resalta en el mapa
- Se muestra información básica del edificio

**Flujo Principal:**
1. El usuario ingresa un término de búsqueda (nombre o código del edificio)
2. El sistema busca coincidencias en tiempo real
3. El sistema muestra una lista de resultados coincidentes
4. El usuario selecciona un edificio de la lista
5. El sistema centra el mapa en el edificio seleccionado y lo resalta
6. El sistema muestra un panel con información básica del edificio

**Flujo Alternativo 1 - Sin Resultados:**
- En el paso 3, si no hay coincidencias, el sistema muestra mensaje "No se encontraron edificios"
- El usuario puede modificar su búsqueda

---

## 4. Requisitos No Funcionales

### 4.1 Usabilidad
- La interfaz debe ser intuitiva y no requerir capacitación previa
- El tiempo de aprendizaje para funciones básicas no debe exceder 5 minutos
- La aplicación debe ser responsive (funcionar en móviles, tablets y desktop)

### 4.2 Rendimiento
- El mapa debe cargar en menos de 3 segundos con conexión estándar
- La búsqueda debe mostrar resultados en menos de 2 segundos
- El sistema debe soportar al menos 50 usuarios simultáneos

### 4.3 Disponibilidad
- El sistema debe tener disponibilidad del 99% durante horario académico

### 4.4 Compatibilidad
- Soporte para navegadores: Chrome, Firefox, Safari, Edge (últimas 2 versiones)
- Funcionalidad completa en dispositivos iOS y Android

---

## 5. Restricciones y Suposiciones

### 5.1 Restricciones
- El proyecto debe completarse en 8 semanas
- Dependencia de datos geográficos precisos del campus

### 5.2 Suposiciones
- Habrá acceso a imágenes de edificios y espacios
- Los usuarios tienen acceso a internet en el campus