# Landing Page - Cabaña La Semilla

Landing page moderna y responsive para el alquiler de la cabaña "La Semilla".

## Características

- **Diseño Responsive**: Funciona perfectamente en dispositivos móviles, tablets y escritorio
- **Navegación Suave**: Smooth scroll entre secciones
- **Menú Móvil**: Hamburger menu animado para dispositivos móviles
- **Animaciones**: Efectos de fade-in al hacer scroll
- **Formulario de Contacto**: Sistema de contacto funcional
- **Diseño Moderno**: Interfaz limpia y atractiva con colores naturales

## Estructura de Archivos

```
portfolio proyectos/
├── index.html      # Estructura HTML principal
├── styles.css      # Estilos CSS
├── script.js       # JavaScript para interactividad
└── README.md       # Este archivo
```

## Secciones Incluidas

1. **Hero**: Sección de bienvenida con llamada a la acción
2. **Sobre Nosotros**: Información sobre la cabaña con estadísticas
3. **Características**: Grid con las amenidades de la cabaña
4. **Galería**: Muestra de imágenes (actualmente con placeholders)
5. **Testimonios**: Reseñas de huéspedes anteriores
6. **Contacto**: Formulario de consulta e información de contacto
7. **Footer**: Información adicional y enlaces

## Cómo Personalizar

### Cambiar Información de Contacto

Edita `index.html` en la sección de contacto (líneas ~290-320):

```html
<p>+54 9 11 1234-5678</p>  <!-- Teléfono -->
<p>contacto@lasemilla.com</p>  <!-- Email -->
<p>Zona montañosa, Argentina</p>  <!-- Ubicación -->
```

### Agregar Imágenes Reales

Actualmente la galería usa emojis como placeholders. Para agregar imágenes reales:

1. Crea una carpeta `images/` en el directorio
2. Agrega tus fotos
3. Reemplaza en `index.html`:

```html
<!-- Cambiar esto: -->
<div class="image-placeholder">🌄</div>

<!-- Por esto: -->
<img src="images/tu-foto.jpg" alt="Descripción">
```

### Cambiar Colores

Edita las variables CSS en `styles.css` (líneas 9-17):

```css
:root {
    --primary-color: #2d5016;    /* Verde oscuro */
    --secondary-color: #6b8e23;  /* Verde oliva */
    --accent-color: #d4a574;     /* Beige/dorado */
    /* ... */
}
```

### Modificar Características

Edita la sección de características en `index.html` (líneas ~115-150):

```html
<div class="feature-card">
    <div class="feature-icon">🔥</div>
    <h3>Tu Título</h3>
    <p>Tu descripción</p>
</div>
```

### Conectar el Formulario

El formulario actualmente simula el envío. Para conectarlo a un backend real:

Edita `script.js` (línea ~95):

```javascript
// Opción 1: Enviar a tu API
fetch('https://tu-api.com/contacto', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data)
});

// Opción 2: Usar un servicio como Formspree
// <form action="https://formspree.io/f/tu-id" method="POST">
```

## Cómo Usar

### Abrir Localmente

Simplemente abre `index.html` en tu navegador favorito.

### Subir a un Servidor

1. Sube todos los archivos a tu servidor web
2. Asegúrate de mantener la estructura de carpetas
3. Accede a través de tu dominio

### Hosting Gratuito

Puedes usar servicios como:
- **GitHub Pages**: Gratis, ideal para sitios estáticos
- **Netlify**: Deploy automático y gratis
- **Vercel**: Excelente para proyectos web

## Optimizaciones Recomendadas

### Para Producción

1. **Optimizar Imágenes**:
   - Usa formatos modernos (WebP)
   - Comprime las imágenes
   - Implementa lazy loading

2. **SEO**:
   - Agrega meta tags en `<head>`
   - Incluye Open Graph tags para redes sociales
   - Crea un sitemap.xml

3. **Performance**:
   - Minifica CSS y JavaScript
   - Usa CDN para recursos
   - Implementa caché

4. **Seguridad**:
   - Valida el formulario en el backend
   - Implementa protección contra spam (reCAPTCHA)
   - Usa HTTPS

## Tecnologías Utilizadas

- HTML5
- CSS3 (Grid, Flexbox, Custom Properties)
- JavaScript Vanilla (ES6+)
- Intersection Observer API
- No requiere frameworks o librerías externas

## Navegadores Soportados

- Chrome (últimas 2 versiones)
- Firefox (últimas 2 versiones)
- Safari (últimas 2 versiones)
- Edge (últimas 2 versiones)
- Móviles: iOS Safari, Chrome Mobile

## Soporte

Para personalizaciones adicionales o problemas, puedes modificar el código según tus necesidades.

---

**Desarrollado para Cabaña La Semilla** 🌱
