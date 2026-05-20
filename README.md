# InnovaTech Frontend — Despachos

Frontend del sistema de gestión de despachos de **InnovaTech Chile**, desarrollado con **React 18**, **Vite** y **Tailwind CSS**.

---

## 🛠️ Tecnologías

- **React 18** + React Router DOM 6
- **Vite 5** (bundler)
- **Tailwind CSS 3**
- **Axios** (cliente HTTP)
- **SweetAlert2** (notificaciones)
- **React Hook Form** (formularios)
- **React Icons**
- **Docker** (multi-stage build: Node 20 + Nginx)

---

## ⚙️ Ejecución Local (Desarrollo)

### Requisitos previos
- Node.js 20+
- npm 9+

```bash
npm install
npm run dev
```

La aplicación estará disponible en `http://localhost:5173`.

---

## 🐳 Ejecución con Docker

### Construir imagen

```bash
docker build -t innovatech-frontend .
```

### Ejecutar contenedor

```bash
docker run -d -p 80:80 --name frontend innovatech-frontend
```

La aplicación estará disponible en `http://localhost`.

### Detener y eliminar

```bash
docker stop frontend
docker rm frontend
docker rmi innovatech-frontend
```

---

## 📁 Estructura del Proyecto

```
front_despacho/
├── Dockerfile
├── .dockerignore
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── index.html
├── public/
│   └── vite.svg
└── src/
    ├── main.jsx
    ├── index.css
    ├── assets/images/
    ├── componentes/
    │   ├── CrudAdmin.jsx
    │   ├── CrudAdmin/
    │   │   ├── CardComponent.jsx
    │   │   ├── FormDespacho.jsx
    │   │   ├── FormCierreDespacho.jsx
    │   │   ├── Modal.jsx
    │   │   ├── SearchBar.jsx
    │   │   ├── TableCompras.jsx
    │   │   ├── TableDespachos.jsx
    │   │   └── PruebaCards.jsx
    │   └── Layouts/
    │       ├── Navbar.jsx
    │       ├── Footer.jsx
    │       ├── Carrusel.jsx
    │       └── Reviews.jsx
    └── Routes/
        └── AppRoutes.jsx
```

---

## 🔗 Backend relacionado

Este frontend consume la API REST del microservicio de Despachos:
- Repositorio backend: [innovatech-backend](https://github.com/bemirandav-web/innovatech-backend)
