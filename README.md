# Inventario de Semillas y Bulbos del Jardín (V4 · Planificador)

Aplicación web estática e interactiva (HTML/CSS/JS) para gestionar las **43 referencias** de semillas, bulbos y cormos (`SEM-01` a `SEM-43`), junto con la planificación mensual de siembra/plantación, asignación por bancales y zonas de riego, cohabitación en bancal, alertas de caducidad y desglose de césped, sustrato y riego.

## Contenido del repositorio

- `index.html`: Aplicación web completa (funciona directamente en GitHub Pages o en cualquier navegador).
- `clasificacion_semillas_jardin-v4.xlsx`: Hoja de cálculo original de referencia (V4).
- `.nojekyll`: Evita que GitHub Pages procese archivos con Jekyll.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo, `inventario-semillas-jardin`).
2. Sube los archivos de este paquete a la rama `main` (en la raíz del repositorio).
3. En GitHub, ve a **Settings → Pages**.
4. En **Build and deployment → Branch**, selecciona **`main`** y carpeta **`/ (root)`**, y guarda.
5. En unos minutos estará disponible en `https://<tu-usuario>.github.io/<nombre-del-repo>/`.

## Notas

- Los cambios realizados en el navegador (estados, bancales asignados, notas) se guardan en `localStorage` y pueden exportarse a **JSON** o **CSV** desde la barra superior.
