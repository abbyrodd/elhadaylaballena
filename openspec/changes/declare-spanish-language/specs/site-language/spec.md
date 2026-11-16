# Spec Delta

## Purpose

Define el idioma principal de las páginas públicas para que navegadores y tecnologías de asistencia interpreten correctamente su contenido.

## ADDED Requirements

### Requirement: Declarar español como idioma principal del sitio
Todas las páginas públicas del sitio SHALL declarar español como idioma principal en el elemento raíz del documento HTML.

#### Scenario: Páginas públicas en español
- **WHEN** se consulta la página de inicio o cualquiera de las páginas Jabones, Libros y Postales, incluida su versión estática generada
- **THEN** el elemento raíz HTML declara `lang="es"`
