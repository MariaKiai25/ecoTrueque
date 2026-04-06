# 🛠️ Guía Técnica para Desarrolladores - ecoTrueque

## 📌 Resumen Ejecutivo

**Proyecto:** Plataforma de economía circular para el Politécnico Jaime Isaza Cadavid  
**Arquitectura:** Cliente-Servidor (Web)  
**Stack sugerido:** 
- **Frontend:** React.js o Vue.js + Bootstrap/Tailwind
- **Backend:** Node.js (Express) o Python (Django/Flask)
- **Base de Datos:** PostgreSQL o MySQL
- **Autenticación:** JWT + OAuth2 (validación correo @elpoli.edu.co)

---

## 🗄️ Modelo de Datos (Entidades Principales)

### 1. Usuarios (Users)
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR(100) UNIQUE NOT NULL, -- Debe ser @elpoli.edu.co
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(150) NOT NULL,
    profile_photo VARCHAR(255),
    role ENUM('user', 'admin') DEFAULT 'user',
    reputation_score DECIMAL(3,2) DEFAULT 0.00, -- De 0.00 a 5.00
    total_exchanges INT DEFAULT 0,
    co2_saved_kg DECIMAL(10,2) DEFAULT 0.00,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

---

### 2. Categorías (Categories)
```sql
CREATE TABLE categories (
    id UUID PRIMARY KEY,
    name VARCHAR(50) NOT NULL UNIQUE,
    description TEXT,
    icon VARCHAR(50), -- emoji o clase de icono
    created_at TIMESTAMP DEFAULT NOW()
);

-- Categorías iniciales:
-- 📚 Libros
-- 👕 Ropa
-- 🧸 Juguetes
-- 📝 Material Académico
-- 🎮 Electrónicos
-- 🏠 Hogar
```

---

### 3. Productos (Products)
```sql
CREATE TABLE products (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    category_id UUID REFERENCES categories(id),
    title VARCHAR(200) NOT NULL,
    description TEXT NOT NULL,
    condition ENUM('new', 'used', 'acceptable') NOT NULL,
    status ENUM('available', 'in_exchange', 'exchanged', 'inactive') DEFAULT 'available',
    delivery_point_id UUID REFERENCES delivery_points(id),
    views INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

---

### 4. Fotos de Productos (Product_Photos)
```sql
CREATE TABLE product_photos (
    id UUID PRIMARY KEY,
    product_id UUID REFERENCES products(id) ON DELETE CASCADE,
    photo_url VARCHAR(255) NOT NULL,
    is_primary BOOLEAN DEFAULT FALSE,
    uploaded_at TIMESTAMP DEFAULT NOW()
);

