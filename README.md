# 🎤 Steve Carrillo - Sitio Web Personal

Sitio web personal del cantante Steve Carrillo, especializado en bolero y balada romántica de Veracruz, México.

---

## 📁 Estructura del Proyecto

```
steve-carrillo-website/
├── index.html          # Archivo principal del sitio
└── README.md           # Este archivo con instrucciones
```

---

## 🚀 CÓMO PUBLICAR EN VERCEL (Paso a Paso)

### Opción 1: Publicación Rápida (Sin cuenta de GitHub)

1. **Ir a Vercel**: Abre [https://vercel.com](https://vercel.com)

2. **Crear cuenta**: 
   - Haz clic en "Sign Up"
   - Puedes registrarte con tu email o con GitHub/GitLab

3. **Subir tu proyecto**:
   - Una vez dentro, haz clic en **"Add New..."** → **"Project"**
   - Selecciona **"Import Third-Party Git Repository"** o arrastra tu carpeta
   - Si tienes solo el archivo HTML, puedes usar la opción de **"Import from Git"** conectando primero a GitHub

4. **Configuración**:
   - **Project Name**: `steve-carrillo` (o el nombre que prefieras)
   - **Framework Preset**: Selecciona `Other`
   - No necesitas configurar nada más

5. **Deploy**: Haz clic en **"Deploy"** y espera unos segundos

6. **¡Listo!**: Tu sitio estará en una URL como `https://steve-carrillo.vercel.app`

---

### Opción 2: Publicación con GitHub (Recomendado)

#### Paso 1: Crear repositorio en GitHub

1. Ve a [https://github.com](https://github.com) e inicia sesión
2. Haz clic en el botón **"+"** → **"New repository"**
3. Nombre del repositorio: `steve-carrillo-website`
4. Deja las opciones por defecto y haz clic en **"Create repository"**

#### Paso 2: Subir archivos a GitHub

**Opción A - Desde la web:**
1. En tu nuevo repositorio, haz clic en **"uploading an existing file"**
2. Arrastra el archivo `index.html`
3. Haz clic en **"Commit changes"**

**Opción B - Desde VS Code:**
1. Abre la carpeta del proyecto en VS Code
2. Abre la terminal (Ctrl + `)
3. Ejecuta estos comandos:

```bash
git init
git add .
git commit -m "Primer commit - Sitio web Steve Carrillo"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/steve-carrillo-website.git
git push -u origin main
```

#### Paso 3: Conectar Vercel con GitHub

1. Ve a [https://vercel.com](https://vercel.com)
2. Haz clic en **"Add New..."** → **"Project"**
3. Selecciona **"Import Git Repository"**
4. Conecta tu cuenta de GitHub si no lo has hecho
5. Busca y selecciona tu repositorio `steve-carrillo-website`
6. Haz clic en **"Deploy"**

#### Ventaja de GitHub + Vercel:
Cada vez que hagas cambios en GitHub, Vercel actualizará automáticamente tu sitio.

---

## 🔒 CONFIGURACIÓN DE SEGURIDAD (Opcional pero Recomendado)

### Agregar dominio personalizado

1. En Vercel, ve a tu proyecto → **"Settings"** → **"Domains"**
2. Agrega tu dominio (ej: `stevecarrillo.com`)
3. Vercel te dará instrucciones para configurar DNS

### Habilitar HTTPS
- ✅ Vercel incluye HTTPS gratis automáticamente
- No necesitas hacer nada adicional

---

## 🛠️ CÓMO EDITAR EL SITIO EN VS CODE

### Extensiones Recomendadas:
1. **Live Server** - Para ver cambios en tiempo real
2. **Prettier** - Para formatear el código
3. **HTML CSS Support** - Autocompletado inteligente

### Para ver cambios localmente:
1. Abre `index.html` en VS Code
2. Haz clic derecho → **"Open with Live Server"**
3. El navegador se abrirá y mostrará tu sitio
4. Cada cambio que guardes se verá automáticamente

---

## 📝 GUÍA DE PERSONALIZACIÓN

### Cambiar colores:
Busca la sección `:root` en el CSS (línea ~25) y modifica:
```css
--gold: #c9a84c;        /* Color dorado principal */
--gold-light: #e2c478;  /* Dorado claro */
--dark: #0d0d0d;        /* Fondo oscuro */
```

### Cambiar imágenes:
Busca las etiquetas `<img src="...">` y reemplaza las URLs

### Cambiar textos:
Busca los textos entre etiquetas HTML y modifícalos directamente

### Cambiar número de WhatsApp:
Busca `522291335942` y reemplázalo por tu número (con código de país)

---

## 📧 Contacto

- **Email**: stevewilliamcarrillo@gmail.com
- **WhatsApp**: 229 133 5942
- **Instagram**: @Stevewilliamcar

---

## 📄 Licencia

© 2026 Steve Carrillo. Todos los derechos reservados.
