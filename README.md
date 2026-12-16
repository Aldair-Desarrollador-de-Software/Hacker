# 🕶️ Hacker Ético — Landing Page

Página web de presentación (*landing page*) para un **negocio de servicios de ciberseguridad y pentesting ético**, con un diseño estilo **cyberpunk**: fondo oscuro, acentos en verde neón y azul neón, tipografía futurista y un efecto de **lluvia de caracteres tipo Matrix** de fondo.

El repositorio incluye **dos versiones** de la misma página:

| Versión | Archivo | Tecnología |
|---------|---------|------------|
| **Simple** | `index.html` | HTML + Bootstrap 5 (por CDN) + CSS propio. Se abre directo en el navegador, sin instalar nada. |
| **Pro** | `hacker-pro.tar.gz` | HTML + Tailwind CSS + DaisyUI, con proceso de compilación (Node.js + npm). |

Ambas muestran el mismo contenido (inicio, servicios, precios, sobre mí y contacto), con pequeñas diferencias de diseño entre sí.

---

## 📸 Captura de pantalla

<p align="center">
  <img src="https://github.com/user-attachments/assets/69f263d9-39cb-4f05-b464-a3c9f2423177" width="850" alt="Landing page Hacker Ético con tema cyberpunk">
</p>

🎬 Además, el repositorio enlaza un [video corto de demostración](https://www.youtube.com/watch?v=eZtTSiA5OuY&t=9s).

---

## 📄 Secciones de la página

| Sección | Contenido |
|---------|-----------|
| **Inicio** | Título animado con efecto de resplandor (*glow*), foto o avatar, y tres tarjetas destacando seguridad, protección y privacidad. |
| **Servicios** | Seis tarjetas: Phishing Profesional, Cracking de Aplicaciones, Hackeo Web, Seguridad de Red, Mobile Security y Cloud Security. |
| **Precios** | Tres planes (Básico $299, Professional $599 y Enterprise $1,299) con sus características, además de precios individuales por servicio en la versión Pro. |
| **Sobre mí** | Experiencia, certificaciones (CEH, OSCP, CISSP) y cifras de trayectoria. |
| **Canal de YouTube** *(solo versión simple)* | Enlace al canal de YouTube con botón de suscripción. |
| **Contacto** | Formulario con nombre, correo, asunto, mensaje y el servicio solicitado, más datos de contacto (correo, Discord, Telegram). |

> ℹ️ El formulario de contacto es solo de **maquetado**: no envía los datos a ningún lado todavía. Para que funcione, necesitas conectarlo a un servicio de formularios (como Formspree o EmailJS) o a tu propio backend.

---

## ✨ Características visuales

- 🌧️ **Efecto Matrix**: lluvia de caracteres en un `<canvas>` de fondo, generado con JavaScript puro.
- ✨ **Texto con resplandor neón** y tarjetas con efecto de elevación al pasar el cursor.
- 📱 **Diseño responsivo** (se adapta a pantallas de celular, tablet y escritorio).
- 🎨 **Paleta de colores personalizada**: verde neón `#39ff14`, azul neón `#00d4ff`, fondo oscuro `#0a0a0a` y tarjetas en `#1a1a2e`.
- 🔤 **Tipografías** Orbitron (títulos) y Rajdhani (texto), cargadas desde Google Fonts.
- 🧩 **Iconos** de Font Awesome.

---

## 🧰 Tecnologías

| Tecnología | Dónde se usa |
|------------|--------------|
| HTML5 | Ambas versiones |
| [Bootstrap 5.3.2](https://getbootstrap.com/) (CDN) | Versión simple |
| CSS personalizado | Versión simple |
| [Tailwind CSS 3.4](https://tailwindcss.com/) + [DaisyUI 4.12](https://daisyui.com/) | Versión Pro |
| [PostCSS](https://postcss.org/) + Autoprefixer | Compilación de la versión Pro |
| [Font Awesome 6](https://fontawesome.com/) | Ambas versiones (iconos) |
| [Google Fonts](https://fonts.google.com/) (Orbitron, Rajdhani) | Ambas versiones |
| JavaScript puro | Efecto Matrix y desplazamiento suave |
| [live-server](https://www.npmjs.com/package/live-server) | Servidor local de desarrollo para la versión Pro |

---

## 📁 Estructura del proyecto

```
Hacker/
├── README.md
├── index.html              # Versión simple (Bootstrap), lista para abrir directo
└── hacker-pro.tar.gz        # Versión Pro (Tailwind + DaisyUI), comprimida
    └── (al descomprimir)
        └── hacker-pro/
            ├── index.html           # HTML de la versión Pro
            ├── package.json         # Dependencias y scripts de npm
            ├── tailwind.config.js   # Colores, animaciones y temas de DaisyUI
            ├── postcss.config.js    # Configuración de PostCSS
            ├── src/
            │   └── input.css        # Punto de entrada de Tailwind
            └── dist/
                └── output.css       # CSS ya compilado (listo para usar)
```

---

## ▶️ Cómo ejecutarlo

### Opción 1: versión simple (la más rápida)

No necesita instalar nada.

1. Clona el repositorio:
   ```bash
   git clone https://github.com/Aldair-Desarrollador-de-Software/Hacker.git
   cd Hacker
   ```
2. Abre **`index.html`** haciendo doble clic, o con un servidor local si prefieres:
   ```bash
   npx live-server
   ```

### Opción 2: versión Pro (Tailwind + DaisyUI)

#### Requisitos

- [Node.js y npm](https://nodejs.org/).
- [live-server](https://www.npmjs.com/package/live-server) (se instala en el paso 3).

#### Pasos

1. Descomprime el archivo:
   ```bash
   tar -xzvf hacker-pro.tar.gz
   cd hacker-pro
   ```
2. Instala las dependencias del proyecto:
   ```bash
   npm install
   ```
3. Instala `live-server` de forma global (si no lo tienes):
   ```bash
   npm install -g live-server
   ```
   Si da un error de permisos en Linux:
   ```bash
   sudo npm install -g live-server
   ```
4. Compila los estilos de Tailwind y abre la página, cada uno en su propia terminal:
   ```bash
   npm run watch   # recompila dist/output.css cuando edites src/input.css
   npm run dev     # abre index.html con live-server
   ```
   O, si tu sistema lo permite, con un solo comando:
   ```bash
   npm start
   ```

> 💡 El proyecto ya incluye `dist/output.css` compilado, así que si **no** vas a modificar los estilos, puedes saltarte `npm run watch` y abrir `index.html` directamente con `npm run dev` o `npx live-server`.

---

## 🛠️ Personalización

| Qué quieres cambiar | Dónde (versión simple) | Dónde (versión Pro) |
|---------------------|--------------------------|------------------------|
| Precios y planes | Sección `#precios` en `index.html` | Igual, en `hacker-pro/index.html` |
| Servicios ofrecidos | Sección `#servicios` | Igual |
| Colores del tema | Variables `:root` dentro de `<style>` | `tailwind.config.js` → `theme.extend.colors` |
| Animaciones (glow, float, scanline) | Bloques `@keyframes` en `<style>` | `tailwind.config.js` → `theme.extend.keyframes` |
| Datos de contacto | Sección `#contacto` | Igual |
| Enlace de YouTube | Sección `#youtube` | *(no incluida en esta versión)* |
| Temas de DaisyUI | — | `tailwind.config.js` → `daisyui.themes` |

---

## ⚠️ Cosas por revisar antes de publicarla

- 📬 **El formulario de contacto no envía nada todavía.** Conéctalo a un servicio de formularios o a tu propio backend antes de usarlo con clientes reales.
- 🔗 **Varios íconos sociales del pie de página** (Twitter, LinkedIn, GitHub, Discord) usan `href="#"` y no llevan a ningún perfil real; solo el de YouTube en la versión simple tiene un enlace.
- 📅 El año del aviso de derechos varía entre versiones: `© 2026` en la versión Pro y `© 2024` en la simple. Conviene dejar el mismo en ambas.
- 🖼️ La versión simple usa dos fotos de stock de Unsplash como ejemplo; reemplázalas por una imagen propia o un avatar real.
- 📺 El `<iframe>` de la sección de YouTube no tiene una URL configurada (`src=""`); puedes quitarlo o apuntarlo a un video o a la vista de embed de tu canal.

---

## 📄 Licencia

Proyecto con fines de plantilla y portafolio personal. Agrega aquí la licencia de tu preferencia (por ejemplo, MIT).
