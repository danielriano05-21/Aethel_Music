# AETHEL MUSIC

**Aplicación web de gestión y reproducción musical**

## 1. Descripción del proyecto

Aethel Music es una aplicación web orientada a la gestión, organización y reproducción de bibliotecas musicales. El sistema integra funcionalidades para administrar pistas de audio, crear listas de reproducción, gestionar canciones favoritas, configurar efectos de sonido y utilizar pads de audio distribuidos en decks.

El proyecto está desarrollado mediante una arquitectura organizada por capas, con separación entre frontend, backend y base de datos relacional.

La aplicación busca ofrecer una experiencia de usuario enfocada en la administración de contenido musical y el control de herramientas de reproducción y edición de audio desde una interfaz web.

## 2. Objetivos del sistema

- Permitir el registro y autenticación de usuarios.
- Gestionar perfiles y configuraciones personales.
- Importar y administrar archivos de audio.
- Organizar pistas musicales en listas de reproducción.
- Gestionar canciones favoritas.
- Reproducir pistas almacenadas en la biblioteca.
- Administrar efectos de sonido.
- Asignar efectos a pads organizados por decks.
- Gestionar grabaciones de audio.
- Proporcionar funcionalidades administrativas para la gestión de usuarios.

## 3. Tecnologías utilizadas

### Frontend

| Tecnología | Función |
|---|---|
| React 19 | Construcción de interfaces de usuario |
| JavaScript / JSX | Desarrollo de componentes y lógica del cliente |
| Vite 8 | Entorno de desarrollo y compilación |
| React Router DOM 7 | Navegación entre vistas |
| LameJS | Procesamiento relacionado con audio MP3 |
| CSS | Estilos y presentación de interfaces |
| Fetch API | Comunicación con el backend |

### Backend

| Tecnología | Función |
|---|---|
| Python | Lenguaje principal del servidor |
| FastAPI | Desarrollo de API REST |
| Uvicorn | Servidor ASGI |
| SQLAlchemy 2 | ORM y gestión de persistencia |
| Pydantic 2 | Validación y estructuración de datos |
| Pydantic Settings | Administración de configuración |
| PostgreSQL | Sistema de gestión de base de datos |
| psycopg2 | Conector de PostgreSQL |
| python-jose | Gestión de tokens JWT |
| Passlib | Manejo de contraseñas |
| bcrypt | Hash de contraseñas |
| Mutagen | Lectura de metadatos de audio |
| python-multipart | Recepción de archivos mediante formularios multipart |

### Herramientas complementarias

- npm: administración de dependencias del frontend.
- Git: control de versiones.
- Visual Studio Code: entorno de desarrollo.
- Swagger UI: documentación interactiva de la API.
- ReDoc: documentación alternativa de la API.

## 4. Arquitectura del proyecto

Aethel Music utiliza una organización basada en el patrón MVC (Modelo-Vista-Controlador), complementada con una separación de responsabilidades en servicios, esquemas, rutas y componentes.

La solución se divide en tres partes principales:

### 4.1. Frontend

Responsable de la interfaz gráfica, navegación, interacción con el usuario, reproducción y consumo de los servicios del backend.

Está desarrollado con React y JavaScript, utilizando componentes reutilizables, páginas, hooks y servicios de comunicación con la API.

### 4.2. Backend

Responsable de la lógica de negocio, autenticación, validación, administración de archivos, procesamiento de solicitudes y comunicación con la base de datos.

Su organización contempla:

- Controllers: controladores de las operaciones.
- Models: modelos de persistencia.
- Routes: definición de endpoints.
- Schemas: validación de datos.
- Services: lógica de negocio.
- Core: configuración y dependencias.
- Utils: herramientas auxiliares.
- Storage: almacenamiento de archivos multimedia.

### 4.3. Base de datos

Se utiliza PostgreSQL como sistema de gestión de base de datos relacional.

SQLAlchemy permite gestionar la persistencia y establecer la comunicación entre las entidades del sistema y la base de datos.

## 5. Estructura del proyecto

La siguiente estructura corresponde al árbol de directorios proporcionado durante el desarrollo.

