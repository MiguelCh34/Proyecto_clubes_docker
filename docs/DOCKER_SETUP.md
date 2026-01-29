# 🐳 Guía de Configuración Docker - UniClubs

Esta guía te ayudará a configurar y ejecutar el proyecto UniClubs usando Docker en tu máquina local.

---

## 📋 Tabla de Contenidos

1. [Instalación de Docker](#1-instalación-de-docker)
2. [Configuración del Proyecto](#2-configuración-del-proyecto)
3. [Iniciar la Aplicación](#3-iniciar-la-aplicación)
4. [Solución de Problemas](#4-solución-de-problemas)
5. [Comandos Avanzados](#5-comandos-avanzados)

---

## 1. Instalación de Docker

### Windows 10/11 Pro, Enterprise, o Education

1. **Descargar Docker Desktop:**
   - Ve a: https://www.docker.com/products/docker-desktop/
   - Click en "Download for Windows"

2. **Instalar:**
   - Ejecuta el instalador descargado
   - Asegúrate de marcar "Use WSL 2 instead of Hyper-V"
   - Reinicia tu computadora cuando se te solicite

3. **Verificar instalación:**
   ```powershell
   docker --version
   docker-compose --version
   ```

### Windows 10/11 Home

Necesitas habilitar WSL 2 primero:

1. **Habilitar WSL 2:**
   ```powershell
   # PowerShell como Administrador
   wsl --install
   wsl --set-default-version 2
   ```

2. **Reiniciar** tu computadora

3. **Instalar Docker Desktop** (mismo proceso que arriba)

### macOS

1. **Descargar Docker Desktop:**
   - Intel: https://desktop.docker.com/mac/main/amd64/Docker.dmg
   - Apple Silicon (M1/M2): https://desktop.docker.com/mac/main/arm64/Docker.dmg

2. **Instalar:**
   - Arrastra Docker.app a Applications
   - Abre Docker Desktop
   - Sigue el asistente de configuración

3. **Verificar:**
   ```bash
   docker --version
   docker-compose --version
   ```

### Linux (Ubuntu/Debian)

```bash
# Actualizar paquetes
sudo apt update

# Instalar dependencias
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common

# Agregar repositorio de Docker
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Instalar Docker
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Agregar usuario al grupo docker
sudo usermod -aG docker $USER

# Reiniciar sesión o ejecutar:
newgrp docker

# Verificar
docker --version
docker compose version
```

---

## 2. Configuración del Proyecto

### Paso 1: Clonar el repositorio

```bash
git clone https://github.com/MiguelCh34/Proyecto_clubes_docker.git
cd Proyecto_clubes_docker
```

### Paso 2: Configurar variables de entorno

```bash
# Copiar el template
cp .env.example .env
```

**Editar el archivo .env:**

**Windows (PowerShell):**
```powershell
notepad .env
```

**Mac/Linux:**
```bash
nano .env
```

**Configuración mínima necesaria:**

```env
# Flask
FLASK_ENV=development

# Base de datos
DB_USER=uniclubs_user
DB_PASSWORD=cambiar_por_password_seguro
DB_NAME=uniclubs_db

# Seguridad (generar claves aleatorias)
SECRET_KEY=tu_clave_secreta_aqui
JWT_SECRET_KEY=tu_jwt_clave_aqui

# Frontend
VITE_API_URL=http://localhost:5000

# CORS
CORS_ORIGINS=http://localhost:3000
```

### Paso 3: Generar claves secretas

**Opción A - Python:**
```bash
python -c "import secrets; print('SECRET_KEY=' + secrets.token_hex(32)); print('JWT_SECRET_KEY=' + secrets.token_hex(32))"
```

**Opción B - Node.js:**
```bash
node -e "console.log('SECRET_KEY=' + require('crypto').randomBytes(32).toString('hex')); console.log('JWT_SECRET_KEY=' + require('crypto').randomBytes(32).toString('hex'))"
```

Copia las claves generadas y pégalas en tu archivo `.env`.

---

## 3. Iniciar la Aplicación

### Primera vez (construcción de imágenes)

```bash
# Construir las imágenes (puede tardar 3-5 minutos)
docker-compose build

# Iniciar los servicios
docker-compose up -d

# Ver logs para verificar que todo está OK
docker-compose logs -f
```

**Presiona Ctrl+C para salir de los logs**

### Verificar que todo está corriendo

```bash
docker-compose ps
```

Deberías ver:

```
NAME                 STATUS              PORTS
uniclubs_frontend    Up 1 minute         0.0.0.0:3000->3000/tcp
uniclubs_backend     Up 1 minute         0.0.0.0:5000->5000/tcp
uniclubs_db          Up 1 minute         0.0.0.0:5432->5432/tcp
```

### Acceder a la aplicación

1. **Abre tu navegador**
2. **Ve a:** http://localhost:3000
3. **Deberías ver la pantalla de login de UniClubs**

### Crear usuario administrador (primera vez)

```bash
# Acceder al contenedor backend
docker-compose exec backend bash

# Dentro del contenedor, ejecutar:
flask shell

# En el shell de Flask:
from database.models import db, Usuario, Rol
from werkzeug.security import generate_password_hash

admin = Usuario(
    nombre="Admin",
    email="admin@universidad.edu",
    password_hash=generate_password_hash("admin123"),
    rol="admin"
)
db.session.add(admin)
db.session.commit()
print("Usuario admin creado exitosamente")
exit()

# Salir del contenedor
exit
```

### Probar el login

- **Email:** admin@universidad.edu
- **Password:** admin123

---

## 4. Solución de Problemas

### Problema: Puerto ya en uso

**Error:**
```
Error: bind: address already in use
```

**Solución:**

**Opción A - Cambiar puerto en docker-compose.yml:**
```yaml
services:
  frontend:
    ports:
      - "3001:3000"  # Cambiar 3000 por 3001
  backend:
    ports:
      - "5001:5000"  # Cambiar 5000 por 5001
```

**Opción B - Detener el proceso que usa el puerto:**

**Windows:**
```powershell
# Ver qué usa el puerto 5000
netstat -ano | findstr :5000

# Matar el proceso (reemplaza PID)
taskkill /PID <numero_pid> /F
```

**Mac/Linux:**
```bash
# Ver qué usa el puerto 5000
lsof -i :5000

# Matar el proceso
kill -9 <PID>
```

---

### Problema: Contenedor no inicia

**Ver logs detallados:**
```bash
docker-compose logs backend
docker-compose logs frontend
docker-compose logs db
```

**Reiniciar desde cero:**
```bash
# Detener y eliminar todo
docker-compose down -v

# Limpiar imágenes
docker system prune -a

# Reconstruir
docker-compose build --no-cache

# Iniciar
docker-compose up -d
```

---

### Problema: Base de datos no se conecta

**Verificar que PostgreSQL está corriendo:**
```bash
docker-compose ps db
```

**Verificar logs:**
```bash
docker-compose logs db
```

**Probar conexión manualmente:**
```bash
docker-compose exec db psql -U uniclubs_user -d uniclubs_db
```

Si puedes conectarte, el problema está en el backend.

**Verificar DATABASE_URL en el backend:**
```bash
docker-compose exec backend printenv DATABASE_URL
```

---

### Problema: Frontend muestra error de API

**Verificar que el backend está corriendo:**
```bash
curl http://localhost:5000/health
```

**Verificar CORS:**
- El backend debe tener `CORS_ORIGINS=http://localhost:3000` en `.env`

**Verificar VITE_API_URL:**
```bash
docker-compose exec frontend printenv VITE_API_URL
```

Debe ser `http://localhost:5000`

---

### Problema: Cambios en el código no se reflejan

**Reconstruir la imagen:**
```bash
# Para backend
docker-compose build backend
docker-compose up -d backend

# Para frontend
docker-compose build frontend
docker-compose up -d frontend
```

**O reconstruir todo:**
```bash
docker-compose down
docker-compose build --no-cache
docker-compose up -d
```

---

## 5. Comandos Avanzados

### Ejecutar comandos dentro de contenedores

```bash
# Backend - Ejecutar migraciones
docker-compose exec backend flask db upgrade

# Backend - Shell interactivo de Python
docker-compose exec backend python

# Backend - Shell de Flask
docker-compose exec backend flask shell

# Frontend - Instalar nueva dependencia
docker-compose exec frontend npm install <paquete>

# Base de datos - Crear backup
docker-compose exec db pg_dump -U uniclubs_user uniclubs_db > backup_$(date +%Y%m%d).sql

# Base de datos - Restaurar backup
docker-compose exec -T db psql -U uniclubs_user uniclubs_db < backup_20260121.sql
```

### Monitoreo y debugging

```bash
# Ver logs en tiempo real
docker-compose logs -f

# Ver logs de los últimos 100 mensajes
docker-compose logs --tail=100

# Ver uso de recursos
docker stats

# Inspeccionar un contenedor
docker inspect uniclubs_backend

# Ver IP del contenedor
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' uniclubs_backend
```

### Limpieza y mantenimiento

```bash
# Detener servicios
docker-compose down

# Detener y eliminar volúmenes (CUIDADO: borra la BD)
docker-compose down -v

# Limpiar imágenes no usadas
docker image prune -a

# Limpiar todo el sistema Docker
docker system prune -a --volumes

# Ver espacio usado por Docker
docker system df
```

---

## 📚 Recursos Adicionales

- **Docker Docs:** https://docs.docker.com/
- **Docker Compose Docs:** https://docs.docker.com/compose/
- **Flask Docs:** https://flask.palletsprojects.com/
- **React Docs:** https://react.dev/
- **PostgreSQL Docs:** https://www.postgresql.org/docs/

---

## 🆘 Obtener Ayuda

Si sigues teniendo problemas:

1. Revisa los logs: `docker-compose logs -f`
2. Verifica las variables de entorno: `cat .env`
3. Asegúrate de que los puertos estén libres
4. Consulta la [documentación oficial](https://github.com/MiguelCh34/Proyecto_clubes_docker)
5. Abre un issue en GitHub

---

**¡Buena suerte con tu proyecto!** 🚀
