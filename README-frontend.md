# Llama la Óptica – Frontend (React + Vite)

Tienda web de lentes ópticos y de sol: catálogo con categorías y ofertas, carrito con control de stock, checkout con despacho por región y comuna, pedidos con boleta imprimible y panel de administración.

Desarrollada con **React 19**, **Vite 8**, **react-router-dom 7** y **Bootstrap 5**.

> **Importante:** en esta versión el frontend funciona de forma independiente. Guarda productos, usuarios, pedidos y carrito en el `localStorage` del navegador y **no consume todavía la API del backend** (ver [Conexión con el backend](#conexión-con-el-backend)).

---

## 1. Requisitos previos

| Herramienta | Versión | Para qué |
|---|---|---|
| [Node.js](https://nodejs.org/) | **20.19 o superior** (o 22.12+) | Ejecutar y compilar el proyecto |
| npm | Viene incluido con Node.js | Instalar dependencias |
| [Git](https://git-scm.com/) | Cualquiera reciente | Clonar el repositorio |
| Navegador | Chrome, Edge, Firefox o Safari actualizado | Ver la aplicación |

Comprueba las versiones instaladas:

```bash
node -v
npm -v
git --version
```

---


## 2. Instalación

1. **Clonar el repositorio**

   ```bash
   git clone <URL-DEL-REPOSITORIO-FRONTEND>
   cd Tienda-optica-react
   ```

2. **Instalar las dependencias**

   ```bash
   npm install
   ```

3. **Levantar el servidor de desarrollo**

   ```bash
   npm run dev
   ```

4. **Abrir la aplicación** en el navegador: <http://localhost:5173>

   Para detener el servidor presiona `Ctrl + C` en la terminal.

---

## 3. Primer uso

Al abrir el sitio por primera vez, el catálogo se carga solo con 8 productos de ejemplo y 10 unidades de stock cada uno.

| Perfil | Cómo entrar |
|---|---|
| **Administrador** | Login con `admin@llamalaoptica.cl` / `12345` → botón **Panel Admin** |
| **Cliente** | Menú **Registro** para crear una cuenta y luego **Login** |

Flujo de compra recomendado para probar: **Catálogo → Añadir al carrito → Carrito → completar datos de despacho → Simular pago → Boleta**. El pago es simulado (no se cobra nada); el botón *Simular pago rechazado* permite probar la pantalla de error.

> Las credenciales del administrador son solo para demostración. Deben eliminarse antes de un uso real.

---

## 4. Scripts disponibles

| Comando | Descripción |
|---|---|
| `npm run dev` | Servidor de desarrollo con recarga automática (puerto 5173) |
| `npm run build` | Genera la versión de producción en la carpeta `dist/` |
| `npm run preview` | Sirve la carpeta `dist/` para probar la versión compilada (puerto 4173) |
| `npm run lint` | Revisa el código con ESLint |
| `npm test` | Pruebas unitarias en modo observador (Vitest) |
| `npm run test:run` | Ejecuta las pruebas una sola vez |
| `npm run test:coverage` | Ejecuta las pruebas y genera el informe de cobertura en `coverage/` |

---

## 5. Pruebas unitarias (Vitest)

El proyecto incluye **28 pruebas en 12 archivos** (componentes y servicios). Las librerías de prueba no vienen en `package.json`, por lo que deben instalarse **una sola vez**:

```bash
npm install -D vitest @vitest/coverage-v8 jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event
```

Luego:

```bash
npm run test:run        # ejecuta las pruebas
npm run test:coverage   # informe de cobertura (abrir coverage/index.html)
```

La cobertura se mide sobre `src/componentes` y `src/services` (configurado en `vite.config.js`).

---

## 6. Estructura del proyecto

```
Tienda-optica-react/
├── public/img/            # Imágenes de productos, blog y logos
├── src/
│   ├── componentes/       # Componentes reutilizables (Cabecera, Pie, Tarjeta, ItemCarrito, ...)
│   ├── pages/             # Vistas públicas y del panel de administración
│   ├── services/          # Lógica de negocio y acceso a datos (productos, ordenes, categorias, reportes)
│   ├── data/              # Datos base: productos, regiones y comunas, artículos del blog
│   ├── css/               # Hojas de estilo por pantalla
│   ├── test/setup.js      # Configuración de las pruebas
│   ├── App.jsx            # Definición de rutas
│   └── main.jsx           # Punto de entrada
├── index.html
├── vite.config.js         # Vite + configuración de Vitest
└── package.json
```

### Rutas principales

| Ruta | Vista | Acceso |
|---|---|---|
| `/` , `/catalogo`, `/producto/:id` | Inicio, catálogo y ficha de producto | Público |
| `/quienes_somos`, `/blog`, `/blog/:id`, `/contacto` | Páginas informativas | Público |
| `/login`, `/registro` | Autenticación | Público |
| `/carrito`, `/pago-correcto/:id`, `/pago-error` | Compra | Público |
| `/pedidos`, `/pedido/:id`, `/perfil` | Pedidos y perfil | Con sesión |
| `/admin/*` | Dashboard, usuarios, productos, categorías, órdenes, reportes, perfil | Administrador |

---

## 7. Conexión con el backend

El backend (Spring Boot + MySQL + JWT) vive en un repositorio aparte: <URL-DEL-REPOSITORIO-BACKEND>. Allí se explica cómo instalarlo.

- El backend corre en `http://localhost:8080` y ya acepta peticiones desde `http://localhost:5173` (CORS).
- Las páginas de este frontend **todavía leen y escriben en `localStorage`** mediante la carpeta `src/services/`. Para usar el backend hay que reemplazar esas funciones por llamadas HTTP a `/api/v1/...`.
- Las cuentas del frontend (administrador `12345`) y las del backend (`Admin123`) son independientes.

---

## 8. Solución de problemas

| Problema | Solución |
|---|---|
| `npm install` falla o aparecen errores de versión | Verifica `node -v`: debe ser 20.19+ o 22.12+ |
| El puerto 5173 está ocupado | Vite elige otro puerto y lo muestra en la terminal; usa esa dirección |
| `npm test` dice que no encuentra `vitest` o `jsdom` | Instala las librerías de la [sección 5](#5-pruebas-unitarias-vitest) |
| Quiero volver a los datos iniciales | En el navegador: `F12` → *Application* → *Local Storage* → *Clear All*, y recarga |
| Se perdieron el carrito o los pedidos | Los datos viven en el navegador; no se guardan si se usa modo incógnito o se borran los datos del sitio |
| Pantalla en blanco al abrir `dist/index.html` | Usa `npm run preview`; la aplicación necesita un servidor, no abre directo desde el archivo |