```text
Aethel_Music_PRO/
│
├── BackEnd/
│   │
│   ├── Controllers/
│   │   ├── __init__.py
│   │   ├── admin_usuario_controller.py
│   │   ├── auth_controller.py
│   │   ├── configuracion_controller.py
│   │   ├── efecto_controller.py
│   │   ├── favorito_controller.py
│   │   ├── grabacion_controller.py
│   │   ├── pad_controller.py
│   │   ├── pista_controller.py
│   │   ├── playlist_controller.py
│   │   ├── playlist_pista_controller.py
│   │   └── usuario_controller.py
│   │
│   ├── Core/
│   │   ├── __init__.py
│   │   ├── config.py
│   │   ├── dependencies.py
│   │   └── security.py
│   │
│   ├── db/
│   │   ├── __init__.py
│   │   ├── database.py
│   │   └── database.sql
│   │
│   ├── Models/
│   │   ├── __init__.py
│   │   ├── configuracion.py
│   │   ├── efecto.py
│   │   ├── favorito.py
│   │   ├── grabacion.py
│   │   ├── pad.py
│   │   ├── pista.py
│   │   ├── playlist.py
│   │   ├── playlist_pista.py
│   │   └── usuario.py
│   │
│   ├── Routes/
│   │   ├── __init__.py
│   │   ├── admin_usuario_routes.py
│   │   ├── auth_routes.py
│   │   ├── configuracion_routes.py
│   │   ├── efecto_routes.py
│   │   ├── favorito_routes.py
│   │   ├── grabacion_routes.py
│   │   ├── pad_routes.py
│   │   ├── pista_routes.py
│   │   ├── playlist_pista_routes.py
│   │   ├── playlist_routes.py
│   │   └── usuario_routes.py
│   │
│   ├── Schemas/
│   │   ├── __init__.py
│   │   ├── configuracion.py
│   │   ├── efecto.py
│   │   ├── favorito.py
│   │   ├── grabacion.py
│   │   ├── pad.py
│   │   ├── pista.py
│   │   ├── playlist.py
│   │   ├── playlist_pista.py
│   │   └── usuario.py
│   │
│   ├── Services/
│   │   ├── __init__.py
│   │   ├── admin_usuario_service.py
│   │   ├── auth_service.py
│   │   ├── configuracion_service.py
│   │   ├── efecto_service.py
│   │   ├── favorito_service.py
│   │   ├── grabacion_service.py
│   │   ├── pad_service.py
│   │   ├── pista_service.py
│   │   ├── playlist_pista_service.py
│   │   ├── playlist_service.py
│   │   └── usuario_service.py
│   │
│   ├── Storage/
│   │   ├── covers/
│   │   ├── effects/
│   │   ├── music/
│   │   └── recordings/
│   │
│   ├── Utils/
│   │   ├── __init__.py
│   │   ├── audio_validator.py
│   │   ├── auth.py
│   │   └── file_manager.py
│   │
│   ├── .env
│   ├── .env.example
│   ├── .gitignore
│   ├── main.py
│   └── requirements.txt
│
├── FrontEnd/
│   │
│   ├── src/
│   │   ├── assets/
│   │   │   └── img/
│   │   │       ├── Albumes/
│   │   │       ├── configuracion/
│   │   │       ├── DJ_icons/
│   │   │       ├── navbar/
│   │   │       ├── reproductor_icons/
│   │   │       ├── logoblanco.png
│   │   │       ├── Logotext.png
│   │   │       └── Logotri.png
│   │   │
│   │   ├── components/
│   │   │   ├── albumes/
│   │   │   │   ├── configuraciondelAlbum.jsx
│   │   │   │   ├── crearAlbum.jsx
│   │   │   │   ├── favoritos.jsx
│   │   │   │   ├── listacanciones.jsx
│   │   │   │   ├── listadeAlbums.jsx
│   │   │   │   └── seleccionar.jsx
│   │   │   │
│   │   │   ├── configuracion/
│   │   │   │   └── personalizar.jsx
│   │   │   │
│   │   │   ├── consola/
│   │   │   │   ├── deckA.jsx
│   │   │   │   ├── deckB.jsx
│   │   │   │   ├── EffectManagerModal.jsx
│   │   │   │   └── mixer.jsx
│   │   │   │
│   │   │   ├── registro/
│   │   │   │   ├── formularioini.jsx
│   │   │   │   └── formularioregi.jsx
│   │   │   │
│   │   │   ├── filter.jsx
│   │   │   ├── List.jsx
│   │   │   └── Navbar.jsx
│   │   │
│   │   ├── hooks/
│   │   │   └── useLibrary.js
│   │   │
│   │   ├── pages/
│   │   │   ├── albumes.jsx
│   │   │   ├── config.jsx
│   │   │   ├── consol.jsx
│   │   │   ├── home.jsx
│   │   │   ├── iniciar_sesion.jsx
│   │   │   ├── perfil.jsx
│   │   │   ├── registro.jsx
│   │   │   └── usuario.jsx
│   │   │
│   │   ├── services/
│   │   │   └── api.js
│   │   │
│   │   ├── styles/
│   │   │   ├── interfaces_navbar/
│   │   │   │   ├── albumes.css
│   │   │   │   ├── config.css
│   │   │   │   ├── configAlbum.css
│   │   │   │   ├── consol.css
│   │   │   │   ├── home.css
│   │   │   │   ├── iniciar_sesion.css
│   │   │   │   ├── list.css
│   │   │   │   ├── perfil.css
│   │   │   │   ├── registro.css
│   │   │   │   ├── usuario.css
│   │   │   │   └── ventanasflotantes.css
│   │   │   │
│   │   │   ├── App.css
│   │   │   ├── light-theme.css
│   │   │   ├── list-groups.css
│   │   │   ├── modals.css
│   │   │   ├── Navbar.css
│   │   │   └── sidebars.css
│   │   │
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   │
│   ├── .gitignore
│   ├── eslint.config.js
│   ├── index.html
│   ├── INTEGRACION_BACKEND.md
│   ├── package.json
│   ├── package-lock.json
│   ├── README.md
│   └── vite.config.js
│
├── .gitattributes
├── .gitignore
└── ESTRUCTURA_PROYECTO.txt
```

