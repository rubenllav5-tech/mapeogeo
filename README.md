# MapeoGeo — Ficha de campo geológica

Aplicación web de página única (`index.html`), 100% offline, para el levantamiento de
estaciones geológicas en **superficie** e **interior mina**.

## Características

- Dos modos independientes: **Superficie** / **Interior Mina** (formularios separados, sin mezcla de datos).
- Coordenadas UTM manuales o autocompletadas por GPS (conversión lat/lon → UTM incluida, sin dependencias externas).
- Litología en cascada: Sedimentaria (subgrupo → tipo de roca), Ígnea (composición SiO₂ × textura → tipo de roca + minerales), Metamórfica (protolito × grado → tipo de roca + minerales índice).
- Geomorfología, estructuras (falla, diaclasas, veta, filón/dique, manto/sill, muestreo por intervalo), alteración y mineralización, todo bajo la **convención RHR (regla de la mano derecha)** para azimut/buzamiento.
- Registro fotográfico (2–4 fotos por estación, comprimidas en el navegador).
- Almacenamiento local (`localStorage`) — no requiere conexión ni backend.
- Exportación a **Excel (.xlsx)** con dos hojas (Superficie / Interior Mina), generado en el propio navegador sin librerías externas.

## Uso

Abrir `index.html` directamente en cualquier navegador móvil o de escritorio. No requiere instalación ni servidor.

## Publicar en GitHub Pages

1. Subir este repositorio a GitHub.
2. Ir a **Settings → Pages** y activar Pages sobre la rama `main` (carpeta raíz).
3. La app quedará disponible en `https://<usuario>.github.io/<repo>/`.

## Empaquetar como APK (PWABuilder)

El repo incluye `manifest.json` y `sw.js` (service worker) listos para convertir la app en un PWA instalable y empaquetarla como APK con [PWABuilder](https://www.pwabuilder.com/).

Para activarlos, agregar estas dos líneas dentro del `<head>` de `index.html` (no vienen incluidas por defecto, para no tocar el archivo original):

```html
<link rel="manifest" href="./manifest.json">
<script>
  if ('serviceWorker' in navigator) {
    window.addEventListener('load', () => navigator.serviceWorker.register('./sw.js'));
  }
</script>
```

También hace falta agregar los íconos `icons/icon-192.png` e `icons/icon-512.png` referenciados en `manifest.json` (192×192 y 512×512 px).

Luego, en PWABuilder:
1. Ingresar la URL publicada (GitHub Pages u otro hosting HTTPS).
2. Generar el paquete Android (APK/AAB).

## Estructura del repositorio

```
mapeogeo/
├── index.html      # Aplicación completa (HTML + CSS + JS), sin cambios respecto al original
├── manifest.json   # Manifest PWA (opcional, para instalación/APK)
├── sw.js           # Service worker (opcional, para offline como PWA instalada)
└── README.md
```

## Notas

- `index.html` se mantiene exactamente igual al código funcional original; no se alteró ninguna línea de su lógica, estilos o marcado.
- Los archivos de PWA (`manifest.json`, `sw.js`) son aditivos y opcionales — la app funciona igual sin ellos, simplemente sin la posibilidad de "instalarse".
