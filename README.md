# JWT Authentication Demo - Spring Boot

Un proyecto completo de autenticación JWT usando Spring Boot 3, Spring Security 6, y H2 Database.

## 🚀 Características

- ✅ **Registro de usuarios** con encriptación de contraseñas
- ✅ **Login de usuarios** con validación de credenciales
- ✅ **Generación de tokens JWT** para autenticación
- ✅ **Filtro de autenticación JWT** para endpoints protegidos
- ✅ **Base de datos H2 en memoria** para desarrollo
- ✅ **Spring Security** configurado para JWT
- ✅ **Endpoints REST** documentados
- ✅ **Consola H2** para inspección de datos

## 🛠️ Tecnologías

- **Spring Boot 3.5.0**
- **Spring Security 6**
- **Spring Data JPA**
- **JWT (JSON Web Tokens)**
- **H2 Database** (en memoria)
- **Lombok**
- **Maven**
- **Java 17+**

## 📁 Estructura del Proyecto

```
src/main/java/davids/demo_jwt/demo_jwt/
├── Auth/                    # Controladores y servicios de autenticación
│   ├── AuthController.java  # Endpoints /auth/register y /auth/login
│   ├── AuthService.java     # Lógica de negocio de autenticación
│   ├── AuthResponse.java    # DTO de respuesta con token
│   ├── LoginRequest.java    # DTO para login
│   └── RegisterRequest.java # DTO para registro
├── Config/                  # Configuración de Spring Security
│   ├── ApplicationConfig.java # Configuración de beans
│   └── SecurityConfig.java   # Configuración de seguridad
├── Demo/                    # Endpoint de prueba protegido
│   └── DemoController.java  # Endpoint /api/v1/demo
├── Jwt/                     # Servicios JWT
│   ├── JwtService.java      # Generación y validación de tokens
│   └── JwtAuthenticationFilter.java # Filtro de autenticación
├── User/                    # Entidades de usuario
│   ├── User.java           # Entidad JPA del usuario
│   ├── UserRepository.java # Repositorio JPA
│   └── Role.java          # Enum de roles
└── DemoJwtApplication.java # Clase principal
```

## 🚀 Cómo ejecutar

### Prerrequisitos
- Java 17 o superior
- Maven 3.6+

### Pasos

1. **Clonar y navegar al proyecto:**
   ```bash
   cd demo-jwt
   ```

2. **Compilar el proyecto:**
   ```bash
   mvn clean compile
   ```

3. **Ejecutar la aplicación:**
   ```bash
   mvn spring-boot:run
   ```

4. **La aplicación estará disponible en:**
   - API: `http://localhost:8090`
   - Consola H2: `http://localhost:8090/h2-console`
   - Actuator: `http://localhost:8090/actuator`

## 📋 API Endpoints

### Autenticación (públicos)

#### Registro de usuario
```http
POST /auth/register
Content-Type: application/json

{
    "username": "testuser",
    "password": "password123",
    "firstname": "Test",
    "lastname": "User",
    "country": "Spain"
}
```

**Respuesta:**
```json
{
    "token": "eyJhbGciOiJIUzI1NiJ9..."
}
```

#### Login de usuario
```http
POST /auth/login
Content-Type: application/json

{
    "username": "testuser",
    "password": "password123"
}
```

**Respuesta:**
```json
{
    "token": "eyJhbGciOiJIUzI1NiJ9..."
}
```

### Endpoints Protegidos

#### Demo endpoint
```http
POST /api/v1/demo
Authorization: Bearer YOUR_JWT_TOKEN
```

**Respuesta:**
```
welcome from secure endpoint
```

## 🧪 Pruebas con PowerShell

### Registro:
```powershell
Invoke-RestMethod -Uri "http://localhost:8090/auth/register" -Method POST -ContentType "application/json" -Body '{"username":"testuser","password":"password123","firstname":"Test","lastname":"User","country":"Spain"}'
```

### Login:
```powershell
Invoke-RestMethod -Uri "http://localhost:8090/auth/login" -Method POST -ContentType "application/json" -Body '{"username":"testuser","password":"password123"}'
```

### Acceso a endpoint protegido:
```powershell
$token = "TU_TOKEN_AQUI"
Invoke-RestMethod -Uri "http://localhost:8090/api/v1/demo" -Method POST -Headers @{"Authorization"="Bearer $token"}
```

## 🗄️ Base de Datos

### Configuración H2
- **URL:** `jdbc:h2:mem:testdb`
- **Usuario:** `sa`
- **Contraseña:** (vacía)
- **Consola:** `http://localhost:8090/h2-console`

### Tablas
- **users:** Almacena información de usuarios
  - id (PK)
  - username (unique)
  - password (encriptada)
  - firstname, lastname, country
  - role (ADMIN/USER)

## 🔒 Seguridad

- Contraseñas encriptadas con BCrypt
- Tokens JWT con expiración de 24 minutos
- Filtro de autenticación personalizado
- Endpoints `/auth/**` públicos
- Todos los demás endpoints requieren autenticación

## 🔧 Configuración

### application.properties
```properties
# Base de datos H2
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.username=sa
spring.datasource.password=

# JPA/Hibernate
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=true

# Puerto del servidor
server.port=8090

# Consola H2
spring.h2.console.enabled=true
```

## 📝 Notas

- El proyecto usa una base de datos en memoria que se resetea al reiniciar
- Los tokens JWT expiran en 24 minutos
- Para producción, considera usar una base de datos persistente como PostgreSQL o MySQL
- Cambia la clave secreta JWT en producción

## 🤝 Contribuciones

¡Las contribuciones son bienvenidas! Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature
3. Commit tus cambios
4. Push a la rama
5. Abre un Pull Request

## 📄 Licencia

Este proyecto es de dominio público y puede ser usado libremente para fines educativos y comerciales.
