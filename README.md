# Sitio SST Ecuador — Editable (Netlify CMS)

Este sitio está listo para desplegarse y editarse sin programar.

## ¿Qué incluye?
- Página *landing* optimizada para conversión (WhatsApp, formulario, casos).
- **CMS** (Netlify CMS) para editar textos, servicios, KPIs, WhatsApp, correo, etc.
- Blog y Casos de éxito.
- Formularios con Netlify Forms.

## Cómo editar
1. Sube la carpeta a un repositorio (GitHub, GitLab o Bitbucket).
2. Entra a Netlify y presiona **New site from Git** → selecciona tu repo.
3. Activa **Identity** y **Git Gateway** en Netlify para iniciar sesión al CMS.
4. En tu sitio, visita `/admin` para entrar al CMS (usa el botón “Enable Identity” y crea tu usuario).
5. Cambia tus datos en **Configuración del sitio** y guarda.

> Si quieres probar local, activa `local_backend` con `npx netlify-cms-proxy-server` y abre `index.html` con un servidor local.

## Formulario
El formulario está listo para Netlify (`data-netlify="true"`). En Netlify ve a **Forms** para ver los leads.

## Personalizar
- Cambia tu logo y fotos en la carpeta `/assets` desde el CMS.
- Edita textos y KPIs en **Configuración del sitio**.
- Agrega Casos en **Casos de éxito** y artículos en **Blog**.

## Dominio
1. Compra un dominio (ej. Namecheap, GoDaddy).
2. En Netlify → **Domain management** → agrega tu dominio.
3. Apunta tus DNS a Netlify (te da los registros).

## Analítica y Ads
Pega tu código de **GA4** o **Meta Pixel** al final de `index.html` donde dice “Analytics placeholder”.

## Soporte
Si te atoras, comparte acceso a tu repo y te lo dejo 100% en producción.
