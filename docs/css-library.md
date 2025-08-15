# Srios Lab Styles - Guía Completa

> **Nota**: Esta es la documentación técnica completa. Para una introducción rápida, consulta el [README.md](../README.md).

Una librería CSS moderna, modular y reutilizable basada en utilidades y componentes genéricos.

## 📋 Tabla de Contenidos

- [Variables CSS](#variables-css)
- [Sistema de Utilidades](#sistema-de-utilidades)
- [Componentes](#componentes)
- [Layout](#layout)
- [Responsive](#responsive)
- [Ejemplos de Uso](#ejemplos-de-uso)
- [Personalización](#personalización)
- [Instalación](#instalación)

## 🎨 Variables CSS

### Colores
```css
--text-color: #fff;           /* Color principal del texto */
--bg-color: #000;             /* Color de fondo principal */
--accent-color: #999;         /* Color de acento */
--accent-color-light: #ccc;   /* Color de acento claro */
--accent-color-dark: #666;    /* Color de acento oscuro */
--border-color: #444;         /* Color de bordes */
```

### Espaciado
```css
--spacing-xs: 0.25rem;    /* 4px */
--spacing-sm: 0.5rem;     /* 8px */
--spacing-md: 1rem;       /* 16px */
--spacing-lg: 1.5rem;     /* 24px */
--spacing-xl: 2rem;       /* 32px */
--spacing-2xl: 3rem;      /* 48px */
--spacing-3xl: 4rem;      /* 64px */
```

### Tipografía
```css
--text-xs: 0.75rem;       /* 12px */
--text-sm: 0.875rem;      /* 14px */
--text-base: 1rem;        /* 16px */
--text-lg: 1.125rem;      /* 18px */
--text-xl: 1.25rem;       /* 20px */
--text-2xl: 1.5rem;       /* 24px */
--text-3xl: 2rem;         /* 32px */
--text-4xl: 2.5rem;       /* 40px */
```

### Pesos de Fuente
```css
--font-light: 300;
--font-normal: 400;
--font-medium: 500;
--font-semibold: 600;
```

## 🛠️ Sistema de Utilidades

### Espaciado

#### Padding
```html
<div class="p-xs">Padding extra pequeño</div>
<div class="p-sm">Padding pequeño</div>
<div class="p-md">Padding mediano</div>
<div class="p-lg">Padding grande</div>
<div class="p-xl">Padding extra grande</div>
<div class="p-2xl">Padding 2x grande</div>
<div class="p-3xl">Padding 3x grande</div>
```

#### Padding Direccional
```html
<div class="pt-md">Padding top</div>
<div class="pb-md">Padding bottom</div>
<div class="px-md">Padding horizontal</div>
<div class="py-md">Padding vertical</div>
```

#### Margin
```html
<div class="m-xs">Margin extra pequeño</div>
<div class="m-sm">Margin pequeño</div>
<div class="m-md">Margin mediano</div>
<div class="m-lg">Margin grande</div>
<div class="m-xl">Margin extra grande</div>
<div class="m-2xl">Margin 2x grande</div>
<div class="m-3xl">Margin 3x grande</div>
```

#### Margin Direccional
```html
<div class="mt-md">Margin top</div>
<div class="mb-md">Margin bottom</div>
<div class="mx-auto">Margin horizontal centrado</div>
```

### Tipografía

#### Tamaños
```html
<p class="text-xs">Texto extra pequeño</p>
<p class="text-sm">Texto pequeño</p>
<p class="text-base">Texto base</p>
<p class="text-lg">Texto grande</p>
<p class="text-xl">Texto extra grande</p>
<p class="text-2xl">Texto 2x grande</p>
<p class="text-3xl">Texto 3x grande</p>
<p class="text-4xl">Texto 4x grande</p>
```

#### Pesos
```html
<p class="font-light">Texto ligero</p>
<p class="font-normal">Texto normal</p>
<p class="font-medium">Texto medio</p>
<p class="font-semibold">Texto semi-negrita</p>
```

#### Colores
```html
<p class="text-primary">Texto principal</p>
<p class="text-secondary">Texto secundario</p>
<p class="text-secondary-light">Texto secundario claro</p>
<p class="text-secondary-dark">Texto secundario oscuro</p>
```

#### Alineación
```html
<p class="text-left">Texto izquierda</p>
<p class="text-center">Texto centrado</p>
<p class="text-right">Texto derecha</p>
```

#### Transformaciones
```html
<p class="uppercase">TEXTO MAYÚSCULAS</p>
<p class="lowercase">texto minúsculas</p>
<p class="capitalize">Texto Capitalizado</p>
```

### Layout

#### Flexbox
```html
<div class="flex">Display flex</div>
<div class="flex flex-col">Flex columna</div>
<div class="flex flex-row">Flex fila</div>
<div class="flex flex-wrap">Flex con wrap</div>
<div class="flex flex-nowrap">Flex sin wrap</div>

<div class="flex items-center">Alinear items centro</div>
<div class="flex items-start">Alinear items inicio</div>
<div class="flex items-end">Alinear items final</div>

<div class="flex justify-center">Justificar centro</div>
<div class="flex justify-start">Justificar inicio</div>
<div class="flex justify-end">Justificar final</div>
<div class="flex justify-between">Justificar entre</div>
<div class="flex justify-around">Justificar alrededor</div>

<div class="flex gap-xs">Gap extra pequeño</div>
<div class="flex gap-sm">Gap pequeño</div>
<div class="flex gap-md">Gap mediano</div>
<div class="flex gap-lg">Gap grande</div>
<div class="flex gap-xl">Gap extra grande</div>
<div class="flex gap-2xl">Gap 2x grande</div>
```

#### Grid
```html
<div class="grid">Display grid</div>
<div class="grid grid-cols-1">1 columna</div>
<div class="grid grid-cols-2">2 columnas</div>
<div class="grid grid-cols-3">3 columnas</div>
<div class="grid grid-cols-auto-fit">Columnas auto-fit</div>
```

### Bordes
```html
<div class="border">Borde completo</div>
<div class="border-t">Borde superior</div>
<div class="border-b">Borde inferior</div>
<div class="border-l">Borde izquierdo</div>
<div class="border-r">Borde derecho</div>

<div class="border border-primary">Borde color principal</div>
<div class="border border-secondary">Borde color secundario</div>

<div class="rounded-sm">Borde redondeado pequeño</div>
<div class="rounded-md">Borde redondeado mediano</div>
<div class="rounded-lg">Borde redondeado grande</div>
```

### Posicionamiento
```html
<div class="relative">Posición relativa</div>
<div class="absolute">Posición absoluta</div>
<div class="fixed">Posición fija</div>
<div class="sticky">Posición sticky</div>

<div class="top-0">Top 0</div>
<div class="left-0">Left 0</div>
<div class="right-0">Right 0</div>
<div class="bottom-0">Bottom 0</div>

<div class="z-10">Z-index 10</div>
<div class="z-20">Z-index 20</div>
<div class="z-30">Z-index 30</div>
<div class="z-40">Z-index 40</div>
<div class="z-50">Z-index 50</div>
```

### Transiciones
```html
<div class="transition">Transición normal</div>
<div class="transition-fast">Transición rápida</div>
<div class="transition-slow">Transición lenta</div>
```

### Efectos Hover
```html
<div class="hover-scale">Escalar en hover</div>
<div class="hover-opacity">Opacidad en hover</div>
```

## 🧩 Componentes

### Botones
```html
<button class="btn">Botón principal</button>
<button class="btn btn-secondary">Botón secundario</button>
```

### Enlaces
```html
<a href="#" class="link">Enlace principal</a>
<a href="#" class="link link-secondary">Enlace secundario</a>
<a href="#" class="link link-underline">Enlace con subrayado</a>
```

### Tarjetas
```html
<div class="card">
    <h3 class="card-title">Título de la tarjeta</h3>
    <p class="card-description">Descripción de la tarjeta</p>
</div>
```

### Header/Navegación
```html
<header class="header">
    <div class="container flex justify-between items-center">
        <div class="header-brand">
            <a href="#">Logo</a>
        </div>
        <nav class="header-nav">
            <a href="#">Inicio</a>
            <a href="#">Proyectos</a>
            <a href="#">Contacto</a>
        </nav>
    </div>
</header>
```

### Dropdown
```html
<div class="dropdown">
    <button>Menú</button>
    <div class="dropdown-menu">
        <a href="#" class="dropdown-item">Opción 1</a>
        <a href="#" class="dropdown-item">Opción 2</a>
        <a href="#" class="dropdown-item">Opción 3</a>
    </div>
</div>
```

### Secciones
```html
<section class="section">
    <h2 class="section-title">Título de sección</h2>
    <h3 class="section-subtitle">Subtítulo</h3>
    <p class="section-description">Descripción de la sección</p>
</section>
```

### Banner/Hero
```html
<section class="banner">
    <div class="banner-image">
        <img src="image.jpg" alt="Imagen principal" class="hover-scale">
    </div>
    <div class="banner-links">
        <a href="#" class="link link-underline">Enlace 1</a>
        <a href="#" class="link link-underline">Enlace 2</a>
    </div>
</section>
```

### Listas
```html
<ul class="list">
    <li class="list-item">Elemento 1</li>
    <li class="list-item">Elemento 2</li>
    <li class="list-item">Elemento 3</li>
</ul>

<ul class="list-bullet">
    <li>Elemento con viñeta</li>
    <li>Elemento con viñeta</li>
</ul>
```

### Código
```html
<code class="code">código inline</code>

<pre class="code-block">
    <code class="code">// Bloque de código
    function ejemplo() {
        return "Hola mundo";
    }</code>
</pre>
```

### Blockquote
```html
<blockquote class="blockquote">
    Esta es una cita importante que destaca del resto del contenido.
</blockquote>
```

### Navegación de Contenido
```html
<nav class="content-nav">
    <a href="#" class="nav-link">Anterior</a>
    <a href="#" class="nav-link">Siguiente</a>
</nav>
```

### Estados Vacíos
```html
<div class="empty-state">
    <p>No hay contenido disponible</p>
</div>
```

## 📐 Layout

### Contenedores
```html
<div class="container">Contenedor estándar (800px)</div>
<div class="container-sm">Contenedor pequeño (600px)</div>
<div class="container-lg">Contenedor grande (1200px)</div>
<div class="container-fluid">Contenedor fluido (100%)</div>
```

## 📱 Responsive

La librería incluye breakpoints responsive:

- **1024px y menos**: Tablets y pantallas medianas
- **768px y menos**: Tablets pequeñas
- **480px y menos**: Móviles grandes
- **360px y menos**: Móviles pequeños

Los componentes se adaptan automáticamente a estos breakpoints.

## 💡 Ejemplos de Uso

### Página Principal
```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Sitio</title>
    <link rel="stylesheet" href="main.css">
</head>
<body>
    <!-- Header -->
    <header class="header">
        <div class="container flex justify-between items-center">
            <div class="header-brand">
                <a href="#" class="link">Mi Sitio</a>
            </div>
            <nav class="header-nav">
                <a href="#" class="link">Inicio</a>
                <a href="#" class="link">Proyectos</a>
                <a href="#" class="link">Contacto</a>
            </nav>
        </div>
    </header>

    <!-- Banner Principal -->
    <section class="banner">
        <div class="banner-image">
            <img src="profile.jpg" alt="Perfil" class="hover-scale">
        </div>
        <div class="banner-links">
            <a href="#" class="link link-underline">GitHub</a>
            <a href="#" class="link link-underline">LinkedIn</a>
        </div>
    </section>

    <!-- Sección de Proyectos -->
    <section class="section">
        <h2 class="section-title">Mis Proyectos</h2>
        <div class="container">
            <div class="grid grid-cols-auto-fit gap-xl">
                <div class="card">
                    <h3 class="card-title">Proyecto 1</h3>
                    <p class="card-description">Descripción del proyecto</p>
                    <a href="#" class="btn">Ver proyecto</a>
                </div>
                <div class="card">
                    <h3 class="card-title">Proyecto 2</h3>
                    <p class="card-description">Descripción del proyecto</p>
                    <a href="#" class="btn btn-secondary">Ver proyecto</a>
                </div>
            </div>
        </div>
    </section>
</body>
</html>
```

### Formulario de Contacto
```html
<section class="section">
    <div class="container-sm">
        <h2 class="section-title">Contacto</h2>
        <form class="flex flex-col gap-lg">
            <div class="flex flex-col gap-sm">
                <label for="name">Nombre</label>
                <input type="text" id="name" class="p-md border rounded-md">
            </div>
            <div class="flex flex-col gap-sm">
                <label for="email">Email</label>
                <input type="email" id="email" class="p-md border rounded-md">
            </div>
            <div class="flex flex-col gap-sm">
                <label for="message">Mensaje</label>
                <textarea id="message" class="p-md border rounded-md" rows="5"></textarea>
            </div>
            <button type="submit" class="btn">Enviar mensaje</button>
        </form>
    </div>
</section>
```

## 🎨 Personalización

Para personalizar la librería, modifica las variables CSS en `:root`:

```css
:root {
    /* Cambiar colores */
    --text-color: #333;
    --bg-color: #fff;
    --accent-color: #007bff;
    
    /* Cambiar espaciado */
    --spacing-md: 1.5rem;
    
    /* Cambiar tipografía */
    --text-base: 1.1rem;
}
```

## 📦 Instalación

### Opción 1: NPM (Recomendado)
```bash
npm install srios-lab-styles
```

### Opción 2: CDN
```html
<link rel="stylesheet" href="https://unpkg.com/srios-lab-styles@latest/dist/srios-lab-styles.min.css">
```

### Opción 3: Descarga directa
1. Descarga desde [GitHub Releases](https://github.com/sriosgit/srios-lab-styles/releases)
2. Incluye el CSS en tu HTML:
```html
<link rel="stylesheet" href="srios-lab-styles.css">
```

### Verificar instalación
Abre la consola del navegador y verifica que las clases estén disponibles:
```javascript
document.querySelector('.btn') // Debería encontrar elementos con clase .btn
```

## 🤝 Contribuir

Esta librería está diseñada para ser modular y extensible. Puedes:

- Agregar nuevas utilidades
- Crear nuevos componentes
- Mejorar la documentación
- Reportar bugs o sugerir mejoras

---

**Nota**: Esta librería está optimizada para proyectos modernos y utiliza CSS Grid y Flexbox. Para soporte de navegadores antiguos, considera usar polyfills. 