## 6. Módulos funcionales

### 6.1. Autenticación y usuarios

Permite el registro e inicio de sesión de los usuarios mediante credenciales.

Incluye:
- Registro de usuarios.
- Inicio de sesión.
- Autenticación mediante JWT.
- Consulta del perfil.
- Gestión de fotografía de perfil.
- Administración de usuarios.

### 6.2. Biblioteca musical

Permite gestionar las pistas musicales del usuario.

Incluye:
- Consulta de pistas.
- Importación de archivos de audio.
- Consulta de portadas.
- Acceso a archivos de audio.
- Organización de la biblioteca musical.

### 6.3. Álbumes y listas de reproducción

Permite organizar las pistas mediante listas de reproducción.

Incluye:
- Creación de playlists.
- Consulta de playlists.
- Actualización de nombres.
- Eliminación de playlists.
- Consulta de pistas asociadas.
- Incorporación de pistas a listas.

### 6.4. Favoritos

Permite gestionar las pistas favoritas del usuario.

Incluye:
- Consulta de favoritos.
- Incorporación de pistas.
- Eliminación de pistas favoritas.

### 6.5. Consola DJ

La consola integra los componentes visuales y funcionales destinados al control de reproducción y mezcla.

Incluye componentes para:
- Deck A.
- Deck B.
- Mixer.
- Administración de efectos.
- Pads de audio.

### 6.6. Efectos de sonido

Permite administrar archivos de efectos de audio.

Incluye:
- Consulta de efectos.
- Importación de efectos.
- Acceso al audio de los efectos.
- Asignación de efectos a pads.

### 6.7. Pads

Los pads permiten organizar efectos por deck y número de pad.

La estructura del backend contempla:
- Deck A y Deck B.
- Seis pads por deck.
- Asociación de efectos.
- Eliminación de asignaciones.

### 6.8. Grabaciones

El backend incorpora un módulo específico para la gestión de grabaciones de audio, con almacenamiento independiente en el directorio correspondiente.

### 6.9. Configuración

Permite gestionar las preferencias del usuario.

La base de datos contempla:
- Tema visual claro u oscuro.
- Escala de interfaz.
- Fecha de actualización de la configuración.

## 7. Base de datos

### 7.1. Motor de base de datos

El proyecto utiliza PostgreSQL como sistema de gestión de base de datos relacional.

La conexión se administra mediante SQLAlchemy, utilizando una URL de conexión definida en las variables de entorno.

### 7.2. Tablas principales

El esquema SQL contempla nueve tablas principales:

