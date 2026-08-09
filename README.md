# Portafolio — Verónica Benjumea G.

Landing page de una sola página construida en HTML/CSS/JS puro (sin frameworks).

## Estructura
- `index.html` — contenido y estructura
- `styles.css` — estilos y paleta de color
- `script.js` — menú móvil

## Antes de publicar
Edita en `index.html`:
- Sección **Contacto**: reemplaza `tucorreo@ejemplo.com` por tu correo real
- Reemplaza el enlace `https://linkedin.com/in/tu-perfil` por tu LinkedIn real
- Si tienes fotos de los proyectos (El Charcu, Doña Bertha, etc.), puedes agregarlas
  dentro de las tarjetas correspondientes usando `<img src="...">`

## Cómo subirlo a GitHub

```bash
cd portafolio
git init
git add .
git commit -m "Primera versión del portafolio"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/portafolio.git
git push -u origin main
```

(Antes crea el repositorio vacío en GitHub llamado, por ejemplo, `portafolio`)

## Cómo desplegarlo en Vercel

1. Entra a vercel.com y haz clic en **"Add New Project"**
2. Selecciona el repositorio `portafolio` que acabas de subir a GitHub
3. Vercel detecta que es un sitio estático — deja la configuración por defecto
4. Clic en **Deploy**
5. En 1-2 minutos tendrás una URL pública tipo `portafolio-tuusuario.vercel.app`

Después puedes conectar un dominio propio desde el panel de Vercel si lo deseas.

## Cómo probarlo localmente antes de subir
Simplemente abre el archivo `index.html` en tu navegador (doble clic), o si tienes Python instalado:

```bash
python3 -m http.server 8000
```

Y visita `http://localhost:8000`
