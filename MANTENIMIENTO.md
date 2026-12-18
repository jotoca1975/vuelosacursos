# Entrega y mantenimiento de Vuelos a Cursos

## Qué hay que recibir

1. Acceso de administrador al repositorio de GitHub que contiene este proyecto.
2. Acceso a la cuenta de Cloudflare donde están el Worker `vuelos-a-cursos` y la base de datos D1 `vuelos-a-cursos`.
3. Si se configura una dirección propia, acceso a la zona DNS del dominio en Cloudflare.

No hace falta entregar contraseñas, claves API ni la cuenta personal de nadie: basta con invitar a la persona responsable a ambas cuentas con el permiso adecuado.

## Funcionamiento sin mantenimiento manual

- El catálogo de centros procede del directorio público de dhamma.org.
- El Worker lo revisa automáticamente el día 1 de cada mes a las 06:00 UTC.
- Si el directorio responde con menos de 200 centros, la actualización se rechaza para no sustituir la lista válida por datos incompletos.
- Los cursos y los viajeros quedan almacenados en D1. Cloudflare no pausa el proyecto por falta de visitas.

No hay una lista de centros que mantener a mano.

## Actualizar la web

Para un cambio de textos, diseño o código:

1. Hacer el cambio en una rama de GitHub y revisarlo.
2. Publicarlo en la rama principal.
3. Ejecutar `npm run deploy` desde un equipo autorizado, o configurar el despliegue automático de Cloudflare desde GitHub.

Antes de desplegar por primera vez desde un equipo nuevo, ejecutar `npx wrangler login` y autorizar la cuenta de Cloudflare correspondiente.

## Corregir un dato excepcional

La web pública no ofrece editar o borrar datos para evitar que cualquiera modifique publicaciones ajenas. Si hiciera falta corregir un curso o un viaje, usar el panel de Cloudflare:

**Storage & databases → D1 → vuelos-a-cursos → Console**.

Conviene exportar una copia de D1 antes de una corrección manual importante.

## Vigilancia razonable

La aplicación no requiere atención cotidiana. Una vez cada pocos meses es suficiente comprobar que:

- La página abre y permite buscar un centro.
- El calendario mensual del Worker sigue activo.
- Cloudflare no muestra avisos de consumo o facturación.

Si el uso creciera mucho, añadir Cloudflare Turnstile o límites de publicación para reducir envíos automatizados.
