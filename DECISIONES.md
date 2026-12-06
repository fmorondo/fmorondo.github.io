# Decisiones

Bitácora de decisiones de diseño/arquitectura de este repo: qué se decidió y
por qué, no solo qué cambió (eso ya lo cuenta `git log`). Cada entrada es
corta — una decisión destilada, no un resumen de la conversación completa.

Orden cronológico inverso: la entrada más reciente va arriba.

## 2026-12-06 — `utm.html` pasa a short.io (dnav.es) y añade «Solo acortar una URL»

**Decisión:** la versión provisional `nuevo_utm.html` (rama `claude/keen-brown-1xejpy`) se promueve a `utm.html`, recuperando `auth-check.js`; is.gd/v.gd se retiran. Se añade una tarjeta fija encima, «Solo acortar una URL» (una URL, sin UTM), visible junto al generador UTM sin selector de modo.
**Por qué:** el acortador oficial es short.io con dominio propio; la API key vive en el endpoint `its.diariodenavarra.es/fmorondo/shortio_endpoint/`, no en el HTML. Dos tarjetas visibles evitan un clic extra.
**Alternativas descartadas:** selector de modo (clic extra); key pública en el HTML.

## 2026-11-02 — Retirada de `transcripciones-antiguo.html`

**Decisión:** se borran la página antigua y su documentación; el servicio Cloud Run al que llamaba se apaga.
**Por qué:** cumplidas las dos semanas de plazo; el último uso real del servicio antiguo fue el 2026-10-13.
**Repos afectados:** `transcripcionesDN` (abandonado), ver su `DECISIONES.md`.

## 2026-10-14 — `transcripciones.html` pasa al servicio `transcriptor`

**Decisión:** la página de transcripción usa el servicio nuevo (`fmorondo/transcriptor`); la anterior queda como `transcripciones-antiguo.html` dos semanas y se retiran las páginas de prueba.
**Por qué:** `transcripcionesDN` queda obsoleto; ver el `DECISIONES.md` de `transcriptor`.
**Repos afectados:** `transcriptor`, `transcripcionesDN`.

## Criterio de arquitectura de servicios nuevos

**Decisión:** navegador primero (frontend 100 % estático), después Cloud Run sin OpenAI, y solo entonces con OpenAI; no subir de nivel «por si acaso». Detalle en `docs/ARQUITECTURA.md`.
**Por qué:** menos secretos, coste cero y menos dependencias de servicios externos.
