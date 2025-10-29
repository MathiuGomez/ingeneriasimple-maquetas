# Portfolio Landing Page - Astro + TailwindCSS + GSAP

Landing page prototipo con diseño moderno usando Astro, Tailwind CSS v4 y animaciones GSAP.

## 🚀 Características

- ✅ Astro sin frameworks adicionales (React, Vue, Svelte)
- ✅ Tailwind CSS v4
- ✅ Animaciones GSAP con IntersectionObserver
- ✅ Diseño responsive (mobile: 1 columna, tablet: 2 columnas, desktop: 3 columnas)
- ✅ Header con borde y esquinas redondeadas
- ✅ Título de sección en tarjeta centrada
- ✅ Grid de 6 tarjetas de proyectos (3x2)
- ✅ Animaciones fade-in + slide desde abajo
- ✅ Efectos hover en tarjetas (scale, border glow)

## 📦 Instalación

### Prerrequisitos

- Node.js 18+ 
- npm

### Pasos

1. **Clonar/Descargar el proyecto**

2. **Instalar dependencias:**
```bash
npm install
```

3. **Iniciar servidor de desarrollo:**
```bash
npm run dev
```

El sitio estará disponible en `http://localhost:4321`

## 📁 Estructura del Proyecto

```
src/
├── components/
│   └── Card.astro          # Componente de tarjeta de proyecto
├── data/
│   └── projects.js         # Array con datos de proyectos
├── layouts/
│   └── MainLayout.astro    # Layout principal
├── pages/
│   └── index.astro        # Página principal
└── styles/
    └── global.css         # Estilos globales con Tailwind
```

## 🎨 Personalización

### Agregar tus proyectos

Edita `src/data/projects.js` y agrega tus proyectos:

```javascript
export const projects = [
  {
    title: "Mi Proyecto",
    description: "Descripción de tu proyecto",
    url: "https://tu-url.com",
    thumbnail: "/ruta/a/tu-imagen.jpg", // Coloca tus imágenes en /public/
  },
  // ... más proyectos
];
```

### Agregar imágenes

1. Coloca tus imágenes en la carpeta `public/`
2. Referencia la ruta desde `/` en el array de proyectos
   - Ejemplo: Si tu imagen es `public/project1.jpg`, usa `thumbnail: "/project1.jpg"`

### Personalizar colores

Los colores están definidos en `src/styles/global.css`:

```css
@theme {
  --color-blue-primary: #0A58CA;
  --color-blue-dark: #1B3A74;
  --color-blue-light: #E5F0FF;
}
```

Puedes usarlos directamente con `text-[#0A58CA]` o crear clases personalizadas.

## 🎬 Animaciones

Las animaciones están implementadas con GSAP:

- **Título de sección**: Fade-in con slide desde arriba
- **Tarjetas de proyectos**: Fade-in + slide desde abajo con efecto stagger
- **IntersectionObserver**: Las animaciones se activan cuando los elementos entran al viewport

### Modificar animaciones

Edita el script en `src/pages/index.astro` para ajustar:
- Duración: `duration`
- Delay: `delay` 
- Easing: `ease`
- Distancia: `y` (píxeles)

## 📱 Responsive Design

- **Mobile** (< 768px): 1 columna
- **Tablet** (768px - 1024px): 2 columnas  
- **Desktop** (> 1024px): 3 columnas

## 🛠️ Comandos Disponibles

| Comando           | Acción                                    |
| ----------------- | ----------------------------------------- |
| `npm install`     | Instalar dependencias                     |
| `npm run dev`     | Iniciar servidor de desarrollo            |
| `npm run build`   | Construir para producción                 |
| `npm run preview` | Preview de la build de producción        |

## 📝 Notas

- Tailwind CSS v4 **NO requiere** archivo `tailwind.config.cjs`
- La configuración se hace directamente en CSS con `@theme`
- GSAP se importa en componentes individuales donde se necesita
- Las imágenes deben estar en `/public` para ser accesibles

## 🎯 Próximos Pasos

1. Agrega tus proyectos en `src/data/projects.js`
2. Coloca tus imágenes en `public/`
3. Personaliza textos y descripciones
4. Ajusta colores si es necesario
5. ¡Listo para deploy!

---

Hecho con ❤️ usando Astro + Tailwind CSS + GSAP
