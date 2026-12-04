# Orbe

Asistente de casa que corre en el navegador, pensado para un iPhone viejo en Safari (sin borrar ni instalar nada).

## Archivos

- `index.html`: toda la app (diseño, voz, clima, temporizadores, alarmas, sonidos y lista).
- `icon-180.png`: ícono para "Agregar a pantalla de inicio".

No necesita servidor propio, cuenta ni llaves de API. El clima viene de Open-Meteo y todo lo demás se guarda en el propio dispositivo.

## Probar en tu red Wi‑Fi (sin micrófono)

Desde esta carpeta, en la Mac:

```bash
python3 -m http.server 8000
```

En el iPhone abre `http://<IP-de-tu-Mac>:8000`. La IP se obtiene con `ipconfig getifaddr en0`. Así funciona todo excepto el micrófono; puedes escribir las peticiones o tocar los ejemplos.

## Con micrófono

Safari solo permite el micrófono en páginas HTTPS. Sube esta carpeta a un hosting estático con HTTPS (GitHub Pages, Netlify o Cloudflare Pages) y abre esa dirección en el iPhone.

## Dejarlo como bocina

1. Safari › Compartir › Agregar a pantalla de inicio.
2. Ajustes › Pantalla y brillo › Bloqueo automático › Nunca.
3. Ajustes › General › Teclado › Activar dictado.
4. Opcional: Ajustes › Accesibilidad › Acceso guiado, para que se quede fijo en Orbe.
5. Conectado al cargador y con el volumen alto.

## Limitaciones

- No hay palabra de activación ("Oye…"): el navegador no puede escuchar todo el tiempo, se activa tocando el orbe.
- No controla HomeKit ni reproduce música; los sonidos ambientales se generan en el dispositivo.
- La compatibilidad con Safari de iOS 15 no se ha probado en un iPhone real.