| Tabla | Descripción |
|---|---|
| usuario | Información de usuarios, credenciales, roles y estado |
| configuracion | Preferencias personales de cada usuario |
| pista | Información de las pistas musicales |
| playlist | Listas de reproducción de los usuarios |
| playlist_pista | Relación entre listas de reproducción y pistas |
| favorito | Pistas marcadas como favoritas |
| grabacion | Registro de grabaciones de audio |
| efecto | Archivos de efectos de sonido |
| pad | Asignación de efectos a pads de los decks |

### 7.3. Integridad referencial

El esquema incorpora:
- Claves primarias.
- Claves foráneas.
- Restricciones UNIQUE.
- Restricciones CHECK.
- Relaciones entre usuarios y recursos.
- Eliminación en cascada en las relaciones definidas.
- Restricciones compuestas para asegurar la propiedad de pistas, playlists y efectos por parte del usuario correspondiente.

Estas restricciones permiten mantener la integridad de los datos y evitar asociaciones entre recursos pertenecientes a usuarios diferentes.

### 7.4. Inicialización de la base de datos

El archivo de definición del esquema se encuentra en:

`BackEnd/db/database.sql`

**ADVERTENCIA:** el script contiene instrucciones `DROP TABLE IF EXISTS ... CASCADE` y está diseñado para reconstruir el esquema. Su ejecución elimina las tablas existentes y sus datos. No debe ejecutarse sobre una base de datos con información que se necesite conservar.

## 8. Configuración del entorno

### 8.1. Requisitos previos

Para ejecutar el proyecto se requiere:

- Python compatible con las dependencias del backend.
- Node.js y npm.
- PostgreSQL.
- Un gestor de base de datos PostgreSQL.
- Git (opcional, para clonar y administrar el repositorio).

### 8.2. Configuración del backend

Ubicarse en la carpeta del backend:

```bash
cd BackEnd
```

Crear un entorno virtual:

```bash
python -m venv venv
```

Activar el entorno virtual.

En Windows:

```powershell
venv\Scripts\activate
```

En Linux o macOS:

```bash
source venv/bin/activate
```

Instalar las dependencias:

```bash
pip install -r requirements.txt
```

### 8.3. Configuración de variables de entorno

Dentro de la carpeta `BackEnd`, crear un archivo `.env` tomando como referencia `.env.example`.

Configurar las variables de acuerdo con el entorno local.

Ejemplo:

```env
DATABASE_URL=postgresql+psycopg2://usuario:contraseña@localhost:5432/aethel_music

SECRET_KEY=replace_with_a_secure_secret_key
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=43200

APP_NAME=Aethel Music
APP_VERSION=1.0.0
APP_ENV=development
DEBUG=false

CORS_ORIGINS=["http://localhost:5173","http://127.0.0.1:5173"]

MAX_AUDIO_SIZE_MB=100
MAX_EFFECT_SIZE_MB=20
MAX_RECORDING_SIZE_MB=500
MAX_COVER_SIZE_MB=10
```

**Consideraciones:**

- `DATABASE_URL` debe apuntar a una base de datos PostgreSQL válida.
- `SECRET_KEY` debe reemplazarse por una clave segura y privada.
- Los orígenes de CORS deben corresponder a las direcciones desde las que se ejecutará el frontend.
- El archivo `.env` contiene información sensible y no debe publicarse en repositorios públicos.
- Los valores de ejemplo no deben utilizarse como credenciales de producción.

### 8.4. Configuración de PostgreSQL

Crear una base de datos denominada `aethel_music` o utilizar el nombre definido en `DATABASE_URL`.

Para inicializar el esquema, utilizar el archivo:

`BackEnd/db/database.sql`

Ejecutar el script únicamente sobre una base de datos nueva o cuando se haya autorizado expresamente la eliminación de los datos existentes.

### 8.5. Ejecución del backend

Desde la carpeta `BackEnd`, con el entorno virtual activo:

```bash
uvicorn main:app --reload
```

Por defecto, el servidor se ejecuta en:

`http://127.0.0.1:8000`

Documentación interactiva:

`http://127.0.0.1:8000/docs`

Documentación ReDoc:

`http://127.0.0.1:8000/redoc`

Comprobación de estado:

`http://127.0.0.1:8000/health`

### 8.6. Configuración del frontend

Abrir una segunda terminal y ubicarse en la carpeta del frontend:

```bash
cd FrontEnd
```

Instalar las dependencias:

```bash
npm install
```

La URL base del backend puede configurarse mediante la variable:

```env
VITE_API_URL=http://127.0.0.1:8000
```

