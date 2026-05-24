# SocialApp

Bienvenido al proyecto de la SocialApp. Esta es una aplicación web moderna construida con **FastAPI**, **MongoDB** (con Motor) y **Jinja2** para la renderización de las vistas.

## Cómo iniciar el proyecto

El proyecto está preparado para funcionar utilizando **Docker**. Sigue estos pasos para arrancar toda la infraestructura (Base de Datos + Aplicación Web):

1. Clona o descarga este repositorio.
2. Abre una terminal en la raíz del proyecto (donde se encuentra el archivo `docker-compose.yml`).
3. Ejecuta el siguiente comando para construir y levantar los contenedores:
   ```bash
   docker compose up --build
   ```
   *(Si no quieres ver los logs en vivo, puedes añadir el flag `-d` al final para ejecutarlo en segundo plano).*

## Cómo entrar a la web

Una vez que los contenedores estén corriendo sin errores, puedes acceder a la aplicación desde cualquier navegador web en la siguiente dirección:

**http://localhost** o **http://127.0.0.1**

*(Nota: Si no funciona por el puerto 80, revisa los puertos de tu docker-compose, típicamente puede ser el `8000`).*

## Configuración del Entorno (.env)

Para que la aplicación funcione correctamente, necesita un archivo de variables de entorno. 
Debes crear un archivo llamado exactamente `.env` en la raíz del proyecto (en la misma carpeta que `main.py` y el `docker-compose.yml`).

**Ejemplo del archivo `.env`:**

```env
MONGO_URL=mongodb://social-mongodb:27017
```
*(Esta URL le dice a la aplicación cómo conectarse al contenedor de la base de datos MongoDB).*

## Usuario Administrador Automático

Para facilitarte la gestión de la red social desde el primer momento, el sistema comprobará si existe un administrador maestro. Si no existe, lo **creará automáticamente** la primera vez que entres a la página de inicio.

Las credenciales por defecto de este usuario administrador son:

- **Usuario:** `admin`
- **Contraseña:** `Admin1234`
- **Email:** `admin@socialapp.com`

> **Importante:** Te recomendamos iniciar sesión con este usuario para gestionar cuentas, borrar contenido inapropiado o promover a otros usuarios a administradores.