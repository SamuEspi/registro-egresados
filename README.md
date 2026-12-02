# Registro y Seguimiento de Egresados (Proyectos 3)

Aplicación web integral para la gestión, vinculación académica y seguimiento profesional de graduados universitarios, desarrollada con base en la especificación de requerimientos de **Proyectos 3**.

---

## 📋 Requerimientos y Cobertura del Sistema

### 1. Actores Soportados
- **Egresado**: Registro, autogestión de perfil académico/profesional, respuesta a encuestas de seguimiento y control de privacidad sobre el directorio.
- **Administrador Institucional**: Validación y verificación de solicitudes de egresados para garantizar la integridad institucional del directorio.
- **Coordinador Académico**: Monitoreo de indicadores estadísticos, tasas de inserción laboral y pertinencia de los planes de estudio.

### 2. Módulos Implementados
1. **Registro de Egresados**: Captura de datos personales, contacto, carrera, cohorte y autorización de tratamiento en directorio.
2. **Verificación Institucional**: Bandeja de validación de registros (aprobación/rechazo/reapertura).
3. **Actualización de Perfil Académico y Profesional**: Registro de tesis, honores, empresa, cargo actual, sector, rango salarial, competencias clave y enlaces profesionales (LinkedIn).
4. **Clasificación por Promoción y Carrera**: Filtros multi-criterio y búsqueda instantánea por palabras clave o competencias.
5. **Consulta de Directorio Autorizado**: Listado de egresados validados que dieron su consentimiento para redes de contacto y reclutamiento.
6. **Encuestas de Seguimiento**: Instrumento de evaluación de tiempo para el primer empleo, satisfacción de expectativas y pertinencia curricular.
7. **Indicadores Estadísticos**: Tablero con KPIs y gráficos dinámicos (Chart.js) para toma de decisiones y reportes descargables/imprimibles.

### 3. Flujo Operativo Completo
$$\text{Registro} \longrightarrow \text{Verificación} \longrightarrow \text{Actualización} \longrightarrow \text{Seguimiento} \longrightarrow \text{Reportes}$$

---

## 🚀 Cómo Ejecutar la Aplicación

1. **En línea (GitHub Pages):** Abre el enlace público configurado en *Settings → Pages* del repositorio.
2. **En local:** Descarga o clona el repositorio y abre el archivo [index.html](./index.html) en cualquier navegador web moderno (Chrome, Edge, Firefox, Safari).
3. Utiliza el selector superior de **Rol activo** para alternar entre las vistas de **Egresado**, **Administrador Institucional** y **Coordinador Académico**.
4. Los datos se persisten localmente en el navegador mediante `localStorage`.
