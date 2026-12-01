# Servify — Plataforma de Servicios Profesionales

Servify es una plataforma web que conecta a usuarios con profesionales independientes que ofrecen diferentes servicios en Bucaramanga y su área metropolitana. Su objetivo es facilitar la búsqueda de servicios confiables mediante perfiles profesionales, categorías, ubicación y valoraciones.

La plataforma cuenta con un modelo de negocio basado en suscripciones para profesionales, mientras que los usuarios pueden buscar y consultar servicios gratuitamente.

**[Ver aplicación](https://servify.vercel.app)**

---

## Características principales

### Para clientes

- Búsqueda de profesionales por categoría y ubicación.
- Consulta de perfiles profesionales y sus servicios.
- Visualización de valoraciones y reseñas.
- Filtros para facilitar la búsqueda de servicios.
- Acceso gratuito a la plataforma.

### Para profesionales

- Creación y personalización de perfiles profesionales.
- Exhibición de fotografías de trabajos realizados.
- Mayor visibilidad mediante planes de suscripción.
- Herramientas para fortalecer su presencia en la plataforma.

### Planes de suscripción

| Plan | Precio mensual | Características |
|---|---:|---|
| Básico | $35.000 COP | Perfil profesional y hasta 5 fotografías. |
| Premium | $62.000 COP | Hasta 20 fotografías, estadísticas, distintivo y prioridad en búsquedas. |

Los clientes pueden utilizar las funcionalidades de búsqueda sin necesidad de adquirir una suscripción.

---

## Tecnologías utilizadas

### Frontend

- **React 18:** construcción de interfaces de usuario.
- **TypeScript:** tipado estático y organización del código.
- **Vite:** entorno de desarrollo y compilación.
- **Tailwind CSS:** diseño y estilos de la interfaz.
- **Lucide React:** biblioteca de iconos.

### Backend

- **Java 17:** lenguaje de programación.
- **Spring Boot 3.2:** desarrollo de servicios backend.
- **Spring Web:** construcción de servicios REST.
- **Lombok:** reducción de código repetitivo.
- **Maven:** gestión de dependencias y construcción del proyecto.

---

## Arquitectura del proyecto

El proyecto utiliza una arquitectura cliente-servidor, en la que el frontend consume los servicios REST proporcionados por el backend.

```text
Servify/
│
├── backend/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/servify/
│   │       │   ├── config/
│   │       │   ├── controller/
│   │       │   ├── model/
│   │       │   └── service/
│   │       │
│   │       └── resources/
│   │           └── application.properties
│   │
│   └── pom.xml
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── layout/
    │   │   └── sections/
    │   │
    │   ├── services/
    │   ├── types/
    │   ├── App.tsx
    │   └── main.tsx
    │
    ├── package.json
    └── vite.config.ts
```

### Organización del backend

- `config/`: configuración de la aplicación, incluyendo CORS.
- `controller/`: controladores encargados de recibir las solicitudes HTTP.
- `model/`: modelos y objetos utilizados para representar la información.
- `service/`: lógica de negocio de la aplicación.

### Organización del frontend

- `components/layout/`: componentes generales de la interfaz, como encabezado y pie de página.
- `components/sections/`: secciones principales de la aplicación.
- `services/`: servicios encargados de la comunicación con el backend.
- `types/`: interfaces y definiciones de tipos de TypeScript.

---

## Requisitos previos

Para ejecutar el proyecto localmente se necesita:

| Herramienta | Versión |
|---|---|
| Java JDK | 17 o superior |
| Maven | 3.8 o superior |
| Node.js | 18 o superior |
| pnpm | Gestor de paquetes |

---

## Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/Julian0125/Servify.git

cd Servify
```

### 2. Ejecutar el backend

Ingresar a la carpeta del backend:

```bash
cd backend
```

Ejecutar con Maven Wrapper:

```bash
./mvnw spring-boot:run
```

En Windows:

```bash
mvnw.cmd spring-boot:run
```

También se puede ejecutar utilizando Maven instalado:

```bash
mvn spring-boot:run
```

El servidor estará disponible en:

```text
http://localhost:8080
```

### 3. Ejecutar el frontend

Abrir otra terminal desde la carpeta raíz del proyecto:

```bash
cd frontend
```

Instalar las dependencias:

```bash
pnpm install
```

Iniciar el servidor de desarrollo:

```bash
pnpm dev
```

La aplicación estará disponible en:

```text
http://localhost:5173
```

---

## API REST

El backend proporciona endpoints para consultar la información utilizada por la plataforma.

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/professionals` | Obtener profesionales. |
| GET | `/api/professionals?query=&location=&categoryId=` | Buscar profesionales mediante filtros. |
| GET | `/api/professionals/{id}` | Consultar el detalle de un profesional. |
| GET | `/api/professionals/featured` | Obtener profesionales destacados. |
| GET | `/api/professionals/category/{categoryId}` | Consultar profesionales por categoría. |
| GET | `/api/categories` | Obtener categorías de servicios. |
| GET | `/api/subscriptions` | Consultar planes de suscripción. |
| GET | `/api/testimonials` | Obtener testimonios. |
| GET | `/api/business/metrics` | Consultar métricas del modelo de negocio. |

---

## Modo de demostración

La aplicación cuenta con un modo de demostración que permite visualizar la interfaz cuando el backend no se encuentra disponible.

En este escenario, el frontend utiliza datos de prueba (*mock data*) y muestra un indicador de modo demo.

Para probar la integración completa, se recomienda ejecutar primero el backend y posteriormente el frontend.

---

## Modelo de negocio

Servify implementa un modelo de negocio basado en suscripciones para los profesionales que desean ofrecer sus servicios dentro de la plataforma.

Su propuesta contempla:

- Análisis del mercado y público objetivo.
- Propuesta de valor para clientes y profesionales.
- Planes de suscripción y fuentes de ingresos.
- Estrategias de posicionamiento y visibilidad.
- Proyecciones financieras.
- Análisis de riesgos.

---

## Contexto académico

Servify es un proyecto académico desarrollado en el marco de Ingeniería de Software de la **Universidad Industrial de Santander (UIS)**.

El proyecto aplica conocimientos de ingeniería de software, desarrollo web, arquitectura cliente-servidor, programación backend y construcción de interfaces de usuario.

---

<p align="center">
  Desarrollado como proyecto académico de Ingeniería de Software.
</p>
