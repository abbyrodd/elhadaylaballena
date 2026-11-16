# Proposal

## Why

Las páginas contienen texto en español, pero declaran inglés (`lang="en"`) en su elemento raíz. Esto comunica un idioma incorrecto a navegadores y tecnologías de asistencia; declarar español mejora la interpretación y accesibilidad del contenido.

## What Changes

- Declarar el español (`lang="es"`) como idioma principal en la página de inicio y en las páginas de Jabones, Libros y Postales.
- Mantener el idioma de todo el contenido vigente; este cambio corrige metadatos y no implica traducir textos.

## Capabilities

### New Capabilities
- `site-language`: Idioma principal declarado en las páginas públicas del sitio.

### Modified Capabilities
- Ninguna. El proyecto aún no tiene capacidades OpenSpec existentes.

## Impact

- Plantillas fuente: `src/index.html`, `src/jabones.html`, `src/libros.html` y `src/postales.html`.
- Las páginas estáticas generadas en `docs/` reflejarán el idioma actualizado al ejecutar la compilación del sitio.
- No se modifican rutas, contenido visible, dependencias ni comportamiento interactivo.
