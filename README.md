# DesarrolloLeaflet

## Descripción
Aplicación web que utiliza Leaflet para la visualización de mapas e incluye funcionalidades de autenticación. También utiliza Mapbox como alternativa para mapas.

## Stack técnico
- Lenguajes: JavaScript, HTML, CSS, C#, TypeScript, YAML, JSON, PHP, Markdown
- Frameworks: Express, Flask, Node.js, React, Vite, Vue
- Librerías: Leaflet, Mapbox, Bootstrap, jQuery

## Estructura del proyecto
El proyecto principal se encuentra en la carpeta `AplicacionLogin`. Incluye:
- Controladores: AccountController, BiofisicaController, CuidadesController, FiltrosController, GR10Controller, GlaciaresController, HectorController, HomeController, ManageController, MapBoxController, MapaController, PruebaController, RMapasController, estructuraController
- Modelos: AccountViewModels, IdentityModels, ManageViewModels, REGION
- Configuración: Web.config, BundleConfig.cs, RouteConfig.cs, IdentityConfig.cs, Startup.Auth.cs
- Scripts: Incluye un módulo de búsqueda para mapas en `Scripts/Mapa/search/`

## Controladores
- AccountController: Gestión de cuentas de usuario
- BiofisicaController: Posiblemente relacionado con datos biofísicos
- CuidadesController: Gestión de ciudades
- FiltrosController: Aplicación de filtros
- GR10Controller: Posiblemente relacionado con una ruta o proyecto específico
- GlaciaresController: Gestión de glaciares
- HectorController: Posiblemente relacionado con un módulo específico
- HomeController: Controlador principal
- ManageController: Gestión de usuarios
- MapBoxController: Controlador para funcionalidades de Mapbox
- MapaController: Controlador para funcionalidades de mapas
- PruebaController: Para pruebas
- RMapasController: Posiblemente relacionado con recursos de mapas
- estructuraController: Posiblemente relacionado con estructura de datos

## Modelos
- AccountViewModels: Modelos para la gestión de cuentas
- IdentityModels: Modelos de identidad (autenticación)
- ManageViewModels: Modelos para la gestión de usuarios
- REGION: Modelo para regiones

## Configuración
- Web.config: Configuración de la aplicación web
- BundleConfig.cs: Configuración de bundles de scripts y estilos
- RouteConfig.cs: Configuración de rutas
- IdentityConfig.cs: Configuración de la identidad
- Startup.Auth.cs: Configuración de autenticación

## Documentación
- [Lista de Tiles para usar en Leaflet (algunos son gratis)](https://wiki.openstreetmap.org/wiki/Tiles)