Esta variable debe definirse en el entorno de Vite, por ejemplo, en un archivo `.env` dentro de `FrontEnd`.

Si no se configura, el servicio frontend utiliza por defecto:

`http://127.0.0.1:8000`

### 8.7. Ejecución del frontend

Iniciar el servidor de desarrollo:

```bash
npm run dev
```

Por defecto, Vite utiliza:

`http://localhost:5173`

### 8.8. Compilación del frontend

Para generar la versión de producción:

```bash
npm run build
```

Para previsualizar la compilación:

```bash
npm run preview
```

Para ejecutar el análisis estático:

```bash
npm run lint
```

## 9. Integración frontend-backend

El frontend se comunica con el backend mediante solicitudes HTTP utilizando el servicio centralizado:

`FrontEnd/src/services/api.js`

La URL base se obtiene de `VITE_API_URL`, con un valor predeterminado de `http://127.0.0.1:8000`.

El servicio centraliza:
- Envío de solicitudes HTTP.
- Manejo de encabezados.
- Autenticación mediante token Bearer.
- Procesamiento de respuestas.
- Gestión de errores.
- Envío de archivos mediante FormData.
- Obtención de archivos de audio y portadas.

El token de autenticación se almacena en el almacenamiento local del navegador mediante las claves utilizadas por el servicio de autenticación.

### 9.1. Endpoints consumidos por el frontend

Los siguientes endpoints están documentados en la implementación del servicio frontend y en el documento de integración.

| Método | Endpoint | Funcionalidad |
|---|---|---|
| POST | `/api/auth/login` | Inicio de sesión |
| POST | `/api/usuarios/registro` | Registro de usuarios |
| GET | `/api/usuarios/perfil` | Consulta del perfil |
| POST | `/api/usuarios/perfil/foto` | Actualización de fotografía |
| GET | `/api/pistas/` | Consulta de pistas |
| GET | `/api/pistas/{id}/audio` | Obtención del audio |
| GET | `/api/pistas/{id}/cover` | Obtención de portada |
| POST | `/api/pistas/importar` | Importación de pistas |
| GET | `/api/favoritos/` | Consulta de favoritos |
| POST | `/api/favoritos/` | Agregar favorito |
| DELETE | `/api/favoritos/pista/{trackId}` | Eliminar favorito |
| GET | `/api/playlists/` | Consulta de playlists |
| POST | `/api/playlists/` | Crear playlist |
| PUT | `/api/playlists/{id}` | Actualizar playlist |
| DELETE | `/api/playlists/{id}` | Eliminar playlist |
| GET | `/api/playlists/{id}/pistas` | Consultar pistas de una playlist |
| POST | `/api/playlists/{id}/pistas` | Agregar pista a playlist |
| GET | `/api/efectos/` | Consultar efectos |
| GET | `/api/efectos/{id}/audio` | Obtener audio de efecto |
| POST | `/api/efectos/importar` | Importar efectos |
| GET | `/api/pads/deck/{deck}` | Consultar pads de un deck |
| PUT | `/api/pads/deck/{deck}/numero/{padNumber}/efecto/{effectId}` | Asignar efecto a pad |
| DELETE | `/api/pads/deck/{deck}/numero/{padNumber}/efecto` | Eliminar efecto de pad |

**Nota:** esta tabla identifica las rutas consumidas por el frontend. La disponibilidad y el comportamiento efectivo de cada operación dependen de la correspondencia con las rutas registradas en el backend.

### 9.2. Autenticación

El sistema utiliza tokens JWT para la autenticación.

El frontend incorpora el token en las solicitudes protegidas mediante el encabezado:

```http
Authorization: Bearer <token>
```

El backend administra la validación de credenciales y la autenticación de las solicitudes.

### 9.3. Comunicación y CORS

El backend incorpora `CORSMiddleware` para permitir solicitudes desde los orígenes configurados en `CORS_ORIGINS`.

En el entorno local se contemplan:

- `http://localhost:5173`
- `http://127.0.0.1:5173`

## 10. Gestión de archivos multimedia

El backend organiza los archivos multimedia dentro de la carpeta `Storage`.

| Directorio | Contenido |
|---|---|
| Storage/music | Archivos de música |
| Storage/covers | Portadas de pistas |
| Storage/effects | Efectos de sonido |
| Storage/recordings | Grabaciones |

La configuración contempla los siguientes límites máximos:

