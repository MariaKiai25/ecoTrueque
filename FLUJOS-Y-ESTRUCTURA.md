# 🌱 ecoTrueque - Estructura y Flujos de Navegación

## 📋 Índice
1. [Estructura Jerárquica](#estructura-jerárquica)
2. [Flujos de Usuario Principales](#flujos-de-usuario-principales)
3. [Módulos del Sistema](#módulos-del-sistema)
4. [Puntos Físicos de Intercambio](#puntos-físicos-de-intercambio)
5. [Roles y Permisos](#roles-y-permisos)

---

## 🏗️ Estructura Jerárquica

### Nivel 0: Raíz
```
🌱 ecoTrueque (Politécnico Jaime Isaza Cadavid)
```

### Nivel 1: Área Pública (Sin Autenticación)
```
├── 📚 Ver Catálogo Público (sin login)
│   └── 🔍 Ver Detalle de Producto
│       └── ⚠️ Para solicitar debes iniciar sesión
│
├── 📍 Mapa de Puntos de Intercambio
│
├── ✍️ Registrar Usuario (@elpoli.edu.co)
│
├── 🔐 Iniciar Sesión
│
└── 🔑 Recuperar Contraseña
```

### Nivel 2: Dashboard (Tras Autenticación)
```
🏠 Panel de Usuario (Dashboard)
```

### Nivel 3: Módulos Principales
```
Dashboard
│
├── 👤 Gestionar Mi Perfil
│   ├── ✏️ Editar Información Personal
│   ├── 📸 Cambiar Foto de Perfil
│   └── 📊 Ver Estadísticas de Intercambios
│
├── 📦 Gestionar Mis Productos (CRUD)
│   ├── ➕ Crear Producto
│   │   └── 📝 Formulario: Categoría, Estado, Descripción, Fotos, Punto de Entrega
│   ├── 👁️ Ver Mis Productos
│   ├── ✏️ Editar Producto
│   └── 🗑️ Eliminar Producto
│
├── 🔄 Gestionar Intercambios (CRUD)
│   ├── 📨 Solicitar Intercambio
│   ├── 📥 Solicitudes Recibidas
│   ├── ⏳ Intercambios Pendientes
│   └── ✅ Intercambios Completados
│       └── ⭐ Calificar al Usuario (Obligatorio para cerrar)
│
├── 📢 Gestionar Demandas (Busco...)
│   ├── ➕ Publicar Necesidad
│   │   └── 💡 Ejemplo: "Busco el libro de Cálculo de Stewart"
│   ├── 👁️ Ver Mis Demandas
│   ├── ✏️ Editar Demanda
│   └── 🗑️ Eliminar Demanda
│
├── 💬 Gestionar Mensajería
│   ├── 📥 Ver Mensajes Recibidos (Bandeja de entrada)
│   ├── 📤 Ver Mensajes Enviados (Mensajes que envié)
│   ├── 💬 Abrir Conversación (Chat activo)
│   └── ✉️ Enviar Mensaje Nuevo (Iniciar conversación)
│
├── ⭐ Gestionar Favoritos
│   ├── 👁️ Ver Productos Favoritos
│   └── 🗑️ Quitar de Favoritos
│
├── 🔔 Gestionar Notificaciones
│   ├── 👁️ Ver Notificaciones
│   ├── ✅ Marcar como Leída
│   └── 📌 Tipos:
│       • Nueva solicitud
│       • Mensaje recibido
│       • Estado de intercambio
│
├── ⭐ Gestionar Calificaciones
│   ├── 👁️ Ver Calificaciones Dadas
│   └── 👁️ Ver Calificaciones Recibidas
│
└── 📜 Gestionar Historial
    ├── 👁️ Ver Historial de Actividad
    └── 📊 Ver Estadísticas ODS 12
        └── 📌 Datos:
            • Kg de CO2 ahorrados
            • Libros/artículos intercambiados
            • Impacto ambiental
```

### Módulo Administrador (Acceso Restringido)
```
🛡️ Panel Administrador
│
├── 👥 Gestionar Usuarios (CRUD)
├── 📦 Gestionar Productos (CRUD)
├── 🏷️ Gestionar Categorías (CRUD)
├── 📍 Gestionar Puntos de Intercambio (CRUD)
├── 📊 Reportes y Estadísticas
├── ⚠️ Gestionar Reportes de Usuarios
└── ⚙️ Configuración del Sistema
```

---

## 🔄 Flujos de Usuario Principales

### A) Flujo de PUBLICACIÓN (Oferta)

**Objetivo:** Usuario quiere ofrecer un artículo para intercambio.

```
1. 🔐 Iniciar Sesión
2. 🏠 Ir al Dashboard
3. 📦 Gestionar Mis Productos
4. ➕ Crear Producto
5. 📝 Llenar Formulario:
   ├── Categoría (Libro, Ropa, Juguete, Material Académico)
   ├── Estado (Nuevo, Usado, Aceptable)
   ├── Descripción
   ├── Fotos (hasta 3)
   └── 📍 Punto de Entrega Sugerido
6. ✅ Publicar
7. 🎉 Artículo visible en el catálogo público
```

**💡 Valor:** El artículo queda disponible para que otros lo vean SIN login, pero solo pueden solicitarlo si están registrados.

---

### B) Flujo de INTERCAMBIO (Adquisición)

**Objetivo:** Usuario quiere obtener un artículo publicado.

```
1. 👀 Ver Catálogo Público (con o sin login)
2. 🔍 Ver Detalle de Producto
3. 🔐 Iniciar Sesión (si no lo ha hecho)
4. 📨 Solicitar Intercambio
5. ⏳ Esperar Respuesta del Dueño
6. 💬 Mensajería: Acordar detalles
   ├── Fecha y hora
   └── 📍 Punto físico de encuentro
7. 🤝 Intercambio Presencial (en el punto físico)
8. ✅ Ambos marcan "Intercambio Completado"
9. ⭐ Calificación Mutua (Obligatorio)
10. 📊 Actualización de Estadísticas ODS 12
```

**💡 Valor:** Todo el proceso está apoyado por la app, pero el intercambio es presencial y seguro en puntos conocidos del Politécnico.

---

### C) Flujo de DEMANDA (Solicitud Especial)

**Objetivo:** Usuario necesita algo específico que no encuentra en el catálogo.

```
1. 🔐 Iniciar Sesión
2. 🏠 Dashboard
3. 📢 Gestionar Demandas
4. ➕ Publicar Necesidad
5. 📝 Ejemplo: "Busco el libro de Cálculo de Stewart (9ª edición)"
6. ✅ Publicar
7. 👀 Otros usuarios ven la demanda
8. 📦 Alguien que tiene el artículo responde
9. 🔄 Se activa el Flujo B (Intercambio Normal)
```

**💡 Valor:** La demanda se adapta a la oferta real. Es como un "tablón de anuncios" digital.

---

## 📍 Puntos Físicos de Intercambio

Ubicaciones REALES en la Sede Poblado del Politécnico para coordinar entregas presenciales:

1. **📚 Kiosko Lector** - Entrada principal
2. **📖 Biblioteca** - Segundo piso
3. **☕ Cafetería Principal** - Centro del campus
4. **🏢 Edificio Principal P44** - Recepción
5. **⚽ Zona Deportiva** - Cancha de fútbol
6. **🎭 Auditorio/Ludoteca** - Bloque cultural

**Ventajas:**
- ✅ Lugares seguros y concurridos
- ✅ Fácil acceso para toda la comunidad
- ✅ Reducción de "no-shows" (citas fallidas)

---

## 🔐 Roles y Permisos

### 👤 Usuario Registrado
**Puede:**
- Ver catálogo completo
- Publicar productos y demandas
- Solicitar intercambios
- Gestionar su perfil
- Enviar mensajes
- Calificar a otros usuarios
- Ver estadísticas personales de impacto ambiental

**No puede:**
- Modificar productos de otros
- Eliminar usuarios
- Acceder a reportes generales del sistema

---

### 🛡️ Administrador
**Puede:** Todo lo del Usuario Registrado +
- Gestionar todos los usuarios (bloquear, eliminar)
- Moderar productos inapropiados
- Crear/editar/eliminar categorías
- Gestionar puntos de intercambio
- Ver reportes y estadísticas globales
- Gestionar reportes de abuso
- Configurar parámetros del sistema

---

## 🎯 Alcance Técnico y Limitaciones

### ✅ Incluye:
- Arquitectura Cliente-Servidor
- Base de datos relacional
- Sistema de autenticación con correo institucional (@elpoli.edu.co)
- Módulo de mensajería interna
- Sistema de calificaciones y reputación
- Dashboard con estadísticas ODS 12

### ❌ NO Incluye:
- Pasarela de pago (es intercambio, NO venta)
- Logística de envíos (todo es presencial)
- App móvil nativa (será Web Responsive)
- Integración con redes sociales externas

---

## 🌍 Impacto ODS 12 (Consumo y Producción Responsables)

La app mide y muestra el impacto ambiental:

- **Kg de CO2 ahorrados** (por no comprar nuevo)
- **Número de artículos rescatados** (que iban a la basura)
- **Usuarios activos** en la economía circular
- **Ranking mensual** de usuarios más sostenibles

---

## 🚀 Cronograma (3 meses)

| Fase | Duración | Entregables |
|------|----------|-------------|
| Análisis y Diseño | 3 semanas | Diagramas UML, mockups, base de datos |
| Desarrollo Backend | 5 semanas | API REST, autenticación, CRUD |
| Desarrollo Frontend | 4 semanas | Interfaces, integración con backend |
| Pruebas y Despliegue | 2 semanas | Testing, correcciones, lanzamiento |

---

## 📝 Notas Finales

- **Autenticación obligatoria:** Solo con correo @elpoli.edu.co para garantizar seguridad en el círculo universitario.
- **Catálogo público:** Cualquiera puede ver los productos, pero solo usuarios registrados pueden solicitar.
- **Punto diferenciador:** La integración con puntos físicos reales del campus le da confianza y practicidad que otras apps de intercambio no tienen.
- **Gamificación posible (futuro):** Badges por cantidad de intercambios, "Usuario del mes", etc.

---

**Última actualización:** Marzo 2026  
**Autor:** María Sánchez - Proyecto ecoTrueque
