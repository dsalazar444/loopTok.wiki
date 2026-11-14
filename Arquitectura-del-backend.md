# Arquitectura del backend — LoopTok

## 1. Descripción general

El backend de LoopTok se desarrollará utilizando **FastAPI (Python)** y seguirá una arquitectura **modular por funcionalidades (feature-based)**.

Cada módulo agrupará los componentes relacionados con una funcionalidad del sistema, manteniendo una separación clara entre las rutas HTTP, la lógica de negocio, la validación de datos y la persistencia.

### Objetivos

- Facilitar el mantenimiento y la escalabilidad del código.
- Separar las responsabilidades de cada componente.
- Permitir el desarrollo independiente de funcionalidades.
- Favorecer la reutilización de componentes compartidos.
- Facilitar la implementación de pruebas unitarias y de integración.

> **Nota:** La organización modular no implica una arquitectura de microservicios. Inicialmente, el backend será una única aplicación FastAPI organizada internamente en módulos.

---

## 2. Arquitectura: Feature-Based

```text
backend/
├── app/
│   ├── __init__.py
│   ├── main.py
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py
│   │   ├── security.py
│   │   └── dependencies.py
│   │
│   ├── modules/
│   │   ├── __init__.py
│   │   │
│   │   ├── auth/
│   │   │   ├── __init__.py
│   │   │   ├── router.py
│   │   │   ├── service.py
│   │   │   └── schemas.py
│   │   │
│   │   ├── users/
│   │   │   ├── __init__.py
│   │   │   ├── router.py
│   │   │   ├── service.py
│   │   │   ├── schemas.py
│   │   │   └── models.py
│   │   │
│   │   ├── videos/
│   │   │   ├── __init__.py
│   │   │   ├── router.py
│   │   │   ├── service.py
│   │   │   ├── schemas.py
│   │   │   └── models.py
│   │   │
│   │   ├── interactions/
│   │   │   ├── __init__.py
│   │   │   ├── router.py
│   │   │   ├── service.py
│   │   │   └── schemas.py
│   │   │
│   │   └── analytics/
│   │       ├── __init__.py
│   │       ├── router.py
│   │       ├── service.py
│   │       └── schemas.py
│   │
│   ├── db/
│   │   ├── __init__.py
│   │   ├── session.py
│   │   └── base.py
│   │
│   └── integrations/
│       ├── __init__.py
│       └── kafka/
│           ├── __init__.py
│           └── producer.py
│
├── tests/
├── .env.example
├── .gitignore
├── pyproject.toml
└── README.md
```

> Esta estructura representa la organización objetivo del proyecto. Los archivos y módulos se crearán progresivamente según las funcionalidades implementadas.

---

## 3. Responsabilidad de archivos

### 3.1. Punto de entrada de la aplicación

| Archivo | Responsabilidad |
|---|---|
| `app/main.py` | Inicializa la aplicación FastAPI, configura los componentes globales y registra los routers de cada módulo. |
| `__init__.py` | Identifica explícitamente los directorios como paquetes Python. Puede permanecer vacío. |

### 3.2. Core

Contiene configuraciones y funcionalidades transversales compartidas por diferentes módulos.

| Archivo | Responsabilidad |
|---|---|
| `core/config.py` | Centraliza la configuración de la aplicación, incluyendo variables de entorno, conexiones y parámetros generales. |
| `core/security.py` | Implementa utilidades de seguridad compartidas, como hashing de contraseñas, generación y validación de JWT. |
| `core/dependencies.py` | Define dependencias reutilizables de FastAPI, por ejemplo, obtener el usuario autenticado mediante `Depends`. |

### 3.3. Modulos

Cada módulo implementa una funcionalidad específica y organiza sus componentes de acuerdo con sus responsabilidades.

#### Archivos comunes

| Archivo | Responsabilidad |
|---|---|
| `router.py` | Define los endpoints HTTP, recibe las peticiones, utiliza los schemas y delega las operaciones al servicio correspondiente. |
| `service.py` | Implementa la lógica de negocio, las reglas y las operaciones de la funcionalidad. |
| `schemas.py` | Define los modelos Pydantic para validar datos de entrada y estructurar las respuestas de la API. |
| `models.py` | Define los modelos de persistencia y sus relaciones, por ejemplo mediante SQLAlchemy. |

Si la lógica de persistencia crece, se podrá introducir un archivo `repository.py` dentro de cada módulo para encapsular las consultas y operaciones de acceso a datos.

#### Módulos del sistema

