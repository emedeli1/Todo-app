# 📝 toDoApp - Aplicación Web SPA de Gestión de Tareas

**toDoApp** es una aplicación web tipo SPA (Single Page Application) desarrollada con Angular y diseñada para gestionar tareas personales. Ofrece autenticación segura, una interfaz responsiva y funcionalidades completas para el manejo de tareas.

---

## 🚀 Características

- **Login seguro** con autenticación JWT.
- **Gestión de tareas**: crear, marcar como realizadas y eliminar.
- **Interfaz moderna y responsiva** con Bootstrap 5 y Font Awesome.
- **Protección de rutas** con guards para usuarios autenticados.
- **Integración con Backend** RESTful para autenticación y persistencia.

---

## 🛠️ Tecnologías Usadas

- **Angular CLI**
- **TypeScript**
- **Bootstrap 5**
- **Font Awesome**
- **Angular Forms**
- **JWT (JSON Web Tokens)**
- **Servicios REST (API-Auth & API-CRUD)**
- **MongoDB (en backend)**

---

## 📁 Estructura del Proyecto

```bash
src/
├── app/
│   ├── components/
│   │   ├── login/
│   │   ├── navbar/
│   │   └── tasks/
│   ├── models/
│   │   └── task.model.ts
│   ├── services/
│   │   ├── user.service.ts
│   │   └── task.service.ts
│   ├── interceptors/
│   │   └── auth.interceptor.ts
│   ├── guards/
│   │   └── auth.guard.ts
│   ├── app-routing.module.ts
│   └── app.module.ts
```

---

## 🔐 Autenticación y Seguridad

- **Login Component**: permite autenticarse con email y contraseña.
- **JWT**: al autenticarse correctamente, se obtiene un token que se guarda en `sessionStorage`.
- **AuthInterceptor**: inserta automáticamente el token en las cabeceras de todas las peticiones HTTP.
- **AuthGuard**: protege las rutas, asegurando que solo usuarios autenticados accedan al área de gestión de tareas.

---

## 📦 Instalación

1. **Clonar el repositorio**
   ```bash
   git clone https://bitbucket.org/tu_usuario/to-do-app.git
   cd to-do-app
   ```

2. **Instalar dependencias**
   ```bash
   npm install
   ```

3. **Instalar Bootstrap y Font Awesome**
   ```bash
   ng add @ng-bootstrap/ng-bootstrap
   npm install --save font-awesome angular-font-awesome
   ```

4. **Levantar la app**
   ```bash
   ng serve
   ```

---

## ⚙️ Requisitos Previos

- Node.js
- Angular CLI
- Backend funcionando (API Auth en puerto 4100 y API CRUD en 4000)
- MongoDB activo

---

## 🧪 Pruebas

La app se puede probar accediendo a:

- `http://localhost:4200/login` → formulario de login
- `http://localhost:4200` → gestión de tareas (si el usuario está autenticado)

---


## Versionado 📌

Usamos [SemVer](http://semver.org/) para el versionado. Para todas las versiones disponibles, mira los [tags en este repositorio](https://https://bitbucket.org/amador_rivas/to-do-app/commits/).

En este respositorio se pueden encontrar la evolución del proyecto desde la estructura básica, hasta una aplicación toDoApp completa.

tag     | Descripción
------- | ------------------------------------------
v1.0.0  | Proyecto por defecto.
v1.1.0  | Estructura básica de proyecto.
v2.0.0  | Aplicación toDo App completada.

---

## 🤝 Autoría

Aplicación desarrollada en el marco de la asignatura **Diseño e Implementación de Sistemas Distribuidos**.