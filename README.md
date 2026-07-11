# Sistema de Autolavado

Sistema de información para la gestión de servicios, clientes y empleados en un entorno de autolavado.

## Resumen Técnico

* **Backend:** Node.js, TypeScript, Express
* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **Base de datos:** PostgreSQL
* **ORM:** Sequelize
* **Autenticación:** JSON Web Tokens (JWT), Bcryptjs
* **Despliegue:** Docker, Docker Compose, render.yaml

## Arquitectura

El proyecto está diseñado con una arquitectura monolítica donde el servidor Node.js (Express) expone una API REST y, simultáneamente, sirve los archivos estáticos del frontend. 

El backend implementa un patrón de diseño en capas para asegurar la separación de responsabilidades:
1. **Capa de Enrutamiento (`routes/`)**: Define los endpoints y aplica el middleware de autenticación.
2. **Capa de Controladores (`controllers/`)**: Gestiona la entrada HTTP y la respuesta.
3. **Capa de Repositorios (`repositories/`)**: Abstrae las consultas directas a la base de datos a través de los modelos de Sequelize.
4. **Capa de Modelos (`models/`)**: Define la estructura y relaciones de las tablas en PostgreSQL.

## Flujo General de la Aplicación

1. El cliente (navegador) solicita la URL principal.
2. Express sirve el documento estático `index.html` (y sus assets en `/frontend`).
3. El código JavaScript del cliente interactúa con la interfaz y envía peticiones asíncronas (`fetch`) a la ruta `/api/*`.
4. El middleware intercepta la petición para validar el token JWT.
5. El controlador correspondiente recibe la petición, consulta la base de datos mediante su repositorio asociado, y responde con una estructura JSON.
6. El frontend actualiza el DOM (Data Object Model) con los nuevos datos.

## Módulos de la API

La API REST cuenta con los siguientes módulos de negocio:

* **Autenticación:** Validación de credenciales de usuario y generación de tokens JWT.
* **Clientes:** Registro, consulta y modificación de información de clientes.
* **Vehículos:** Gestión del parque automotor, asociados a su respectivo cliente.
* **Servicios:** Catálogo de servicios de lavado ofrecidos.
* **Empleados:** Control del personal del autolavado.
* **Órdenes de Lavado:** Módulo principal para crear, actualizar y listar servicios en progreso, finalizados o cancelados, incluyendo la creación por lotes (batch).

## Buenas Prácticas Implementadas

* **Patrón Repositorio:** Abstracción del acceso a datos para desacoplar los controladores de la persistencia directa.
* **Control de Acceso (CORS):** Limitación de orígenes permitidos configurables por variables de entorno de producción.
* **Seguridad en Rutas:** Protección de endpoints sensibles utilizando middleware para la validación de firmas JWT.
* **Infraestructura como Código (IaC):** Definición declarativa de la infraestructura mediante archivos `docker-compose.yml` y `render.yaml`.

## Estructura de Directorios

```text
/
├── frontend/             
│   ├── css/              
│   ├── js/               
│   └── *.html            
├── src/                  
│   ├── config/           
│   ├── controllers/      
│   ├── middleware/       
│   ├── models/           
│   ├── repositories/     
│   ├── routes/           
│   └── index.ts          
├── dist/                 
├── docker-compose.yml    
├── Dockerfile            
├── render.yaml           
├── package.json          
└── tsconfig.json         
```

## Requisitos Previos

* Node.js (v18 o superior)
* PostgreSQL (Si se ejecuta localmente sin contenedores)
* Docker y Docker Compose (Opcional, para ejecución en contenedores)

## Instalación

```bash
git clone <URL_DEL_REPOSITORIO>
cd CARWASH-SARA-MATEO
npm install
```

## Ejecución

### Mediante Docker Compose

La forma más directa de ejecutar la aplicación, incluyendo una instancia de PostgreSQL en el puerto `5433`:

```bash
docker-compose up --build
```

### Entorno de Desarrollo (Local)

Para ejecutar sin Docker, se debe asegurar que PostgreSQL esté en ejecución y los datos de conexión coincidan con los definidos en código. Luego:

```bash
npm run dev
```

La aplicación quedará disponible en `http://localhost:3000`.

## Scripts Disponibles

| Script | Descripción |
| --- | --- |
| `npm run start` | Inicializa la aplicación en producción utilizando el código compilado (`dist/index.js`) e invoca `sync.js`. |
| `npm run build` | Transpila el código fuente TypeScript (`src/`) a JavaScript nativo (`dist/`). |
| `npm run dev` | Ejecuta el entorno de desarrollo con `nodemon` recargando automáticamente ante cambios en el código. |
| `npm run sync` | Ejecuta el script de sincronización de tablas de Sequelize con la base de datos PostgreSQL. |

## Licencia

Este proyecto se distribuye bajo la licencia **ISC**.