| Tipo de archivo | Tamaño máximo |
|---|---:|
| Audio | 100 MB |
| Efectos | 20 MB |
| Grabaciones | 500 MB |
| Portadas | 10 MB |

Los directorios de almacenamiento son configurados desde `Core/config.py` y preparados durante el inicio de la aplicación.

## 11. Seguridad

El proyecto contempla mecanismos de seguridad orientados a proteger los datos y las operaciones de los usuarios.

Entre ellos:

- Autenticación mediante JWT.
- Hash de contraseñas.
- Validación de datos mediante Pydantic.
- Gestión de sesiones de base de datos.
- Restricciones de integridad referencial.
- Control de acceso mediante dependencias del backend.
- Configuración de CORS.
- Separación de archivos privados y públicos mediante almacenamiento del servidor.

Las claves y credenciales deben mantenerse en variables de entorno y fuera del control de versiones.

## 12. Scripts disponibles

### Frontend

| Comando | Descripción |
|---|---|
| `npm install` | Instala dependencias |
| `npm run dev` | Inicia el servidor de desarrollo |
| `npm run build` | Genera la compilación |
| `npm run preview` | Previsualiza la compilación |
| `npm run lint` | Ejecuta ESLint |

### Backend

| Comando | Descripción |
|---|---|
| `pip install -r requirements.txt` | Instala dependencias |
| `uvicorn main:app --reload` | Inicia el servidor de desarrollo |

## 13. Documentación técnica complementaria

El proyecto cuenta con archivos que complementan su estructura e implementación:

| Archivo | Propósito |
|---|---|
| `BackEnd/db/database.sql` | Definición del esquema relacional |
| `BackEnd/db/database.py` | Conexión y sesiones de SQLAlchemy |
| `BackEnd/Core/config.py` | Configuración general del backend |
| `BackEnd/main.py` | Punto de entrada de FastAPI |
| `BackEnd/requirements.txt` | Dependencias del backend |
| `BackEnd/.env.example` | Plantilla de variables de entorno |
| `FrontEnd/src/services/api.js` | Comunicación frontend-backend |
| `FrontEnd/src/hooks/useLibrary.js` | Hook de gestión de biblioteca |
| `FrontEnd/INTEGRACION_BACKEND.md` | Registro de consolidación e integración |
| `FrontEnd/package.json` | Dependencias y scripts del frontend |
| `ESTRUCTURA_PROYECTO.txt` | Estructura general del proyecto |

## 14. Consideraciones de ejecución

Para el funcionamiento local de Aethel Music se deben tener en cuenta los siguientes aspectos:

1. PostgreSQL debe estar instalado y en ejecución.
2. La base de datos debe existir y corresponder con la configuración de conexión.
3. El archivo `.env` del backend debe contener las variables obligatorias.
4. Las dependencias del backend y frontend deben estar instaladas.
5. El backend debe estar disponible en la URL configurada en `VITE_API_URL`.
6. Los orígenes del frontend deben estar permitidos en la configuración CORS.
7. Los directorios de almacenamiento deben contar con permisos de lectura y escritura.
8. Los archivos multimedia deben cumplir los límites configurados.

## 15. Estado de integración

La integración del proyecto se consolidó tomando como base la versión del frontend que conserva el servicio de API (`api.js`) y el hook de biblioteca (`useLibrary.js`).

Se mantuvieron los componentes y flujos conectados con el backend, evitando sustituir la implementación existente por una reconstrucción independiente.

El documento `INTEGRACION_BACKEND.md` registra la correspondencia de los principales servicios de autenticación, biblioteca, reproducción, playlists, favoritos e importación.

La consolidación del código y la certificación de funcionamiento end-to-end son aspectos diferentes. La documentación de integración identifica como verificaciones locales relevantes CORS, base de datos, autenticación, importación y reproducción, favoritos y playlists.

## 16. Licencia

No se especifica una licencia de distribución en la documentación técnica disponible del proyecto.

## 17. Créditos

**Proyecto:** Aethel Music

**Equipo de desarrollo:**

- Daniel Riaño — Líder del equipo de trabajo y diseñador Backend.
- Juan Castañeda — Elicitador de requerimientos.
- Camilo Ruiz — Diseñador FrontEnd.

**Tecnologías principales:** React, JavaScript, Python, FastAPI, SQLAlchemy y PostgreSQL.

---

**AETHEL MUSIC**  
*Gestión y reproducción musical desde una plataforma web.*
