# Pronóstico del Clima por Ciudades

Aplicación SPA desarrollada con Vue 3 y Vue Router, que permite visualizar el clima actual de distintas ciudades de Chile, junto con su detalle, pronóstico semanal y estadísticas.

## Descripción
Este proyecto corresponde a una App de Clima construida como Single Page Application (SPA). La aplicación muestra un listado de ciudades con su clima actual y permite navegar a una vista de detalle para revisar más información de cada una.

## Vistas principales
- **Home**: muestra el listado de ciudades con temperatura y clima actual.
- **Detalle**: muestra la información ampliada de la ciudad seleccionada, incluyendo pronóstico semanal y estadísticas.

## Rutas configuradas con Vue Router

- `/` → Vista Home donde se muestran todas las ciudades.
- `/lugar/:id` → Vista Detalle que muestra información específica de la ciudad seleccionada.

## Funcionalidades
- Listado de ciudades
- Búsqueda por nombre con `v-model`
- Navegación entre vistas con Vue Router
- Ruta dinámica `/lugar/:id`
- Pronóstico semanal
- Estadísticas del clima
- Botón para volver al inicio
- Diseño personalizado con fondo temático

## Tecnologías utilizadas
- Vue 3
- Vue Router
- Vite
- JavaScript
- CSS

## Estructura del proyecto
```bash
src
 ├ assets
 │   └ img
 │       └ fondo1.png
 ├ components
 ├ data
 │   └ lugares.js
 ├ router
 │   └ index.js
 ├ views
 │   ├ HomeView.vue
 │   └ DetailView.vue
 ├ App.vue
 ├ main.js
 └ style.css

 ## Instrucciones para ejecutar el proyecto

1. Clonar el repositorio:

git clone https://github.com/tu-usuario/app-clima-vue.git

2. Entrar a la carpeta del proyecto:

cd app-clima-spa

3. Instalar las dependencias:

npm install

4. Ejecutar el servidor de desarrollo:

npm run dev

5. Abrir el navegador en la dirección que entrega la terminal, por ejemplo:

http://localhost:5173


## Repositorio en GitHub

El proyecto se encuentra disponible públicamente en GitHub:

🔗 https://github.com/tu-usuario/app-clima-spa
