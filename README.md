# Recorderfy - Sistema de Análisis Cognitivo para Detección Temprana de Alzheimer

<div align="center">

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)
![Next.js](https://img.shields.io/badge/Next.js-16.0-black?logo=next.js)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?logo=postgresql)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-3-FF6600?logo=rabbitmq)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker)

**Sistema distribuido de microservicios para evaluación cognitiva mediante análisis de descripciones de imágenes con IA**

[Características](#-características-principales) •
[Arquitectura](#-arquitectura-del-sistema) •
[Tecnologías](#-stack-tecnológico) •
[Instalación](#-instalación-y-despliegue) •
[Endpoints](#-documentación-de-endpoints) •
[Contribuir](#-contribución)

</div>

---

## Tabla de Contenidos

- [Descripción General](#-descripción-general)
- [Características Principales](#-características-principales)
- [Arquitectura del Sistema](#-arquitectura-del-sistema)
- [Stack Tecnológico](#-stack-tecnológico)
- [Microservicios](#-microservicios)
- [Instalación y Despliegue](#-instalación-y-despliegue)
- [Documentación de Endpoints](#-documentación-de-endpoints)
- [Modelos de Datos](#-modelos-de-datos)
- [Flujo de Trabajo](#-flujo-de-trabajo)
- [Seguridad](#-seguridad)
- [Monitoreo y Logs](#-monitoreo-y-logs)
- [Testing](#-testing)
- [Contribución](#-contribución)

---

## Descripción General

**Recorderfy** es una plataforma de análisis cognitivo diseñada para la detección temprana de deterioro cognitivo y Alzheimer mediante la evaluación de descripciones que los pacientes hacen de imágenes. El sistema utiliza inteligencia artificial (Google Gemini) para analizar patrones de lenguaje, coherencia semántica, identificación de objetos y capacidad descriptiva.

### Propósito

Proporcionar una herramienta tecnológica para:
- **Médicos**: Evaluación objetiva y seguimiento longitudinal de pacientes
- **Cuidadores**: Monitoreo continuo del estado cognitivo
- **Pacientes**: Detección temprana no invasiva de deterioro cognitivo

### Ventajas Competitivas

-  **Análisis con IA avanzada** - Google Gemini 2.5 Flash
-  **Arquitectura de microservicios** - Escalable y mantenible
-  **Comunicación asíncrona** - RabbitMQ para alta disponibilidad
-  **Línea base automática** - Comparación longitudinal
-  **Multi-roles** - Médicos, cuidadores y pacientes
-  **Dockerizado** - Despliegue simplificado

---

## Características Principales

### Análisis Cognitivo Avanzado

- **Evaluación semántica** - Análisis de precisión en descripciones
- **Identificación de objetos** - Detección de objetos correctos vs falsos
- **Análisis de acciones** - Evaluación de verbos y acciones descritas
- **Coherencia lingüística** - Análisis de estructura del discurso
- **Score global** - Puntuación integral 0-100
- **Detección de deterioro** - Niveles: estable, leve, moderado, severo

### Gestión de Evaluaciones

- **Línea base automática** - Primera evaluación como referencia
- **Evaluaciones individuales** - Análisis por imagen
- **Evaluaciones completas** - Múltiples imágenes en una sesión
- **Historial de paciente** - Seguimiento longitudinal completo
- **Comparación temporal** - Análisis de evolución

### Gestión de Usuarios

- **Médicos** - Gestión de pacientes, visualización de resultados
- **Cuidadores** - Administración de evaluaciones
- **Pacientes** - Perfil médico y seguimiento
- **Autenticación** - Login seguro por rol

### Gestión de Imágenes

- **Banco de fotos** - Repository de imágenes para evaluación
- **Metadata** - Descripción real de cada imagen
- **Organización** - Por usuario y categoría

---

## Arquitectura del Sistema

### Patrón de Arquitectura: **Microservicios + API Gateway + Event-Driven**

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENTE WEB (Next.js)                     │
│                    http://localhost:3000                          │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                    API GATEWAY (.NET 8)                          │
│                    http://localhost:8080                          │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  • Punto de entrada único                                │  │
│  │  • Enrutamiento de solicitudes                           │  │
│  │  • Comunicación RPC con RabbitMQ                         │  │
│  │  • Manejo de timeouts y errores                          │  │
│  └──────────────────────────────────────────────────────────┘  │
└───────────────┬───────────────┬──────────────┬─────────────────┘
                │               │              │
                ▼               ▼              ▼
    ┌───────────────┐  ┌──────────────┐  ┌──────────────┐
    │   RabbitMQ    │  │   RabbitMQ   │  │   RabbitMQ   │
    │   Exchange    │  │   Exchange   │  │   Exchange   │
    │ user-exchange │  │picture-exch. │  │analysis-exch.│
    └───────┬───────┘  └──────┬───────┘  └──────┬───────┘
            │                  │                  │
            ▼                  ▼                  ▼
┌───────────────────┐ ┌──────────────────┐ ┌─────────────────────┐
│  USER SERVICE     │ │ PICTURE SERVICE  │ │ ANALYSIS SERVICE    │
│  (.NET 8)         │ │  (.NET 8)        │ │  (.NET 8)           │
│  Port: 8082       │ │  Port: 8081      │ │  Port: 8083         │
│                   │ │                  │ │                     │
│  • Autenticación  │ │  • Gestión de    │ │  • Análisis IA      │
│  • CRUD Médicos   │ │    imágenes      │ │  • Google Gemini    │
│  • CRUD Cuidadores│ │  • Metadata      │ │  • Línea base       │
│  • CRUD Pacientes │ │  • Repository    │ │  • Evaluaciones     │
│                   │ │                  │ │  • Deterioro        │
└─────────┬─────────┘ └────────┬─────────┘ └──────────┬──────────┘
          │                    │                       │
          ▼                    ▼                       ▼
  ┌───────────────┐    ┌──────────────┐      ┌────────────────┐
  │ PostgreSQL    │    │ PostgreSQL   │      │  PostgreSQL    │
  │ usersdb       │    │ picturedb    │      │  analysisdb    │
  │ Port: 5433    │    │ Port: 5432   │      │  Port: 5434    │
  └───────────────┘    └──────────────┘      └────────────────┘
```

### Flujo de Comunicación

#### 1. **Comunicación Síncrona (RPC sobre RabbitMQ)**
- Cliente → API Gateway (HTTP REST)
- API Gateway → Microservicios (RabbitMQ RPC)
- Microservicios → API Gateway (RabbitMQ RPC Response)
- API Gateway → Cliente (HTTP Response)

#### 2. **Comunicación Asíncrona (Event-Driven)**
- Consumers en cada microservicio escuchan colas específicas
- Pattern: Request-Reply con correlationId
- Timeout configurable (30 segundos por defecto)

### Ventajas de la Arquitectura

| Característica | Beneficio |
|---------------|-----------|
| **Desacoplamiento** | Servicios independientes, fácil mantenimiento |
| **Escalabilidad** | Cada servicio escala independientemente |
| **Resiliencia** | Fallo en un servicio no afecta a otros |
| **Tecnología heterogénea** | Libertad de tecnologías por servicio |
| **Deployment independiente** | CI/CD simplificado |
| **Alta disponibilidad** | RabbitMQ garantiza entrega de mensajes |

---

## Stack Tecnológico

### Backend

#### **API Gateway & Microservicios**
```yaml
Framework: .NET 8.0
Lenguaje: C# 12
Arquitectura: Clean Architecture + Repository Pattern
Capas:
  - API: Controllers, Middleware, Consumers
  - BLL (Business Logic Layer): Services, Interfaces
  - DAL (Data Access Layer): Repositories, DbContext
  - Model: Entities, DTOs
```

**Paquetes Principales:**
- `Npgsql.EntityFrameworkCore.PostgreSQL` 9.0.4 - ORM para PostgreSQL
- `RabbitMQ.Client` 6.8.1 - Mensajería asíncrona
- `Swashbuckle.AspNetCore` 6.6.2 - Documentación Swagger
- `AspNetCore.HealthChecks.NpgSql` 9.0.0 - Health checks

### Frontend

#### **Cliente Web**
```yaml
Framework: Next.js 16.0.1
Lenguaje: TypeScript 5
React: 19.2.0
Estilos: Tailwind CSS 4
UI Components: Lucide React (iconos)
```

**Características:**
- **App Router** - Sistema de rutas moderno de Next.js
- **Server Components** - Optimización de rendimiento
- **API Routes** - Backend for Frontend (BFF)
- **File Upload** - Gestión de imágenes
- **PDF Generation** - jsPDF + autotable para reportes

### Bases de Datos

#### **PostgreSQL 16 Alpine**
```yaml
User Service DB:
  - Host: localhost:5433
  - Database: usersdb
  - Tablas: usuarios, medicos, cuidadores, pacientes

Picture Service DB:
  - Host: localhost:5432
  - Database: picturedb
  - Tablas: fotos, metadata

Analysis Service DB:
  - Host: localhost:5434
  - Database: analisiscognitivodb
  - Tablas: analisis_cognitivo, linea_base, evaluacion_completa, log_sistema
```

### Mensajería

#### **RabbitMQ 3 Management**
```yaml
Host: localhost:5672
Management UI: http://localhost:15672
Usuario: guest
Password: guest

Exchanges:
  - user-exchange (topic)
  - picture-exchange (topic)
  - analysis-exchange (topic)

Patrón: RPC (Request-Reply)
```

### Inteligencia Artificial

#### **Google Gemini 2.5 Flash**
```yaml
API: Generative Language API
Endpoint: https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent
Propósito: Análisis cognitivo avanzado
Respuesta: JSON estructurado con scores
```

### Orquestación

#### **Docker Compose**
```yaml
Version: 3.9
Servicios: 8 contenedores
  - rabbitmq (Message Broker)
  - postgres-picture (DB Pictures)
  - postgres-users (DB Users)
  - postgres-analysis (DB Analysis)
  - gateway (API Gateway)
  - pictureapi (Picture Service)
  - userapi (User Service)
  - analysisapi (Analysis Service)
  - frontend (Next.js App)

Volúmenes: Persistencia de datos
Networks: Bridge automático
```

---

## Microservicios

### 1. API Gateway Service

**Responsabilidad:** Punto de entrada único, enrutamiento y orquestación

**Puerto:** `8080`

**Tecnologías:**
- ASP.NET Core 8.0
- RabbitMQ.Client
- Swagger/OpenAPI

**Componentes:**
- `RabbitMqPublisher` - Publicación de mensajes
- `RabbitMqConsumer` - Consumidor de mensajes (hosted service)
- `RabbitMqRpcClient` - Cliente RPC para llamadas síncronas

**Endpoints Principales:**
- `/api/gateway/auth/*` - Autenticación
- `/api/gateway/medicos/*` - Gestión médicos
- `/api/gateway/cuidadores/*` - Gestión cuidadores
- `/api/gateway/pacientes/*` - Gestión pacientes
- `/api/gateway/fotos/*` - Gestión imágenes
- `/api/gateway/analisis/*` - Análisis cognitivo

---

### 2. User Service

**Responsabilidad:** Gestión de usuarios, autenticación y perfiles

**Puerto:** `8082`

**Base de datos:** `usersdb` (PostgreSQL 5433)

**Arquitectura:**
```
Recorderfy.User.Service.API/
├── Recorderfy.User.Service.API/        # Controllers, Consumers
├── Recorderfy.User.Service.BLL/        # Services (Business Logic)
├── Recorderfy.User.Service.DAL/        # Repositories, DbContext
└── Recorderfy.User.Service.Model/      # Entities, DTOs
```

**Entidades:**
- `Usuario` (base)
- `Medico` (hereda de Usuario)
- `Cuidador` (hereda de Usuario)
- `Paciente` (hereda de Usuario)

**Servicios:**
- `IUsuarioService` - Gestión base usuarios
- `IMedicoService` - Operaciones médicos
- `ICuidadorService` - Operaciones cuidadores
- `IPacienteService` - Operaciones pacientes

**Repositorios:**
- `IGenericRepository<T>` - CRUD genérico
- `IUsuarioRepository` - Operaciones específicas usuarios

---

### 3. Picture Service

**Responsabilidad:** Gestión de imágenes y metadata

**Puerto:** `8081`

**Base de datos:** `picturedb` (PostgreSQL 5432)

**Arquitectura:**
```
Recorderfy.Picture.Service.Api/
├── Recorderfy.Picture.Service.Api/     # Controllers, Consumers
├── Recorderfy.Service.Picture.BILL/    # Services
├── Recorderfy.Service.Picture.DAL/     # Repositories
└── Recorderfy.Service.Picture.Model/   # Entities, DTOs
```

**Entidades:**
- `Foto` - Imagen con metadata

**Servicios:**
- `IFotoService` - Lógica de negocio fotos

**Repositorios:**
- `IFoto` - Persistencia imágenes

---

### 4. Analysis Service

**Responsabilidad:** Análisis cognitivo con IA, evaluaciones y línea base

**Puerto:** `8083`

**Base de datos:** `analisiscognitivodb` (PostgreSQL 5434)

**Arquitectura:**
```
Recorderfy.Analysis.Service.API/
├── Recorderfy.Analysis.Service.API/    # Controllers, Consumers
├── Recorderfy.Analisys.Service.BLL/    # Services, IA Integration
├── Recorderfy.Analisys.Service.DAL/    # Repositories
└── Recorderfy.Analisys.Service.Model/  # Entities, DTOs
```

**Entidades:**
- `AnalisisCognitivo` - Análisis individual
- `LineaBase` - Referencia inicial paciente
- `EvaluacionCompleta` - Evaluación multi-imagen
- `LogSistema` - Auditoría y debugging

**Servicios:**
- `IAnalisisService` - Orquestación análisis
- `IGeminiService` - Integración Google Gemini
- `ILineaBaseService` - Gestión línea base

**Funcionalidades Clave:**
-  Detección automática de primera evaluación
-  Creación automática de línea base
-  Comparación longitudinal
-  Cálculo de deterioro (estable/leve/moderado/severo)
-  Evaluaciones completas (múltiples imágenes)
-  Logs automáticos de todas las operaciones

---

### 5. Frontend Service (Next.js)

**Responsabilidad:** Interfaz de usuario, dashboards, formularios

**Puerto:** `3000`

**Estructura:**
```
recorderfy-client-service-web/
├── app/
│   ├── api/              # API Routes (BFF)
│   ├── login/            # Página login
│   ├── medico/           # Dashboard médico
│   ├── cuidador/         # Dashboard cuidador
│   ├── paciente/         # Dashboard paciente
│   ├── layout.tsx        # Layout global
│   └── globals.css       # Estilos globales
├── public/
│   └── uploads/          # Almacenamiento imágenes
└── package.json
```

**Características:**
- **Roles diferenciados** - Interfaces por tipo de usuario
- **Banco de fotos** - Visualización y gestión de imágenes
- **Evaluaciones** - Formularios de evaluación cognitiva
- **Reportes PDF** - Generación de informes con jsPDF
- **Responsive** - Diseño adaptativo con Tailwind CSS

**Dependencias principales:**
```json
{
  "next": "16.0.1",
  "react": "19.2.0",
  "typescript": "^5",
  "tailwindcss": "^4",
  "lucide-react": "^0.552.0",
  "jspdf": "^2.5.2",
  "jspdf-autotable": "^3.8.3"
}
```

---

## Instalación y Despliegue

### Guía Rápida: Ejecutar la Aplicación en Local (Docker Compose)

Es imprescindible clonar TODOS los microservicios (cada uno sirve como contexto de build) dentro de UNA MISMA carpeta raíz para que el `docker-compose.yml` pueda resolver correctamente los paths. Si falta uno, el build fallará.

1. Prerrequisitos instalados y en PATH:
   - Docker Desktop (iniciado)
   - Git
   - .NET SDK 8 (solo si quieres desarrollo fuera de contenedores)
   - Node.js 18+ (solo si quieres correr el frontend fuera de contenedores)

2. Crear carpeta raíz de trabajo (nombre sugerido `Recorderfy`):
   ```powershell
   mkdir Recorderfy
   cd Recorderfy
   ```

3. Clonar TODOS los repositorios requeridos en esta carpeta (estructura plana):
   ```powershell
   git clone https://github.com/AlexCode04/Recorderfy.Completa.App.git            # (Si aquí está tu docker-compose principal, úsalo)
   git clone https://github.com/AlexCode04/Recorderfy.Gateway.Service.Api.git    # API Gateway
   git clone https://github.com/AlexCode04/Recorderfy.UI.Service.Web.git         # Frontend Next.js
   git clone https://github.com/AlexCode04/Recorderfy.Picture.Service.Api.git    # Servicio de Imágenes
   git clone https://github.com/FernandoJ07/Recorderfy.Analysis.Service.API.git  # Servicio de Análisis
   git clone https://github.com/FernandoJ07/Recorderfy.User.Service.API.git      # Servicio de Usuarios
   ```

   Estructura esperada (ejemplo):
   ```text
   Recorderfy/
   ├─ docker-compose.yml               # Ubicado aquí (o dentro de Recorderfy.Completa.App)
   ├─ Recorderfy.Gateway.Service.Api/
   ├─ Recorderfy.UI.Service.Web/       # También puede llamarse recorderfy-client-service-web
   ├─ Recorderfy.Picture.Service.Api/
   ├─ Recorderfy.Analysis.Service.API/
   ├─ Recorderfy.User.Service.API/
   └─ Recorderfy.Completa.App/         # Opcional según tu organización
   ```

   Si tu `docker-compose.yml` está en `Recorderfy.Completa.App`, colócate dentro de esa carpeta antes de ejecutar los comandos de Docker.

4. Configurar variables mínimas antes del build:
   - Frontend (`Recorderfy.UI.Service.Web` o `recorderfy-client-service-web`): crear `.env.local` y definir `NEXT_PUBLIC_API_GATEWAY_URL=http://localhost:8080`.
   - Analysis Service: editar `Recorderfy.Analysis.Service.API/Recorderfy.Analysis.Service.API/appsettings.json` y colocar tu `Gemini:ApiKey` válida.

5. Construir imágenes y levantar todo (ejecutar donde esté el `docker-compose.yml`):
   ```powershell
   docker compose build
   docker compose up -d
   ```

6. Verificar salud de contenedores:
   ```powershell
   docker compose ps
   docker compose logs -f gateway
   ```

7. Acceder a los servicios:
   - Frontend: http://localhost:3000
   - API Gateway + Swagger: http://localhost:8080 /swagger
   - Picture Service: http://localhost:8081
   - User Service: http://localhost:8082
   - Analysis Service: http://localhost:8083
   - RabbitMQ Management: http://localhost:15672 (guest / guest)

8. Apagar y limpiar:
   ```powershell
   docker compose down            # Detiene y elimina contenedores
   docker compose down -v         # También elimina volúmenes (reinicio limpio)
   ```

9. Desarrollo fuera de Docker (opcional): levanta RabbitMQ y las bases, luego cada servicio con `dotnet run` y el frontend con `npm run dev`.

10. Problemas comunes:
    - Paths incorrectos: Verifica que los nombres de carpetas coincidan exactamente con los context establecidos en el `docker-compose.yml`.
    - Puertos ocupados: `netstat -ano | findstr :8080`.
    - Cambios no reflejados: `docker compose build --no-cache`.
    - Clave Gemini inválida: revisa conectividad y formato.

Con todos los repos presentes y la estructura correcta, el ecosistema se levanta completo.

### Prerrequisitos

```bash
# Verificar instalaciones
docker --version          # Docker 20+
docker-compose --version  # Docker Compose 2.0+
dotnet --version         # .NET SDK 8.0+
node --version           # Node.js 18+
```

### Opción 1: Despliegue con Docker Compose (Recomendado)

#### 1. Clonar el repositorio
```bash
git clone https://github.com/FernandoJ07/Recorderfy.User.Service.API.git
cd PI-Proyecto
```

#### 2. Configurar variables de entorno

**Frontend (.env.local):**
```bash
cd recorderfy-client-service-web
cp .env.example .env.local
```

Editar `.env.local`:
```env
NEXT_PUBLIC_API_GATEWAY_URL=http://localhost:8080
```

**Analysis Service:**
Editar `Recorderfy.Analysis.Service.API/Recorderfy.Analysis.Service.API/appsettings.json`:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=postgres-analysis;Port=5432;Database=analisiscognitivodb;Username=postgres;Password=postgres123;"
  },
  "Gemini": {
    "ApiKey": "YOUR_GOOGLE_GEMINI_API_KEY",
    "ApiUrl": "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent"
  }
}
```

#### 3. Construir e iniciar servicios
```bash
# Desde la raíz del proyecto
docker-compose up -d --build
```

#### 4. Verificar servicios
```bash
# Ver estado de contenedores
docker-compose ps

# Ver logs
docker-compose logs -f

# Logs de un servicio específico
docker-compose logs -f gateway
```

#### 5. Acceder a las aplicaciones

| Servicio | URL | Credenciales |
|----------|-----|--------------|
| **Frontend** | http://localhost:3000 | - |
| **API Gateway** | http://localhost:8080 | - |
| **Swagger Gateway** | http://localhost:8080/swagger | - |
| **User Service** | http://localhost:8082 | - |
| **Picture Service** | http://localhost:8081 | - |
| **Analysis Service** | http://localhost:8083 | - |
| **RabbitMQ Management** | http://localhost:15672 | guest/guest |

#### 6. Detener servicios
```bash
# Detener
docker-compose stop

# Detener y eliminar contenedores
docker-compose down

# Eliminar todo (incluyendo volúmenes)
docker-compose down -v
```

---

### Opción 2: Desarrollo Local (Sin Docker)

#### 1. Iniciar RabbitMQ
```bash
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management
```

#### 2. Iniciar PostgreSQL
```bash
# User DB
docker run -d --name postgres-users -e POSTGRES_PASSWORD=postgres123 -e POSTGRES_DB=usersdb -p 5433:5432 postgres:16-alpine

# Picture DB
docker run -d --name postgres-picture -e POSTGRES_PASSWORD=postgres123 -e POSTGRES_DB=picturedb -p 5432:5432 postgres:16-alpine

# Analysis DB
docker run -d --name postgres-analysis -e POSTGRES_PASSWORD=postgres123 -e POSTGRES_DB=analisiscognitivodb -p 5434:5432 postgres:16-alpine
```

#### 3. Inicializar bases de datos
```bash
# Analysis DB
cd Recorderfy.Analysis.Service.API
psql -h localhost -p 5434 -U postgres -d analisiscognitivodb -f database/init/database_schema_minimo.sql
```

#### 4. Iniciar User Service
```bash
cd Recorderfy.User.Service.API/Recorderfy.User.Service.API
dotnet restore
dotnet run
```

#### 5. Iniciar Picture Service
```bash
cd Recorderfy.Picture.Service.Api/Recorderfy.Picture.Service.Api
dotnet restore
dotnet run
```

#### 6. Iniciar Analysis Service
```bash
cd Recorderfy.Analysis.Service.API/Recorderfy.Analysis.Service.API
dotnet restore
dotnet run
```

#### 7. Iniciar API Gateway
```bash
cd Recorderfy.Gateway.Service.Api
dotnet restore
dotnet run
```

#### 8. Iniciar Frontend
```bash
cd recorderfy-client-service-web
npm install
npm run dev
```

---

## Documentación de Endpoints

### Autenticación

#### **POST** `/api/gateway/auth/login`
Inicia sesión con credenciales.

**Request:**
```json
{
  "email": "medico@example.com",
  "password": "Password123!"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "medico@example.com",
    "nombre": "Dr. Juan",
    "apellido": "Pérez",
    "idRol": 1,
    "rol": "Medico"
  }
}
```

#### **GET** `/api/gateway/auth/search/{nroDocumento}/{idRol}`
Busca usuario por documento y rol.

**Parámetros:**
- `nroDocumento`: string - Número de documento
- `idRol`: int - 1=Médico, 2=Paciente, 3=Cuidador

---

### Médicos

#### **POST** `/api/gateway/medicos`
Crea un nuevo médico.

**Request:**
```json
{
  "nombre": "Juan",
  "apellido": "Pérez",
  "email": "juan.perez@hospital.com",
  "password": "SecurePass123!",
  "nroDocumento": "12345678",
  "fechaNacimiento": "1980-05-15",
  "nroCelular": "555-0123",
  "direccion": "Av. Principal 123",
  "nroColegiatura": "MED-12345",
  "especialidad": "Neurología"
}
```

#### **GET** `/api/gateway/medicos`
Lista todos los médicos.

#### **GET** `/api/gateway/medicos/{id}`
Obtiene un médico por ID.

#### **PUT** `/api/gateway/medicos/{id}`
Actualiza un médico.

#### **DELETE** `/api/gateway/medicos/{id}`
Elimina un médico.

---

### Cuidadores

#### **POST** `/api/gateway/cuidadores`
Crea un nuevo cuidador.

**Request:**
```json
{
  "nombre": "María",
  "apellido": "González",
  "email": "maria.gonzalez@email.com",
  "password": "SecurePass123!",
  "nroDocumento": "87654321",
  "fechaNacimiento": "1985-03-20",
  "nroCelular": "555-0456",
  "direccion": "Calle Secundaria 456",
  "relacionPaciente": "Familiar",
  "disponibilidad": "Tiempo completo"
}
```

#### **GET** `/api/gateway/cuidadores`
Lista todos los cuidadores.

#### **GET** `/api/gateway/cuidadores/{id}`
Obtiene un cuidador por ID.

#### **PUT** `/api/gateway/cuidadores/{id}`
Actualiza un cuidador.

#### **DELETE** `/api/gateway/cuidadores/{id}`
Elimina un cuidador.

---

### Pacientes

#### **POST** `/api/gateway/pacientes`
Crea un nuevo paciente.

**Request:**
```json
{
  "nombre": "Carlos",
  "apellido": "Rodríguez",
  "email": "carlos.rodriguez@email.com",
  "password": "SecurePass123!",
  "nroDocumento": "11223344",
  "fechaNacimiento": "1950-08-10",
  "nroCelular": "555-0789",
  "direccion": "Plaza Mayor 789",
  "diagnosticoInicial": "Evaluación cognitiva inicial",
  "estadoCognitivo": "Leve",
  "medicacionActual": "Donepezilo 10mg",
  "medicoId": "550e8400-e29b-41d4-a716-446655440000",
  "cuidadorId": "660e8400-e29b-41d4-a716-446655440001"
}
```

#### **GET** `/api/gateway/pacientes`
Lista todos los pacientes.

#### **GET** `/api/gateway/pacientes/{id}`
Obtiene un paciente por ID.

#### **GET** `/api/gateway/pacientes/medico/{medicoId}`
Lista pacientes de un médico específico.

#### **GET** `/api/gateway/pacientes/cuidador/{cuidadorId}`
Lista pacientes de un cuidador específico.

#### **PUT** `/api/gateway/pacientes/{id}`
Actualiza un paciente.

#### **DELETE** `/api/gateway/pacientes/{id}`
Elimina un paciente.

---

### Fotos

#### **POST** `/api/gateway/fotos/create`
Crea una nueva foto.

**Request:**
```json
{
  "nombre": "Cocina doméstica",
  "descripcion": "Una mujer preparando el desayuno en una cocina moderna",
  "urlImagen": "https://example.com/images/cocina.jpg",
  "categoria": "Actividades cotidianas",
  "usuarioId": "550e8400-e29b-41d4-a716-446655440000"
}
```

#### **GET** `/api/gateway/fotos/all`
Lista todas las fotos.

#### **GET** `/api/gateway/fotos/{id}`
Obtiene una foto por ID.

#### **GET** `/api/gateway/fotos/user/{userId}`
Obtiene fotos de un usuario específico.

#### **PUT** `/api/gateway/fotos/update/{id}`
Actualiza una foto.

**Request:**
```json
{
  "nombre": "Cocina doméstica actualizada",
  "descripcion": "Descripción actualizada",
  "urlImagen": "https://example.com/images/cocina-v2.jpg",
  "categoria": "Actividades cotidianas"
}
```

#### **DELETE** `/api/gateway/fotos/delete/{id}`
Elimina una foto.

---

### Análisis Cognitivo

#### **POST** `/api/gateway/analisis/analizar`
Realiza un análisis cognitivo (endpoint principal).

**Request:**
```json
{
  "pacienteId": "550e8400-e29b-41d4-a716-446655440000",
  "imagenId": "770e8400-e29b-41d4-a716-446655440002",
  "descripcionPaciente": "Veo una mujer en la cocina preparando comida. Hay una cafetera y una tostadora",
  "descripcionReal": "Una mujer de mediana edad en una cocina moderna preparando el desayuno. Hay una cafetera, tostadora y varios utensilios en la encimera"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "analisisId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "pacienteId": "550e8400-e29b-41d4-a716-446655440000",
    "imagenId": "770e8400-e29b-41d4-a716-446655440002",
    "scoreSemantico": 85.5,
    "scoreObjetos": 90.0,
    "scoreAcciones": 80.0,
    "falsosObjetos": 0,
    "tiempoRespuestaSeg": 15.5,
    "coherenciaLinguistica": 88.0,
    "scoreGlobal": 86.3,
    "observaciones": "El paciente mostró buena capacidad de descripción general. Identificó correctamente los elementos principales...",
    "comparacionConBaseline": {
      "diferenciaScore": 0,
      "deterioroDetectado": false,
      "nivelCambio": "estable"
    },
    "esLineaBase": true,
    "fechaAnalisis": "2024-11-11T10:30:00Z",
    "mensaje": "Línea base establecida correctamente - Primera evaluación del paciente"
  },
  "timestamp": "2024-11-11T10:30:00Z"
}
```

**Campos de Respuesta:**

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `scoreSemantico` | float | Precisión semántica (0-100) |
| `scoreObjetos` | float | Identificación de objetos (0-100) |
| `scoreAcciones` | float | Descripción de acciones (0-100) |
| `falsosObjetos` | int | Objetos mencionados incorrectamente |
| `tiempoRespuestaSeg` | float | Tiempo de respuesta en segundos |
| `coherenciaLinguistica` | float | Coherencia del discurso (0-100) |
| `scoreGlobal` | float | Score global (0-100) |
| `nivelCambio` | string | estable/leve/moderado/severo |
| `esLineaBase` | bool | Si es la primera evaluación |

**Niveles de Deterioro:**
- **estable**: Sin cambios significativos
- **leve**: Diferencia 10-20 puntos con línea base
- **moderado**: Diferencia 20-30 puntos
- **severo**: Diferencia > 30 puntos

#### **POST** `/api/gateway/analisis/evaluacion-completa`
Procesa una evaluación completa con múltiples imágenes.

**Request:**
```json
{
  "idPaciente": "550e8400-e29b-41d4-a716-446655440000",
  "idCuidador": "660e8400-e29b-41d4-a716-446655440001",
  "fechaRealizacion": "2024-11-11T10:00:00Z",
  "puntaje": 0,
  "preguntas": [
    {
      "idPicture": "770e8400-e29b-41d4-a716-446655440002",
      "imagenUrl": "https://example.com/images/cocina.jpg",
      "descripcionReal": "Mujer preparando desayuno",
      "pacienteRespuesta": "Veo una señora cocinando"
    },
    {
      "idPicture": "880e8400-e29b-41d4-a716-446655440003",
      "imagenUrl": "https://example.com/images/parque.jpg",
      "descripcionReal": "Niños jugando en parque",
      "pacienteRespuesta": "Hay niños afuera jugando"
    }
  ]
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "evaluacionId": "9d8e7f6a-5b4c-3d2e-1f0a-8c7b6a5d4e3f",
    "pacienteId": "550e8400-e29b-41d4-a716-446655440000",
    "cuidadorId": "660e8400-e29b-41d4-a716-446655440001",
    "fechaEvaluacion": "2024-11-11T10:00:00Z",
    "totalPreguntas": 2,
    "preguntasProcesadas": 2,
    "scoreGlobalPromedio": 83.5,
    "scoreSemanticoPromedio": 85.0,
    "scoreObjetosPromedio": 87.5,
    "scoreAccionesPromedio": 80.0,
    "coherenciaPromedio": 82.0,
    "tiempoRespuestaPromedio": 30.0,
    "deterioroDetectado": false,
    "nivelDeterioroGeneral": "estable",
    "resultadosIndividuales": [
      {
        "idPicture": "770e8400-e29b-41d4-a716-446655440002",
        "analisisId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
        "scoreGlobal": 85.0,
        "nivelCambio": "estable"
      }
    ],
    "observacionesGenerales": "Evaluación completada exitosamente...",
    "recomendacionesMedicas": "Función cognitiva estable. Continuar seguimiento...",
    "esLineaBase": true
  }
}
```

#### **GET** `/api/gateway/analisis/paciente/{pacienteId}`
Obtiene historial de análisis de un paciente.

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "pacienteId": "550e8400-e29b-41d4-a716-446655440000",
      "scoreGlobal": 86.3,
      "deterioroDetectado": false,
      "esLineaBase": true,
      "fechaAnalisis": "2024-11-11T10:30:00Z"
    }
  ],
  "count": 1
}
```

#### **GET** `/api/gateway/analisis/{id}`
Obtiene un análisis específico por ID.

#### **GET** `/api/gateway/analisis/deterioro`
Lista análisis donde se detectó deterioro.

#### **GET** `/api/gateway/analisis/linea-base/{pacienteId}`
Obtiene la línea base activa de un paciente.

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "4f3e2d1c-0b9a-8765-4321-1a2b3c4d5e6f",
    "pacienteId": "550e8400-e29b-41d4-a716-446655440000",
    "scoreGlobalInicial": 86.3,
    "fechaEstablecimiento": "2024-11-11T10:30:00Z",
    "cantidadEvaluaciones": 5,
    "ultimaEvaluacion": "2024-11-15T14:20:00Z",
    "activa": true,
    "notas": "Línea base establecida automáticamente"
  }
}
```

#### **GET** `/api/gateway/analisis/health`
Health check del servicio de análisis.

**Response:**
```json
{
  "status": "healthy",
  "service": "Microservicio de Análisis Cognitivo",
  "timestamp": "2024-11-11T10:30:00Z"
}
```

---

## Modelos de Datos

### Base de Datos: User Service

#### Tabla: `usuarios`
```sql
CREATE TABLE usuarios (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    nombre VARCHAR(100) NOT NULL,
    apellido VARCHAR(100) NOT NULL,
    email VARCHAR(200) NOT NULL UNIQUE,
    password_hash VARCHAR(500) NOT NULL,
    nro_documento VARCHAR(20) NOT NULL,
    fecha_nacimiento DATE NOT NULL,
    nro_celular VARCHAR(20),
    direccion VARCHAR(300),
    id_rol INT NOT NULL CHECK (id_rol IN (1,2,3)),
    fecha_creacion TIMESTAMP DEFAULT NOW(),
    fecha_actualizacion TIMESTAMP DEFAULT NOW(),
    activo BOOLEAN DEFAULT TRUE
);
```

#### Tabla: `medicos`
```sql
CREATE TABLE medicos (
    id UUID PRIMARY KEY REFERENCES usuarios(id),
    nro_colegiatura VARCHAR(50) NOT NULL UNIQUE,
    especialidad VARCHAR(100) NOT NULL
);
```

#### Tabla: `cuidadores`
```sql
CREATE TABLE cuidadores (
    id UUID PRIMARY KEY REFERENCES usuarios(id),
    relacion_paciente VARCHAR(100),
    disponibilidad VARCHAR(200)
);
```

#### Tabla: `pacientes`
```sql
CREATE TABLE pacientes (
    id UUID PRIMARY KEY REFERENCES usuarios(id),
    diagnostico_inicial TEXT,
    estado_cognitivo VARCHAR(50),
    medicacion_actual TEXT,
    medico_id UUID REFERENCES medicos(id),
    cuidador_id UUID REFERENCES cuidadores(id)
);
```

---

### Base de Datos: Picture Service

#### Tabla: `fotos`
```sql
CREATE TABLE fotos (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    nombre VARCHAR(200) NOT NULL,
    descripcion TEXT NOT NULL,
    url_imagen VARCHAR(1000) NOT NULL,
    categoria VARCHAR(100),
    usuario_id UUID NOT NULL,
    fecha_creacion TIMESTAMP DEFAULT NOW(),
    fecha_actualizacion TIMESTAMP DEFAULT NOW(),
    activa BOOLEAN DEFAULT TRUE
);
```

---

### Base de Datos: Analysis Service

#### Tabla: `analisis_cognitivo`
```sql
CREATE TABLE analisis_cognitivo (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    paciente_id UUID NOT NULL,
    imagen_id UUID NOT NULL,
    descripcion_paciente VARCHAR(2000) NOT NULL,
    descripcion_real VARCHAR(2000) NOT NULL,
    metadata_imagen JSONB,
    
    score_semantico REAL CHECK (score_semantico BETWEEN 0 AND 100),
    score_objetos REAL CHECK (score_objetos BETWEEN 0 AND 100),
    score_acciones REAL CHECK (score_acciones BETWEEN 0 AND 100),
    falsos_objetos INTEGER CHECK (falsos_objetos >= 0),
    tiempo_respuesta_seg REAL CHECK (tiempo_respuesta_seg >= 0),
    coherencia_linguistica REAL CHECK (coherencia_linguistica BETWEEN 0 AND 100),
    score_global REAL CHECK (score_global BETWEEN 0 AND 100),
    
    observaciones VARCHAR(5000),
    diferencia_score REAL,
    deterioro_detectado BOOLEAN,
    nivel_cambio VARCHAR(50) CHECK (nivel_cambio IN ('estable', 'leve', 'moderado', 'severo')),
    
    es_linea_base BOOLEAN DEFAULT FALSE,
    linea_base_id UUID REFERENCES linea_base(id),
    
    fecha_analisis TIMESTAMP DEFAULT NOW(),
    respuesta_llm_completa JSONB
);
```

#### Tabla: `linea_base`
```sql
CREATE TABLE linea_base (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    paciente_id UUID NOT NULL,
    score_global_inicial REAL CHECK (score_global_inicial BETWEEN 0 AND 100),
    fecha_establecimiento TIMESTAMP DEFAULT NOW(),
    cantidad_evaluaciones INTEGER DEFAULT 0,
    ultima_evaluacion TIMESTAMP,
    activa BOOLEAN DEFAULT TRUE,
    notas VARCHAR(1000)
);
```

#### Tabla: `evaluacion_completa`
```sql
CREATE TABLE evaluacion_completa (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    paciente_id UUID NOT NULL,
    cuidador_id UUID NOT NULL,
    fecha_evaluacion TIMESTAMP DEFAULT NOW(),
    total_preguntas INTEGER CHECK (total_preguntas > 0),
    preguntas_procesadas INTEGER DEFAULT 0,
    
    score_global_promedio REAL CHECK (score_global_promedio BETWEEN 0 AND 100),
    score_semantico_promedio REAL,
    score_objetos_promedio REAL,
    score_acciones_promedio REAL,
    coherencia_promedio REAL,
    tiempo_respuesta_promedio REAL,
    
    deterioro_detectado BOOLEAN DEFAULT FALSE,
    nivel_deterioro_general VARCHAR(50),
    diferencia_con_linea_base REAL,
    
    observaciones_generales TEXT,
    recomendaciones_medicas TEXT,
    
    es_linea_base BOOLEAN DEFAULT FALSE,
    linea_base_id UUID REFERENCES linea_base(id),
    
    fecha_creacion TIMESTAMP DEFAULT NOW()
);
```

#### Tabla: `log_sistema`
```sql
CREATE TABLE log_sistema (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    nivel VARCHAR(20) CHECK (nivel IN ('INFO', 'WARNING', 'ERROR', 'DEBUG', 'CRITICAL')),
    componente VARCHAR(200) NOT NULL,
    mensaje VARCHAR(5000) NOT NULL,
    excepcion TEXT,
    datos_adicionales JSONB,
    fecha_registro TIMESTAMP DEFAULT NOW(),
    usuario_id UUID,
    endpoint VARCHAR(500)
);
```

---

## Flujo de Trabajo

### Flujo 1: Registro y Login de Usuario

```mermaid
sequenceDiagram
    participant C as Cliente Web
    participant G as API Gateway
    participant R as RabbitMQ
    participant U as User Service
    participant D as PostgreSQL (Users)

    C->>G: POST /api/gateway/medicos
    G->>R: Publish (user.api.medico.create)
    R->>U: Consume message
    U->>D: INSERT INTO medicos
    D-->>U: Usuario creado
    U->>R: Reply message
    R-->>G: Response
    G-->>C: 200 OK {usuario}
    
    Note over C,D: Login
    C->>G: POST /api/gateway/auth/login
    G->>R: Publish (user.api.auth.login)
    R->>U: Consume message
    U->>D: SELECT * FROM usuarios WHERE email=?
    D-->>U: Usuario encontrado
    U->>U: Verificar password
    U->>R: Reply {success, data}
    R-->>G: Response
    G-->>C: 200 OK {usuario}
```

---

### Flujo 2: Análisis Cognitivo (Primera Evaluación)

```mermaid
sequenceDiagram
    participant C as Cuidador (Cliente)
    participant G as API Gateway
    participant R as RabbitMQ
    participant A as Analysis Service
    participant AI as Google Gemini
    participant D as PostgreSQL (Analysis)

    C->>G: POST /api/gateway/analisis/analizar
    Note over C,G: {pacienteId, imagenId, descripcionPaciente, descripcionReal}
    
    G->>R: Publish (analysis.api.analizar)
    R->>A: Consume message
    
    A->>D: SELECT * FROM linea_base WHERE paciente_id=? AND activa=TRUE
    D-->>A: No existe línea base
    
    A->>AI: POST /v1beta/models/gemini-2.5-flash:generateContent
    Note over A,AI: Prompt con descripciones
    AI-->>A: JSON {scores, observaciones}
    
    A->>D: BEGIN TRANSACTION
    A->>D: INSERT INTO analisis_cognitivo (es_linea_base=TRUE)
    A->>D: INSERT INTO linea_base (score_global_inicial, activa=TRUE)
    A->>D: INSERT INTO log_sistema ('INFO', 'Línea base creada')
    A->>D: COMMIT
    
    D-->>A: Registros creados
    A->>R: Reply {success, analisisId, esLineaBase: true}
    R-->>G: Response
    G-->>C: 200 OK {análisis completo}
```

---

### Flujo 3: Análisis Cognitivo (Evaluación de Seguimiento)

```mermaid
sequenceDiagram
    participant C as Cuidador
    participant G as API Gateway
    participant R as RabbitMQ
    participant A as Analysis Service
    participant AI as Google Gemini
    participant D as PostgreSQL

    C->>G: POST /api/gateway/analisis/analizar
    G->>R: Publish
    R->>A: Consume
    
    A->>D: SELECT * FROM linea_base WHERE paciente_id=? AND activa=TRUE
    D-->>A: Línea base encontrada (score: 86.3)
    
    A->>AI: POST Gemini API
    AI-->>A: JSON {scores}
    
    A->>A: Calcular diferencia con línea base
    Note over A: score_actual - score_linea_base = -8.5
    A->>A: Determinar nivel deterioro
    Note over A: Diferencia < 10 = "estable"
    
    A->>D: INSERT INTO analisis_cognitivo (es_linea_base=FALSE)
    A->>D: UPDATE linea_base SET ultima_evaluacion=NOW()
    D-->>A: OK
    
    A->>R: Reply {esLineaBase: false, deterioroDetectado: false}
    R-->>G: Response
    G-->>C: 200 OK {comparación con baseline}
```

---

### Flujo 4: Evaluación Completa (Multi-imagen)

```mermaid
sequenceDiagram
    participant C as Cuidador
    participant G as Gateway
    participant A as Analysis Service
    participant AI as Gemini
    participant D as DB

    C->>G: POST /api/gateway/analisis/evaluacion-completa
    Note over C,G: {preguntas: [img1, img2, img3]}
    
    G->>A: RPC Call
    
    loop Para cada pregunta
        A->>AI: Analizar descripción
        AI-->>A: Scores
        A->>D: INSERT analisis_cognitivo
    end
    
    A->>A: Calcular promedios
    Note over A: scoreGlobalPromedio, semanticoPromedio, etc.
    
    A->>D: INSERT evaluacion_completa
    A->>D: UPDATE linea_base
    
    A-->>G: Response {resultadosIndividuales, promedios}
    G-->>C: 200 OK
```

---

## Seguridad

### Autenticación
- **Password Hashing**: BCrypt para almacenamiento seguro
- **Validación de credenciales**: Email + Password
- **Roles diferenciados**: Médico (1), Paciente (2), Cuidador (3)

### Comunicación
- **HTTPS**: Habilitado en producción
- **CORS**: Configurado en API Gateway
- **RabbitMQ**: Credenciales configurables (guest/guest por defecto)

### Base de Datos
- **PostgreSQL**: Autenticación por usuario/contraseña
- **Constraints**: Validaciones a nivel de base de datos
- **Índices**: Optimización de consultas

### Validación de Datos
- **Model Validation**: FluentValidation en .NET
- **Input Sanitization**: Prevención de SQL Injection
- **GUID Validation**: Formato UUID válido

---

## Monitoreo y Logs

### Logging en Analysis Service

Todos los eventos se registran en `log_sistema`:

```sql
SELECT 
    nivel, 
    componente, 
    mensaje, 
    fecha_registro 
FROM log_sistema 
ORDER BY fecha_registro DESC 
LIMIT 20;
```

**Niveles de log:**
- `INFO` - Operaciones normales
- `WARNING` - Advertencias
- `ERROR` - Errores manejados
- `CRITICAL` - Errores críticos
- `DEBUG` - Debugging

### Health Checks

Cada servicio expone un endpoint de salud:

```bash
# Gateway
curl http://localhost:8080/api/gateway/health

# Analysis Service
curl http://localhost:8083/api/analisis/health
```

### RabbitMQ Management

Interfaz web para monitorear colas:
```
URL: http://localhost:15672
Usuario: guest
Password: guest
```

**Métricas disponibles:**
- Mensajes en cola
- Tasa de publicación/consumo
- Conexiones activas
- Exchanges y bindings

### Docker Logs

```bash
# Ver logs en tiempo real
docker-compose logs -f

# Logs de un servicio específico
docker-compose logs -f analysisapi

# Últimas 100 líneas
docker-compose logs --tail=100 gateway
```

---

## Testing

### Tests Unitarios

Cada microservicio incluye proyecto de tests:

```
Recorderfy.Analysis.Service.Test/
├── Controllers/
│   └── AnalisisControllerTests.cs
├── Helpers/
│   └── TestHelpers.cs
└── README.md
```

**Ejecutar tests:**
```bash
cd Recorderfy.Analysis.Service.API
dotnet test
```

### Tests de Integración

Usar Postman Collection incluida:

```bash
# Importar colección
Recorderfy.Analysis.Service.API/Recorderfy_Analisis_API.postman_collection.json

# Configurar variables
base_url = http://localhost:8080
```

### Pruebas Manuales con cURL

```bash
# Health Check
curl http://localhost:8080/api/gateway/analisis/health

# Login
curl -X POST http://localhost:8080/api/gateway/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"Test123!"}'

# Análisis
curl -X POST http://localhost:8080/api/gateway/analisis/analizar \
  -H "Content-Type: application/json" \
  -d '{
    "pacienteId":"550e8400-e29b-41d4-a716-446655440000",
    "imagenId":"770e8400-e29b-41d4-a716-446655440002",
    "descripcionPaciente":"Test",
    "descripcionReal":"Test real"
  }'
```

---

## Troubleshooting

### Problema: Contenedores no inician

```bash
# Ver logs detallados
docker-compose logs

# Verificar puertos ocupados
netstat -ano | findstr :8080
netstat -ano | findstr :5672

# Eliminar contenedores y volúmenes
docker-compose down -v
docker-compose up -d --build
```

### Problema: Error de conexión a PostgreSQL

```bash
# Verificar que PostgreSQL está corriendo
docker-compose ps

# Reiniciar servicio de base de datos
docker-compose restart postgres-analysis

# Ver logs de PostgreSQL
docker-compose logs postgres-analysis
```

### Problema: RabbitMQ no responde

```bash
# Verificar estado
docker-compose logs rabbitmq

# Acceder a Management UI
# http://localhost:15672

# Reiniciar RabbitMQ
docker-compose restart rabbitmq
```

### Problema: Gemini API Key inválida

Editar `appsettings.json` en Analysis Service:
```json
{
  "Gemini": {
    "ApiKey": "YOUR_VALID_API_KEY"
  }
}
```

### Problema: Frontend no conecta con Gateway

Verificar `.env.local`:
```env
NEXT_PUBLIC_API_GATEWAY_URL=http://localhost:8080
```

---

## Recursos Adicionales

### Documentación Específica

- [Analysis Service - README](Recorderfy.Analysis.Service.API/README.md)
- [Analysis Service - API Documentation](Recorderfy.Analysis.Service.API/API_DOCUMENTATION.md)
- [Picture Service - README](Recorderfy.Picture.Service.Api/README.md)
- [Postman Collection](Recorderfy.Analysis.Service.API/Recorderfy_Analisis_API.postman_collection.json)

### Tecnologías Utilizadas

- [.NET 8 Documentation](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-8)
- [Next.js Documentation](https://nextjs.org/docs)
- [RabbitMQ Documentation](https://www.rabbitmq.com/documentation.html)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Google Gemini API](https://ai.google.dev/docs)
- [Docker Documentation](https://docs.docker.com/)

---

## Contribución

### Guía para Contribuir

1. **Fork el repositorio**
2. **Crear rama feature**: `git checkout -b feature/nueva-funcionalidad`
3. **Commit cambios**: `git commit -m 'Add: nueva funcionalidad'`
4. **Push a la rama**: `git push origin feature/nueva-funcionalidad`
5. **Crear Pull Request**

### Estándares de Código

- **C#**: Seguir convenciones de Microsoft
- **TypeScript**: ESLint + Prettier
- **Commits**: Conventional Commits
- **Tests**: Cobertura mínima 70%

### Estructura de Commits

```
feat: Nueva funcionalidad
fix: Corrección de bug
docs: Cambios en documentación
style: Formato, punto y coma, etc
refactor: Refactorización de código
test: Añadir tests
chore: Mantenimiento
```

---

## Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT.

---

## Equipo de Desarrollo

**Recorderfy Team**
- Arquitectura y Backend: [Equipo Backend]
- Frontend: [Equipo Frontend]
- DevOps: [Equipo DevOps]
- QA: [Equipo QA]

---

## Soporte

Para problemas, preguntas o sugerencias:

- **Issues**: [GitHub Issues](https://github.com/FernandoJ07/Recorderfy.User.Service.API/issues)
- **Email**: soporte@recorderfy.com
- **Documentación**: Ver carpetas README de cada microservicio

---

## Casos de Uso

### Caso de Uso 1: Médico Crea Paciente y Realiza Primera Evaluación

1. Médico se registra en el sistema
2. Médico inicia sesión
3. Médico crea perfil de nuevo paciente
4. Cuidador inicia sesión
5. Cuidador accede al banco de fotos
6. Cuidador inicia evaluación con imagen seleccionada
7. Paciente describe la imagen
8. Sistema analiza con Gemini AI
9. Sistema crea línea base automáticamente
10. Médico visualiza resultados en dashboard

### Caso de Uso 2: Seguimiento Longitudinal

1. Cuidador inicia nueva evaluación (1 mes después)
2. Paciente describe otra imagen
3. Sistema compara con línea base
4. Sistema detecta deterioro leve (-15 puntos)
5. Sistema genera alerta
6. Médico recibe notificación
7. Médico revisa comparación histórica
8. Médico ajusta plan de tratamiento

---

## Roadmap

### Versión 1.1 (Q1 2025)
- [ ] Notificaciones en tiempo real (SignalR)
- [ ] Dashboard con gráficos de evolución
- [ ] Exportación de reportes PDF
- [ ] API de análisis de voz

### Versión 1.2 (Q2 2025)
- [ ] Autenticación JWT
- [ ] Roles y permisos granulares
- [ ] Integración con sistemas hospitalarios (HL7/FHIR)
- [ ] App móvil (React Native)

### Versión 2.0 (Q3 2025)
- [ ] Machine Learning para predicción de deterioro
- [ ] Análisis multimodal (voz + texto + imagen)
- [ ] Blockchain para historial médico inmutable
- [ ] Internacionalización (i18n)

---

<div align="center">

**Hecho por el equipo de Recorderfy**

**Dale una estrella a este proyecto si te ha sido útil**

[Volver arriba](#recorderfy---sistema-de-análisis-cognitivo-para-detección-temprana-de-alzheimer)

</div>
