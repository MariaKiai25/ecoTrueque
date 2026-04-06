# 📄 Alcance del Proyecto ecoTrueque

## 🎯 Resumen Ejecutivo

**Nombre del Proyecto:** ecoTrueque - Plataforma de Economía Circular Universitaria

**Institución:** Politécnico Colombiano Jaime Isaza Cadavid - Sede Poblado

**Objetivo General:**  
Desarrollar una plataforma web de economía circular que digitalice y potencie el intercambio sostenible de libros, ropa, juguetes y material académico entre la comunidad del Politécnico, integrando los puntos físicos existentes (ludoteca y estanterías de intercambio) en un ecosistema híbrido digital-presencial.

**Alineación ODS:**  
Este proyecto contribuye directamente al **ODS 12: Producción y Consumo Responsables**, promoviendo la reutilización de recursos y la reducción de residuos en el entorno universitario.

---

## 🌟 Propuesta de Valor

### Problema Identificado
- Estudiantes tienen artículos en buen estado que ya no utilizan (libros de semestres anteriores, ropa, juguetes)
- Existe necesidad real de estos artículos por otros estudiantes que no pueden costearlos nuevos
- Los puntos físicos de intercambio existentes tienen bajo impacto por falta de visibilidad
- No hay un canal digital confiable y seguro para coordinar intercambios dentro del campus

### Solución Propuesta
Una plataforma web **exclusiva para la comunidad del Politécnico** que:

1. **Digitaliza el catálogo:** Permite ver todos los artículos disponibles de forma organizada
2. **Facilita la comunicación:** Sistema de mensajería integrado para coordinar entregas
3. **Garantiza seguridad:** Solo usuarios con correo institucional @elpoli.edu.co
4. **Integra espacio físico:** Los puntos del campus son parte del flujo de intercambio
5. **Mide el impacto:** Estadísticas de sostenibilidad (CO2 ahorrado, artículos rescatados)

### Diferenciador Clave
A diferencia de apps genéricas como Facebook Marketplace o Mercado Libre, **ecoTrueque**:
- ✅ Es un círculo cerrado y seguro (solo comunidad del Politécnico)
- ✅ No involucra dinero, solo intercambio directo
- ✅ Integra puntos físicos conocidos y seguros del campus
- ✅ Mide y visibiliza el impacto ambiental positivo

---

## 📋 Objetivos Funcionales

### OF1: Gestión de Identidad
- Registro obligatorio con correo institucional @elpoli.edu.co
- Autenticación segura (JWT)
- Perfiles públicos con sistema de calificación (reputación)
- Validación de correo para activar cuenta

### OF2: Catálogo Digital Colaborativo
- Publicación de artículos con metadatos específicos:
  - Categoría (Libro, Ropa, Juguete, Material Académico, etc.)
  - Estado (Nuevo, Usado, Aceptable)
  - Descripción detallada
  - Fotos (hasta 3 por producto)
  - Punto de entrega sugerido
- Búsqueda y filtrado avanzado
- Vista pública del catálogo (sin necesidad de login)
- Solicitud de intercambio (requiere login)

### OF3: Módulo de Demandas (Necesidades)
- Publicación de "Busco..." para artículos específicos
- Ejemplo: *"Busco el libro de Cálculo de Stewart (9ª edición)"*
- Sistema de respuestas: usuarios con el artículo pueden ofrecerlo directamente
- Notificación al creador de la demanda cuando alguien responde

### OF4: Sistema de Match y Gestión de Intercambios
- Solicitud formal de intercambio sobre un producto
- Notificación al dueño del producto
- Flujo de aceptación/rechazo
- Coordinación de fecha, hora y punto de encuentro mediante mensajería
- Confirmación de intercambio completado por ambas partes
- Sistema de calificación mutua (obligatorio)

### OF5: Vinculación de Puntos Físicos
- Catálogo de puntos de intercambio en el campus:
  - 📚 Kiosko Lector
  - 📖 Biblioteca
  - ☕ Cafetería Principal
  - 🏢 Edificio Principal P44
  - ⚽ Zona Deportiva
  - 🎭 Auditorio/Ludoteca
- Selección de punto sugerido al publicar producto
- Mapa interactivo de puntos disponibles
- Indicadores de puntos más utilizados