-- Máximo 3 fotos por producto
```

---

### 5. Puntos de Entrega (Delivery_Points)
```sql
CREATE TABLE delivery_points (
    id UUID PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    location VARCHAR(200), -- Ej: "Bloque P44, Primer piso"
    coordinates POINT, -- Latitud/Longitud para mapa
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Puntos iniciales:
-- Kiosko Lector, Biblioteca, Cafetería Principal, etc.
```

---

### 6. Intercambios (Exchanges)
```sql
CREATE TABLE exchanges (
    id UUID PRIMARY KEY,
    product_id UUID REFERENCES products(id),
    requester_id UUID REFERENCES users(id), -- Quien solicita
    owner_id UUID REFERENCES users(id), -- Dueño del producto
    status ENUM('pending', 'accepted', 'rejected', 'completed', 'cancelled') DEFAULT 'pending',
    delivery_point_id UUID REFERENCES delivery_points(id),
    scheduled_date TIMESTAMP,
    completed_date TIMESTAMP,
    requester_rating DECIMAL(2,1), -- De 1.0 a 5.0
    owner_rating DECIMAL(2,1),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Restricción: Un producto solo puede tener un intercambio activo a la vez
```

---

### 7. Demandas (Demands)
```sql
CREATE TABLE demands (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    category_id UUID REFERENCES categories(id),
    title VARCHAR(200) NOT NULL, -- Ej: "Busco libro de Cálculo"
    description TEXT NOT NULL,
    status ENUM('active', 'fulfilled', 'cancelled') DEFAULT 'active',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

---

### 8. Mensajes (Messages)
```sql
CREATE TABLE messages (
    id UUID PRIMARY KEY,
    sender_id UUID REFERENCES users(id),
    receiver_id UUID REFERENCES users(id),
    exchange_id UUID REFERENCES exchanges(id), -- Opcional: contexto del mensaje
    content TEXT NOT NULL,
    is_read BOOLEAN DEFAULT FALSE,
    sent_at TIMESTAMP DEFAULT NOW()
);

-- Índice para búsquedas rápidas por conversación
CREATE INDEX idx_messages_conversation ON messages(sender_id, receiver_id);
```

---

### 9. Calificaciones (Ratings)
```sql
CREATE TABLE ratings (
    id UUID PRIMARY KEY,
    exchange_id UUID REFERENCES exchanges(id) ON DELETE CASCADE,
    rated_user_id UUID REFERENCES users(id), -- Usuario calificado
    rater_user_id UUID REFERENCES users(id), -- Usuario que califica
    score DECIMAL(2,1) NOT NULL CHECK (score >= 1.0 AND score <= 5.0),
    comment TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Restricción: Solo se puede calificar una vez por intercambio
CREATE UNIQUE INDEX idx_unique_rating ON ratings(exchange_id, rater_user_id);
```

---

### 10. Favoritos (Favorites)
```sql
CREATE TABLE favorites (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    product_id UUID REFERENCES products(id) ON DELETE CASCADE,
    created_at TIMESTAMP DEFAULT NOW(),
    UNIQUE(user_id, product_id)
);
```

---

### 11. Notificaciones (Notifications)
```sql
CREATE TABLE notifications (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    type ENUM('new_request', 'message', 'exchange_update', 'rating', 'demand_response'),
    title VARCHAR(100) NOT NULL,
    content TEXT NOT NULL,
    link VARCHAR(255), -- URL relativa para redirección
    is_read BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT NOW()
);
```

---

### 12. Reportes de Usuarios (User_Reports)
```sql
CREATE TABLE user_reports (
    id UUID PRIMARY KEY,
    reporter_id UUID REFERENCES users(id), -- Quien reporta
    reported_user_id UUID REFERENCES users(id), -- Usuario reportado
    reason ENUM('spam', 'inappropriate_content', 'fake_profile', 'fraud', 'other'),
    description TEXT,
    status ENUM('pending', 'reviewed', 'resolved') DEFAULT 'pending',
    admin_notes TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    resolved_at TIMESTAMP
);
```

---

## 🔑 Endpoints de API (REST)

### Autenticación
```
POST   /api/auth/register          -- Registro de usuario
POST   /api/auth/login             -- Inicio de sesión
POST   /api/auth/logout            -- Cerrar sesión
POST   /api/auth/forgot-password   -- Recuperar contraseña
POST   /api/auth/reset-password    -- Restablecer contraseña
GET    /api/auth/verify-email      -- Verificar correo institucional
```

### Usuarios
```
GET    /api/users/me               -- Perfil del usuario actual
PUT    /api/users/me               -- Actualizar perfil
GET    /api/users/:id              -- Ver perfil público de otro usuario
GET    /api/users/:id/stats        -- Estadísticas de un usuario
```

### Productos
```
GET    /api/products               -- Listar productos (paginado, filtros)
GET    /api/products/:id           -- Detalle de un producto
POST   /api/products               -- Crear producto (auth)
PUT    /api/products/:id           -- Actualizar producto (auth, owner)
DELETE /api/products/:id           -- Eliminar producto (auth, owner)
GET    /api/products/my            -- Mis productos (auth)
POST   /api/products/:id/favorite  -- Agregar a favoritos
DELETE /api/products/:id/favorite  -- Quitar de favoritos
```

### Intercambios
```
GET    /api/exchanges              -- Mis intercambios (auth)
POST   /api/exchanges              -- Solicitar intercambio (auth)
PUT    /api/exchanges/:id/accept   -- Aceptar solicitud (auth, owner)
PUT    /api/exchanges/:id/reject   -- Rechazar solicitud (auth, owner)
PUT    /api/exchanges/:id/complete -- Marcar como completado (auth)
PUT    /api/exchanges/:id/cancel   -- Cancelar intercambio (auth)
POST   /api/exchanges/:id/rate     -- Calificar intercambio (auth)
```

### Demandas
```
GET    /api/demands                -- Listar demandas activas
GET    /api/demands/my             -- Mis demandas (auth)
POST   /api/demands                -- Crear demanda (auth)
PUT    /api/demands/:id            -- Actualizar demanda (auth, owner)
DELETE /api/demands/:id            -- Eliminar demanda (auth, owner)
```

### Mensajes
```
GET    /api/messages               -- Conversaciones del usuario (auth)
GET    /api/messages/:userId       -- Mensajes con un usuario específico (auth)
POST   /api/messages               -- Enviar mensaje (auth)
PUT    /api/messages/:id/read      -- Marcar como leído (auth)
```

### Notificaciones
```
GET    /api/notifications          -- Notificaciones del usuario (auth)
PUT    /api/notifications/:id/read -- Marcar como leída (auth)
PUT    /api/notifications/read-all -- Marcar todas como leídas (auth)
```

### Puntos de Entrega
```
GET    /api/delivery-points        -- Listar puntos disponibles
GET    /api/delivery-points/:id    -- Detalle de un punto
```

### Categorías
```
GET    /api/categories             -- Listar todas las categorías
```

### Administración
```
GET    /api/admin/users            -- Listar usuarios (admin)
PUT    /api/admin/users/:id/block  -- Bloquear usuario (admin)
DELETE /api/admin/users/:id        -- Eliminar usuario (admin)
GET    /api/admin/reports          -- Reportes de usuarios (admin)
PUT    /api/admin/reports/:id      -- Actualizar estado de reporte (admin)
GET    /api/admin/stats            -- Estadísticas globales (admin)
```

---

## 🎨 Interfaces Clave (Frontend)

### 1. Página Principal (Home)
**Componentes:**
- Header con logo y botones de Login/Registro
- Buscador destacado
- Últimos productos publicados (carrusel)
- Categorías (grid con iconos)
- Footer con información del Politécnico

---

### 2. Catálogo de Productos
**Componentes:**
- Filtros laterales (categoría, estado, punto de entrega)
- Grid de productos (tarjetas con foto, título, estado)
- Paginación
- Vista de lista/grid

**Tarjeta de Producto:**
```jsx
<ProductCard>
  <Image src={photo} />
  <Category badge />
  <Title>{title}</Title>
  <Condition>{condition}</Condition>
  <DeliveryPoint icon>{point}</DeliveryPoint>
  <Owner>{user.name} ⭐{user.rating}</Owner>
  <FavoriteButton />
  <RequestButton />
</ProductCard>
```

---

### 3. Detalle de Producto
**Componentes:**
- Galería de fotos (carousel)
- Información completa (descripción, estado, categoría)
- Datos del dueño (nombre, calificación, total de intercambios)
- Punto de entrega sugerido (con mapa)
- Botón "Solicitar Intercambio" (solo si está autenticado)
- Productos similares

---

### 4. Dashboard de Usuario
**Widgets:**
- Resumen de actividad (intercambios pendientes, nuevos mensajes)
- Estadísticas personales ODS 12 (CO2 ahorrado, artículos intercambiados)
- Accesos rápidos a módulos principales
- Últimas notificaciones

---

### 5. Gestionar Mis Productos
**Componentes:**
- Tabla/Grid con mis productos publicados
- Estados visuales (disponible, en intercambio, intercambiado)
- Botones de acción (editar, eliminar, ver solicitudes)
- Formulario de creación/edición:
  - Campo título
  - Textarea descripción
  - Select categoría
  - Select estado
  - Upload de fotos (máx 3)
  - Select punto de entrega

---

### 6. Gestionar Intercambios
**Pestañas:**
- **Solicitudes Enviadas:** Intercambios que YO solicité
- **Solicitudes Recibidas:** Intercambios que ME solicitaron
- **En Proceso:** Intercambios aceptados y coordinados
- **Completados:** Historial de intercambios finalizados

**Tarjeta de Intercambio:**
```jsx
<ExchangeCard status={status}>
  <ProductInfo>
    <Photo />
    <Title />
  </ProductInfo>
  <OtherUser>
    <Avatar />
    <Name />
    <Rating />
  </OtherUser>
  <Status badge />
  <Actions>
    <AcceptButton /> (si recibido)
    <RejectButton />
    <MessageButton />
    <CompleteButton /> (si en proceso)
    <RateButton /> (si completado)
  </Actions>
</ExchangeCard>
```

---

### 7. Gestionar Demandas
**Componentes:**
- Lista de mis demandas activas
- Formulario de creación:
  - Título de la necesidad
  - Descripción detallada
  - Categoría
- Respuestas recibidas (usuarios que pueden ayudar)

---

### 8. Mensajería
**Layout:**
- Sidebar con lista de conversaciones
- Área principal con mensajes del chat seleccionado
- Campo de texto para enviar mensaje
- Indicador de "usuario escribiendo..." (opcional)

---

### 9. Panel de Administrador
**Secciones:**
- Dashboard con métricas:
  - Usuarios activos
  - Intercambios del mes
  - Productos publicados
  - Demandas activas
- Tablas de gestión (usuarios, productos, reportes)
- Gráficas de tendencias

---

## 🔒 Seguridad y Validaciones

### Validación de Correo Institucional
```javascript
function isValidInstitutionalEmail(email) {
    const regex = /@elpoli\.edu\.co$/;
    return regex.test(email);
}
```

### Middleware de Autenticación (JWT)
```javascript
function authenticateToken(req, res, next) {
    const token = req.headers['authorization']?.split(' ')[1];
    if (!token) return res.status(401).json({ error: 'Acceso denegado' });
    
    jwt.verify(token, process.env.JWT_SECRET, (err, user) => {
        if (err) return res.status(403).json({ error: 'Token inválido' });
        req.user = user;
        next();
    });
}
```

### Validación de Propietario (Ownership)
```javascript
async function isOwner(req, res, next) {
    const productId = req.params.id;
    const product = await Product.findById(productId);
    
    if (product.user_id !== req.user.id) {
        return res.status(403).json({ error: 'No tienes permiso para modificar este producto' });
    }
    next();
}
```

### Rate Limiting (Prevención de Spam)
```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minutos
    max: 100 // máximo 100 peticiones por IP
});

app.use('/api/', limiter);
```

---

## 📊 Cálculo de Impacto Ambiental (ODS 12)

### Fórmula de CO2 Ahorrado
```javascript
const CO2_COEFFICIENTS = {
    book: 2.5,          // kg CO2 por libro
    clothing: 15.0,     // kg CO2 por prenda
    toy: 5.0,           // kg CO2 por juguete
    academic: 3.0,      // kg CO2 por material académico
    electronics: 50.0,  // kg CO2 por dispositivo
    home: 10.0          // kg CO2 promedio
};

function calculateCO2Saved(category) {
    return CO2_COEFFICIENTS[category] || 5.0; // Default 5 kg
}

// Actualizar al completar intercambio
async function updateUserStats(userId, category) {
    const co2Saved = calculateCO2Saved(category);
    await User.increment(
        { co2_saved_kg: co2Saved, total_exchanges: 1 },
        { where: { id: userId } }
    );
}
```

---

## 🧪 Testing

### Unit Tests (Backend)
```javascript
describe('Product API', () => {
    it('should create a new product', async () => {
        const response = await request(app)
            .post('/api/products')
            .set('Authorization', `Bearer ${token}`)
            .send({
                title: 'Libro de Cálculo',
                description: 'Stewart, 9ª edición',
                category_id: '...',
                condition: 'used'
            });
        
        expect(response.status).toBe(201);
        expect(response.body.title).toBe('Libro de Cálculo');
    });
});
```

### End-to-End Tests (Frontend)
```javascript
describe('Exchange Flow', () => {
    it('should complete full exchange workflow', () => {
        // 1. Login
        cy.login('usuario@elpoli.edu.co', 'password');
        
        // 2. Search product
        cy.visit('/catalogo');
        cy.get('[data-testid="search-input"]').type('Cálculo');
        
        // 3. Request exchange
        cy.get('[data-testid="product-card"]').first().click();
        cy.get('[data-testid="request-button"]').click();
        
        // 4. Verify notification
        cy.get('[data-testid="notification-badge"]').should('contain', '1');
    });
});
```

---

## 🚀 Despliegue

### Variables de Entorno (.env)
```bash
# Base de Datos
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ecotrueque_db
DB_USER=postgres
DB_PASSWORD=your_password

# JWT
JWT_SECRET=your_secret_key_here
JWT_EXPIRES_IN=7d

# Email (para verificación y notificaciones)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_password

# Cloud Storage (para fotos)
AWS_S3_BUCKET=ecotrueque-photos
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret

# Frontend URL
CLIENT_URL=http://localhost:3000
```

### Docker Compose (Opcional)
```yaml
version: '3.8'
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_DB: ecotrueque_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
  
  backend:
    build: ./backend
    ports:
      - "5000:5000"
    depends_on:
      - db
    environment:
      DB_HOST: db
  
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    depends_on:
      - backend
```

---

## 📝 Checklist de Implementación

### Fase 1: Fundamentos
- [ ] Configurar base de datos y migraciones
- [ ] Implementar autenticación JWT
- [ ] Validar correos institucionales
- [ ] CRUD de usuarios

### Fase 2: Funcionalidades Core
- [ ] CRUD de productos
- [ ] Sistema de categorías
- [ ] Upload de fotos (S3 o similar)
- [ ] Puntos de entrega (seed data)

### Fase 3: Intercambios
- [ ] Lógica de solicitud de intercambio
- [ ] Estados de intercambio
- [ ] Sistema de calificaciones
- [ ] Actualización de estadísticas

### Fase 4: Comunicación
- [ ] Mensajería básica
- [ ] Notificaciones en tiempo real (WebSockets opcional)
- [ ] Emails de notificación

### Fase 5: Adicionales
- [ ] Gestión de demandas
- [ ] Sistema de favoritos
- [ ] Panel de administrador
- [ ] Reportes de usuarios

### Fase 6: UX/UI
- [ ] Diseño responsive
- [ ] Mapas interactivos (Google Maps o Leaflet)
- [ ] Dashboard con gráficas
- [ ] Optimización de carga de imágenes

### Fase 7: Testing y Deploy
- [ ] Unit tests (backend)
- [ ] E2E tests (frontend)
- [ ] Configurar CI/CD
- [ ] Desplegar en servidor (Heroku, AWS, DigitalOcean)

---

## 🆘 Soporte y Documentación

- **Repositorio:** [GitHub](https://github.com/tu-usuario/ecotrueque)
- **API Docs:** Swagger/OpenAPI en `/api/docs`
- **Guía de Usuario:** Wiki del proyecto
- **Contacto:** [tu-email]@elpoli.edu.co

---

**Última actualización:** Marzo 2026  
**Versión:** 1.0.0
