# Srios Lab Styles - Inicio Rápido

> **¿Nuevo en Srios Lab Styles?** Esta guía te ayudará a comenzar en 5 minutos.

## 🚀 Instalación Rápida

### 1. Instalar
```bash
npm install srios-lab-styles
```

### 2. Incluir en tu HTML
```html
<link rel="stylesheet" href="node_modules/srios-lab-styles/dist/srios-lab-styles.css">
```

### 3. ¡Listo!
Ya puedes usar todas las clases de la librería.

## 🎯 Primeros Pasos

### Header básico
```html
<header class="header">
    <div class="container flex justify-between items-center">
        <div class="header-brand">
            <a href="#" class="link">Mi Sitio</a>
        </div>
        <nav class="header-nav">
            <a href="#" class="link">Inicio</a>
            <a href="#" class="link">Contacto</a>
        </nav>
    </div>
</header>
```

### Sección con tarjetas
```html
<section class="section">
    <h2 class="section-title">Mis Proyectos</h2>
    <div class="container">
        <div class="grid grid-cols-auto-fit gap-xl">
            <div class="card">
                <h3 class="card-title">Proyecto 1</h3>
                <p class="card-description">Descripción del proyecto</p>
                <a href="#" class="btn">Ver proyecto</a>
            </div>
        </div>
    </div>
</section>
```

## 🛠️ Utilidades Más Usadas

### Espaciado
```html
<div class="p-md">Padding mediano</div>
<div class="mt-lg">Margin top grande</div>
<div class="px-xl">Padding horizontal extra grande</div>
```

### Layout
```html
<div class="flex justify-center items-center">Centrado</div>
<div class="grid grid-cols-2 gap-lg">Grid 2 columnas</div>
<div class="container">Contenedor centrado</div>
```

### Tipografía
```html
<h1 class="text-3xl font-light">Título grande</h1>
<p class="text-secondary">Texto secundario</p>
<p class="text-center">Texto centrado</p>
```

## 🧩 Componentes Principales

### Botones
```html
<button class="btn">Botón principal</button>
<button class="btn btn-secondary">Botón secundario</button>
```

### Enlaces
```html
<a href="#" class="link">Enlace normal</a>
<a href="#" class="link link-underline">Enlace subrayado</a>
```

### Tarjetas
```html
<div class="card">
    <h3 class="card-title">Título</h3>
    <p class="card-description">Descripción</p>
</div>
```

## 📱 Responsive Automático

La librería es responsive por defecto. Los componentes se adaptan automáticamente a:

- **Desktop**: > 1024px
- **Tablet**: 768px - 1024px  
- **Mobile**: < 768px

## 🎨 Personalización Rápida

Sobrescribe las variables CSS para personalizar:

```css
:root {
    --text-color: #333;
    --bg-color: #fff;
    --accent-color: #007bff;
}
```

## 📚 Próximos Pasos

- 📖 [Guía Completa](css-library.md) - Todas las utilidades y componentes
- 🧩 [Ejemplos](../examples/) - Casos de uso prácticos
- 🎨 [Personalización](css-library.md#personalización) - Adaptar la librería

---

**¿Necesitas ayuda?** Consulta la [documentación completa](css-library.md) o abre un [issue en GitHub](https://github.com/sriosgit/srios-lab-styles/issues). 