### OF6: Mensajería Interna
- Chat directo entre usuarios
- Contexto de intercambio (producto relacionado)
- Notificaciones de nuevos mensajes
- Historial de conversaciones

### OF7: Sistema de Calificaciones y Reputación
- Calificación de 1 a 5 estrellas después de cada intercambio
- Promedio visible en perfil público
- Comentarios opcionales
- Cálculo automático de reputación

### OF8: Historial y Estadísticas Personales
- Intercambios completados
- Kg de CO2 ahorrados (estimado por categoría)
- Artículos intercambiados
- Badges/Logros por cantidad de intercambios (opcional)

### OF9: Panel de Administración
- Gestión de usuarios (bloquear, eliminar)
- Moderación de productos inapropiados
- Gestión de categorías
- Gestión de puntos de intercambio
- Reportes y estadísticas globales
- Sistema de reportes de abuso

---

## 🚫 Alcance Técnico y Limitaciones

### ✅ SÍ Incluye:

#### Arquitectura
- Modelo Cliente-Servidor
- Base de datos relacional (PostgreSQL/MySQL)
- API RESTful
- Autenticación con JWT

#### Funcionalidades
- Sistema CRUD completo para productos, intercambios, demandas
- Upload de imágenes (hasta 3 por producto)
- Sistema de mensajería básico
- Notificaciones internas
- Dashboard con estadísticas
- Filtros y búsquedas

#### Seguridad
- Validación de correo institucional
- Encriptación de contraseñas (bcrypt/argon2)
- Rate limiting para prevenir spam
- Validación de propietario (ownership)

---

### ❌ NO Incluye:

#### Pagos
- **No hay pasarela de pago** (es intercambio, NO venta)
- No se permite monetización
- No hay sistema de puntos o créditos

#### Logística
- **No incluye servicio de envíos** (todo es presencial)
- No hay seguimiento de paquetes
- No hay integración con mensajería

#### Tecnología
- **No es una app nativa** (será web responsive)
- No incluye apps para iOS/Android (por ahora)
- No hay integración con redes sociales externas

#### Alcance Geográfico
- **Exclusivo para Sede Poblado** del Politécnico
- No incluye otras sedes o universidades
- No es una plataforma regional o nacional

---

## 📅 Cronograma (3 Meses)

### Mes 1: Análisis y Diseño
**Semanas 1-2:**
- Levantamiento de requisitos detallados
- Entrevistas con usuarios potenciales (estudiantes)
- Diseño de base de datos (modelo ER)
- Arquitectura del sistema

**Semanas 3-4:**
- Diseño de wireframes (baja fidelidad)
- Diseño de mockups (alta fidelidad en Figma)
- Definición de API endpoints
- Setup de entorno de desarrollo

**Entregables:**
- Documento de requisitos
- Diagramas UML (casos de uso, clases, secuencia)
- Diseño de interfaz
- Cronograma detallado

---

### Mes 2: Desarrollo

**Semanas 5-6 (Backend):**
- Configuración de base de datos y migraciones
- Implementación de autenticación
- CRUD de usuarios y productos
- Sistema de intercambios (lógica básica)

**Semanas 7-8 (Frontend):**
- Setup de proyecto React/Vue
- Componentes de UI (catálogo, formularios)
- Integración con API
- Sistema de rutas

**Semanas 9-10 (Integración):**
- Mensajería
- Notificaciones
- Panel de administrador
- Sistema de calificaciones

**Entregables:**
- Backend funcional con API documentada (Swagger)
- Frontend básico conectado
- Primera versión funcional (MVP)

---

### Mes 3: Pruebas y Despliegue

**Semanas 11-12 (Testing):**
- Pruebas unitarias (backend)
- Pruebas de integración
- Pruebas de usuario (UAT con estudiantes)
- Corrección de bugs

**Semanas 13-14 (Despliegue):**
- Configuración de servidor
- Migración de base de datos
- Deploy de frontend y backend
- Monitoreo y ajustes finales

**Entregables:**
- Sistema desplegado en producción
- Manual de usuario
- Documentación técnica
- Presentación final del proyecto

---

## 👥 Stakeholders

