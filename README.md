# Vuelos a Cursos

Aplicación comunitaria para encontrar personas que viajan a un mismo curso de Vipassana fuera de España.

La versión actual usa **Cloudflare Workers + D1**. No depende de Supabase ni de un servicio que se pause por inactividad.

## Cómo funciona

- Los cursos se agrupan por centro, tipo de curso y fechas reales.
- Una persona crea el curso; las demás usan **Me apunto** para añadir su viaje.
- Si dos personas intentan crear exactamente el mismo curso, la segunda queda apuntada al curso ya existente de forma automática.
- El teléfono y correo solo se muestran cuando hay consentimiento expreso.
- El buscador usa el directorio público de dhamma.org y se actualiza automáticamente el primer día de cada mes.

## Publicar una actualización

El proyecto está preparado para desplegarse en la cuenta de Cloudflare que contiene la base D1 `vuelos-a-cursos`.

```bash
npm install
npm run db:migrate
npm run deploy
```

Antes de publicar desde un ordenador nuevo hay que iniciar sesión una vez con `npx wrangler login`.

## Datos y mantenimiento

La guía práctica para la persona responsable está en [MANTENIMIENTO.md](MANTENIMIENTO.md). La tarea mensual está configurada en `wrangler.jsonc`; no necesita que nadie edite una lista de centros.

## Estructura esencial

```text
src/main.js       Pantallas y formulario
src/worker.js     API, base de datos y actualización mensual de centros
migrations/       Estructura de la base D1
wrangler.jsonc    Configuración de Cloudflare
MANTENIMIENTO.md  Entrega para la persona que mantenga la web
```
