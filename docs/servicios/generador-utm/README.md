# Generador UTM

## Resumen

- Entrada: `utm.html`
- Tipo: utilidad HTML estatico que acorta mediante un endpoint propio (short.io, dominio `dnav.es`)
- Funcion: acortar una URL suelta, o generar variantes UTM por canal y acortarlas

## Flujo funcional

### Solo acortar una URL

La tarjeta superior acorta una unica URL sin anadir UTM. Si short.io no responde, muestra un error y no devuelve resultado.

### Generar UTM

1. El usuario pega una o varias URLs, una por linea.
2. Introduce una seccion que se reutiliza como `utm_campaign`.
3. El frontend crea cuatro variantes por URL:
  - Story de Instagram
  - Post de Instagram
  - WhatsApp
  - LinkedIn
4. Cada caja permite copiar o acortar de forma individual.
5. El boton global `Acortar todo` procesa todas las cajas secuencialmente.

## Implementacion

- `utm.html`
- `styles.css`

## Integraciones externas

- `https://its.diariodenavarra.es/fmorondo/shortio_endpoint/` (POST `{url}` -> `{shorturl}`): proxy que guarda la API key de short.io; el frontend no lleva credenciales.

## Parametros generados

Cada configuracion fija `utm_source`, `utm_medium` y otros campos como `utm_content` o `utm_id`. El frontend usa `URL.searchParams.set`, por lo que sobreescribe parametros UTM ya existentes.

## Riesgos y limites

- Depende de la disponibilidad del endpoint propio y de short.io.
- Si una URL no es valida, `addUtmParams` la devuelve sin cambios.
- El nombre `linkedIn` y `Whatsapp` se mantiene tal cual en el codigo; si hay convenciones analiticas estrictas, habria que revisarlo.