### Usuarios Finales
- **Estudiantes:** Usuarios principales que publican y solicitan artículos
- **Docentes:** Pueden participar en el intercambio (libros, material académico)
- **Personal administrativo:** Beneficiarios potenciales

### Equipo del Proyecto
- **Desarrollador Frontend:** Interfaces y componentes
- **Desarrollador Backend:** API y lógica de negocio
- **Diseñador UI/UX:** Mockups y experiencia de usuario
- **Project Manager:** Coordinación y seguimiento

### Institución
- **Dirección del Politécnico:** Apoyo y validación del proyecto
- **Departamento de Sostenibilidad:** Medición de impacto ambiental
- **Servicios de TI:** Hosting y soporte técnico

---

## 📊 Métricas de Éxito

### Métricas de Adopción
- **Meta:** 200 usuarios registrados en los primeros 3 meses
- **Meta:** 100 intercambios completados en el primer semestre
- **Meta:** 50 productos publicados en el primer mes

### Métricas de Calidad
- **Meta:** 90% de intercambios completados con calificación ≥ 4 estrellas
- **Meta:** Tiempo promedio de respuesta en mensajería < 24 horas
- **Meta:** 0 reportes de fraude o abuso no resueltos

### Métricas de Impacto (ODS 12)
- **Meta:** 500 kg de CO2 ahorrados en el primer año
- **Meta:** 300 artículos rescatados (que no fueron a la basura)
- **Meta:** Reducción del 15% en compra de material académico nuevo

---

## 🔐 Consideraciones de Seguridad

### Privacidad de Datos
- Solo emails institucionales
- Datos personales encriptados
- Política de privacidad clara y accesible
- Cumplimiento con Ley de Protección de Datos Personales (Colombia)

### Prevención de Abuso
- Sistema de reportes
- Moderación de contenido inapropiado
- Bloqueo de usuarios infractores
- Límite de publicaciones por día (anti-spam)

### Infraestructura
- Certificado SSL/TLS (HTTPS)
- Backups diarios automáticos
- Monitoreo de uptime
- Rate limiting en API

---

## 💰 Costos Estimados

### Desarrollo (3 meses)
- Equipo de desarrollo: **Variable** (proyecto académico)
- Herramientas: **Gratuitas** (VS Code, GitHub, Figma)

### Operación (anual)
- Hosting (VPS): ~$5-10 USD/mes = **$60-120 USD/año**
- Base de datos: Incluido en hosting o **$0-50 USD/año**
- Storage de imágenes (S3/CloudFlare): **$10-30 USD/año**
- Dominio (.edu.co): **Gratuito** (si lo gestiona la universidad)

**Total estimado:** **$100-200 USD/año**

---

## 🚀 Roadmap Post-Lanzamiento

### Versión 1.1 (3-6 meses post-lanzamiento)
- Gamificación (badges, rankings)
- Sistema de recomendaciones (IA)
- Integración con calendario académico
- Notificaciones push

### Versión 2.0 (6-12 meses)
- App móvil nativa (iOS/Android)
- Expansión a otras sedes del Politécnico
- Integración con bibliotecas digitales
- Análisis predictivo de demanda

### Versión 3.0 (1-2 años)
- Federación con otras universidades de Medellín
- Blockchain para trazabilidad de intercambios
- Marketplace de servicios (tutorías, préstamos)

---

## 📞 Contacto y Soporte

**Responsable del Proyecto:**  
María Sánchez  
[tu-email]@elpoli.edu.co

**Repositorio del Código:**  
https://github.com/tu-usuario/ecotrueque

**Documentación Técnica:**  
Ver archivos:
- [FLUJOS-Y-ESTRUCTURA.md](./FLUJOS-Y-ESTRUCTURA.md)
- [GUIA-TECNICA-DESARROLLADORES.md](./GUIA-TECNICA-DESARROLLADORES.md)
- [mapa-navegacion-ecotrueque-v2.drawio](./mapa-navegacion-ecotrueque-v2.drawio)

---

## ✅ Aprobaciones

| Rol | Nombre | Firma | Fecha |
|-----|--------|-------|-------|
| Director de Proyecto | | | |
| Decano de Facultad | | | |
| Jefe de Sostenibilidad | | | |

---

**Versión del Documento:** 1.0  
**Fecha:** Marzo 2026  
**Estado:** Propuesta Inicial
