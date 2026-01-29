# 🐳 UniClubs - Sistema de Gestión de Clubes Universitarios (Docker)

Sistema web full-stack para la gestión de clubes universitarios, desplegado con Docker para desarrollo y pruebas locales.

---

## 📋 Tabla de Contenidos

- [Descripción](#-descripción)
- [Tecnologías](#️-tecnologías)
- [Arquitectura](#-arquitectura)
- [Requisitos Previos](#-requisitos-previos)
- [Instalación](#-instalación)
- [Uso](#-uso)
- [Variables de Entorno](#-variables-de-entorno)
- [Comandos Útiles](#-comandos-útiles)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Producción](#-producción)
- [Contribuir](#-contribuir)
- [Licencia](#-licencia)

---

## 📖 Descripción

UniClubs es una plataforma que permite a estudiantes:
- 🎯 Explorar y unirse a clubes universitarios
- 📅 Ver y participar en actividades
- 👤 Gestionar su perfil y membresías
- 🔐 Sistema de autenticación con JWT

Los administradores pueden:
- ➕ Crear y gestionar clubes
- 📝 Organizar actividades
- 👥 Administrar usuarios
- 📊 Ver estadísticas del sistema

---

## 🛠️ Tecnologías

### Frontend
- **React** 18.3.1
- **Vite** 6.0.5
- **React Router** 6.29.0
- **CSS3** con diseño moderno

### Backend
- **Flask** 3.1.2
- **Gunicorn** 21.2.0 (servidor WSGI)
- **SQLAlchemy** 2.0.44 (ORM)
- **Flask-JWT-Extended** 4.7.1 (autenticación)
- **Flask-CORS** 4.0.0

### Base de Datos
- **PostgreSQL** 15
- **psycopg2-binary** 2.9.11

### DevOps
- **Docker** 24+
- **Docker Compose** 2.0+

---

## 🏗️ Arquitectura

```
┌─────────────────────────────────────────────────────────┐
│                    DOCKER COMPOSE                        │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  ┌─────────────┐      ┌──────────────┐      ┌────────┐ │
│  │  Frontend   │─────▶│   Backend    │─────▶│  DB    │ │
│  │ React:3000  │      │ Flask:5000   │      │  :5432 │ │
│  │             │◀─────│              │◀─────│        │ │
│  └─────────────┘      └──────────────┘      └────────┘ │
│   Nginx/Serve         Gunicorn + Flask      PostgreSQL │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## ✅ Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

- **Docker Desktop** 4.25+ 
  - [Descargar para Windows/Mac](https://www.docker.com/products/docker-desktop/)
  - Linux: `sudo apt install docker.io docker-compose`
  
- **Git** 2.40+
  - [Descargar](https://git-scm.com/downloads)

- **4GB RAM** disponible (mínimo)
- **5GB** de espacio en disco

### Verificar instalación:

```bash
docker --version
# Docker version 24.0.0 o superior

docker-compose --version
# Docker Compose version 2.0.0 o superior

git --version
# git version 2.40.0 o superior
```

---

## 🚀 Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/MiguelCh34/Proyecto_clubes_docker.git
cd Proyecto_clubes_docker
```

### 2. Configurar variables de entorno

```bash
# Copiar el template
cp .env.example .env

# Editar con tus valores
# Windows: notepad .env
# Mac/Linux: nano .env
```

**Importante:** Genera claves seguras para `SECRET_KEY` y `JWT_SECRET_KEY`:

```bash
# Python
python -c "import secrets; print(secrets.token_hex(32))"

# Node.js
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### 3. Construir las imágenes

```bash
docker-compose build
```

Esto puede tardar 3-5 minutos la primera vez.

### 4. Iniciar los servicios

```bash
docker-compose up -d
```

### 5. Verificar que todo está funcionando

```bash
docker-compose ps
```

Deberías ver 3 contenedores corriendo:
```
NAME                 STATUS              PORTS
uniclubs_frontend    Up 30 seconds       0.0.0.0:3000->3000/tcp
uniclubs_backend     Up 30 seconds       0.0.0.0:5000->5000/tcp
uniclubs_db          Up 30 seconds       0.0.0.0:5432->5432/tcp
```

---

## 🎯 Uso

### Acceder a la aplicación:

- **Frontend:** http://localhost:3000
- **Backend API:** http://localhost:5000
- **Documentación API:** http://localhost:5000/docs (si está configurado)

### Usuarios de prueba:

**Administrador:**
```
Email: admin@universidad.edu
Password: admin123
```

**Usuario normal:**
```
Email: usuario@universidad.edu
Password: usuario123
```

---

## 🔑 Variables de Entorno

| Variable | Descripción | Ejemplo | Requerido |
|----------|-------------|---------|-----------|
| `FLASK_ENV` | Entorno de Flask | `development` / `production` | ✅ |
| `DB_USER` | Usuario de PostgreSQL | `uniclubs_user` | ✅ |
| `DB_PASSWORD` | Contraseña de PostgreSQL | `strong_password` | ✅ |
| `DB_NAME` | Nombre de la base de datos | `uniclubs_db` | ✅ |
| `SECRET_KEY` | Clave secreta de Flask | `hex_string_32_chars` | ✅ |
| `JWT_SECRET_KEY` | Clave para JWT | `hex_string_32_chars` | ✅ |
| `VITE_API_URL` | URL del backend | `http://localhost:5000` | ✅ |
| `CORS_ORIGINS` | Orígenes permitidos | `http://localhost:3000` | ⚠️ |

---

## 📝 Comandos Útiles

### Gestión de contenedores:

```bash
# Iniciar todos los servicios
docker-compose up -d

# Ver logs en tiempo real
docker-compose logs -f

# Ver logs de un servicio específico
docker-compose logs -f backend

# Detener todos los servicios
docker-compose down

# Detener y eliminar volúmenes (CUIDADO: borra la BD)
docker-compose down -v

# Reiniciar un servicio
docker-compose restart backend

# Ver estado de los servicios
docker-compose ps
```

### Acceso a contenedores:

```bash
# Acceder al backend
docker-compose exec backend bash

# Acceder al frontend
docker-compose exec frontend sh

# Acceder a PostgreSQL
docker-compose exec db psql -U uniclubs_user -d uniclubs_db
```

### Base de datos:

```bash
# Backup de la base de datos
docker-compose exec db pg_dump -U uniclubs_user uniclubs_db > backup.sql

# Restaurar backup
docker-compose exec -T db psql -U uniclubs_user uniclubs_db < backup.sql

# Crear migraciones (desde backend)
docker-compose exec backend flask db migrate -m "mensaje"

# Aplicar migraciones
docker-compose exec backend flask db upgrade
```

### Desarrollo:

```bash
# Reconstruir una imagen específica
docker-compose build --no-cache backend

# Ver uso de recursos
docker stats

# Limpiar imágenes no usadas
docker system prune -a

# Ver logs de errores
docker-compose logs --tail=100 backend | grep ERROR
```

---

## 📁 Estructura del Proyecto

```
Proyecto_clubes_docker/
├── README.md                    # Este archivo
├── docker-compose.yml           # Orquestación de servicios
├── .env                         # Variables de entorno (NO subir a Git)
├── .env.example                 # Template de variables
├── .gitignore                   # Archivos ignorados por Git
│
├── backend/                     # Backend Flask
│   ├── Dockerfile              
│   ├── requirements.txt        
│   ├── app.py                   # Aplicación principal
│   ├── wsgi.py                  # Punto de entrada WSGI
│   ├── config.py                # Configuración
│   ├── database/
│   │   ├── models.py            # Modelos SQLAlchemy
│   │   └── init.sql             # Script inicial de BD
│   ├── routes/                  # Endpoints de la API
│   │   ├── auth_routes.py
│   │   ├── club_routes.py
│   │   ├── actividad_routes.py
│   │   └── ...
│   ├── services/                # Lógica de negocio
│   └── utils/                   # Utilidades
│
├── frontend/                    # Frontend React
│   ├── Dockerfile
│   ├── package.json
│   ├── vite.config.js
│   ├── index.html
│   ├── public/
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── pages/
│       ├── components/
│       └── styles/
│
└── docs/                        # Documentación adicional
    ├── DOCKER_SETUP.md
    ├── ARCHITECTURE.md
    └── API_DOCUMENTATION.md
```

---

## 🌐 Producción

Este proyecto Docker está configurado para **desarrollo local**.

Para producción, el proyecto está desplegado en:

- **Frontend:** Vercel
  - URL: https://proyecto-clubes-web-ii.vercel.app
  - Repo: https://github.com/MiguelCh34/Proyecto_clubes_frontend

- **Backend:** Render
  - URL: https://uniclubs-backend.onrender.com
  - Repo: https://github.com/MiguelCh34/Proyecto_clubes_backend

- **Base de Datos:** Neon (PostgreSQL Serverless)
  - Región: US East (Ohio)

---

## 🤝 Contribuir

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea una rama: `git checkout -b feature/nueva-funcionalidad`
3. Commit: `git commit -m 'Add: nueva funcionalidad'`
4. Push: `git push origin feature/nueva-funcionalidad`
5. Abre un Pull Request

---

## 📄 Licencia

Este proyecto es de código abierto bajo la licencia MIT.

---

## 👨‍💻 Autor

**Miguel Chiriboga**
- GitHub: [@MiguelCh34](https://github.com/MiguelCh34)
- Email: miguelchiriboga2002@hotmail.com

---

## 📞 Soporte

Si encuentras algún problema:

1. Revisa la sección de [Comandos Útiles](#-comandos-útiles)
2. Verifica los logs: `docker-compose logs -f`
3. Abre un issue en GitHub
4. Consulta la documentación en `/docs`

---

## 🙏 Agradecimientos

- Universidad por el apoyo al proyecto
- Comunidad open source de Flask y React
- Docker por simplificar el desarrollo

---

**¡Disfruta usando UniClubs!** 🎉