| Módulo | Responsabilidad |
|---|---|
| `auth/` | Registro, inicio de sesión, autenticación y gestión de credenciales. |
| `users/` | Gestión de usuarios, información del perfil y datos asociados. |
| `videos/` | Gestión de videos, sus metadatos y recuperación del contenido para el feed. |
| `interactions/` | Gestión de interacciones del usuario con los videos, como likes y la opción «No me interesa». |
| `analytics/` | Recepción y procesamiento de eventos de visualización, duración de sesiones y otras métricas de comportamiento. |

### 3.4. Base de datos

Agrupa las configuraciones compartidas de persistencia.

| Archivo | Responsabilidad |
|---|---|
| `db/session.py` | Configura el motor de base de datos y administra la creación de sesiones de acceso. |
| `db/base.py` | Centraliza la clase base declarativa utilizada por los modelos ORM, si se emplea SQLAlchemy. |

Los modelos específicos de cada funcionalidad se mantienen dentro de su módulo correspondiente.

### 3.5. Integraciones

Contiene los componentes encargados de comunicarse con sistemas externos.

| Archivo | Responsabilidad |
|---|---|
| `integrations/kafka/producer.py` | Encapsula la conexión y publicación de eventos hacia el bróker de Apache Kafka. |

La lógica de negocio no debe depender directamente de los detalles técnicos del cliente de Kafka.

### 3.6. Tests y Configuración

| Archivo o directorio | Responsabilidad |
|---|---|
| `tests/` | Contiene pruebas unitarias y de integración del backend. |
| `.env.example` | Documenta las variables de entorno necesarias, sin incluir credenciales reales. |
| `.gitignore` | Excluye archivos temporales, entornos virtuales, credenciales y otros archivos que no deben versionarse. |
| `pyproject.toml` | Define dependencias, metadatos y configuraciones de las herramientas del proyecto. |
| `README.md` | Documenta los requisitos, instalación, configuración y ejecución del backend. |

---

## 4. Flujo de una request 

El procesamiento general de una petición HTTP sigue este flujo:

```text
Frontend (React)
       |
       | HTTP Request
       v
FastAPI Application
       |
       v
router.py
       |
       | Request validation (Pydantic schemas)
       v
service.py
       |
       | Business logic
       v
Database / External Integrations
       |
       v
service.py
       |
       v
router.py
       |
       | HTTP Response
       v
Frontend (React)
```

**Responsabilidades durante el flujo:**

1. **Router:** recibe la petición HTTP y delega la operación.
2. **Schemas:** validan automáticamente los datos de entrada y definen las estructuras de respuesta.
3. **Service:** ejecuta las reglas de negocio.
4. **Persistence / Integrations:** realizan las operaciones necesarias sobre la base de datos o sistemas externos.
5. **Router:** devuelve una respuesta HTTP con el código de estado correspondiente.

La validación declarada en los schemas de entrada ocurre durante el procesamiento de la petición de FastAPI, antes de ejecutar la función del endpoint.

---

## 5. Convenciones de desarrollo

Para mantener la consistencia del proyecto se seguirán las siguientes convenciones:

- **Lenguaje:** nombres de variables, funciones, clases, archivos y comentarios en inglés.
- **Nombramiento:** `snake_case` para archivos, variables y funciones; `PascalCase` para clases.
- **Única responsabilidas:** cada archivo debe tener una responsabilidad claramente definida.
- **Router delgados:** los routers no deben contener lógica de negocio compleja.
- **Logica de negocio:** las reglas de negocio deben centralizarse en los servicios.
- **Validación de data:** las entradas y salidas de la API deben definirse mediante schemas Pydantic.
- **Configuración:** las credenciales y configuraciones dependientes del entorno deben gestionarse mediante variables de entorno.
- **Modularidad:** cada funcionalidad debe mantenerse dentro de su módulo, evitando dependencias innecesarias entre módulos.
- **Testing:** las funcionalidades deben diseñarse de manera que puedan probarse de forma aislada.

---

## 6. Consideraciones arquitéctonicas

La arquitectura propuesta es flexible y podrá evolucionar según las necesidades del proyecto.

No es obligatorio que todos los módulos contengan exactamente los mismos archivos. Por ejemplo, un módulo que no defina entidades persistentes no necesita `models.py`.

De igual forma, no se crearán capas o abstracciones adicionales hasta que exista una necesidad concreta.

Para LoopTok, el procesamiento analítico posterior a la publicación de eventos en Kafka podrá desarrollarse como un componente independiente del backend FastAPI. El directorio `analytics/` no implica que todo el procesamiento de datos deba ejecutarse dentro de la API.

**Principio general:** mantener una separación clara de responsabilidades sin introducir complejidad arquitectónica innecesaria.