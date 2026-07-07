# Copia Local y Migración de Achiva-us.com

Este repositorio contiene un clon estático completo y 100% funcional del sitio web [https://achiva-us.com/](https://achiva-us.com/).

## Estructura del Proyecto

El sitio ha sido extraído, descargando todos sus recursos locales (HTML, CSS, JS, imágenes y fuentes), convirtiendo los enlaces dinámicos a rutas locales limpias:

- `/index.html` - Página de Inicio (Home)
- `/what-we-do/index.html` - What We Do
- `/how-we-do-it/index.html` - How We Do It
- `/job-security/index.html` - Job Security
- `/contact/index.html` - Contact
- `/wp-content/` y `/wp-includes/` - Assets, imágenes, estilos y scripts locales

---

## 1. Cómo Ejecutar el Sitio de Forma Local

Para abrir y navegar el sitio localmente utilizando un servidor web ligero, sigue estos pasos:

1. Asegúrate de tener **Node.js** instalado en tu computadora.
2. Abre la terminal en esta carpeta.
3. Ejecuta el siguiente comando para iniciar el servidor de desarrollo:
   ```bash
   npm run dev
   ```
4. El sitio se abrirá automáticamente en tu navegador en: [http://localhost:3001](http://localhost:3001).

*Alternativa sin Node.js:* También puedes abrir directamente el archivo `index.html` haciendo doble clic en tu explorador de archivos, aunque es recomendable usar el servidor local (`npm run dev`) para asegurar el correcto funcionamiento de rutas y estilos.

---

## 2. Cómo Subir el Sitio a Otro Servidor (Migración)

Dado que este clon es **estático** (no requiere base de datos ni procesamiento de PHP), la migración es extremadamente sencilla, segura y rápida.

### Opción A: Hosting Tradicional (Cpanel, FTP, Apache, Nginx)
1. Conéctate a tu nuevo servidor a través de FTP o ingresa al Administrador de Archivos de tu cPanel.
2. Ve a la carpeta pública principal (usualmente `public_html` o `www`).
3. Sube **todo el contenido** de esta carpeta local (excepto `node_modules` si se genera, `package.json` y `README.md`).
4. ¡Listo! Al ingresar a tu nuevo dominio, el sitio cargará instantáneamente.
