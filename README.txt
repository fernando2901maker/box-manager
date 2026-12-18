BOX MANAGER – paquete web inicial

Archivos:
- index.html: aplicación web
- manifest.webmanifest: configuración para instalar como acceso directo/PWA
- sw.js: caché básica para carga posterior

Para instalarla como aplicación desde Chrome:
1. Publica estos archivos en un hosting HTTPS (por ejemplo, un servicio de hosting estático).
2. Abre la URL HTTPS en Chrome en Android.
3. Menú ⋮ > Instalar aplicación o Añadir a pantalla de inicio.

Importante:
- El inventario se guarda en localStorage del navegador de ese dispositivo.
- Exporta respaldos JSON regularmente desde BOX.
- OCR usa Tesseract.js desde CDN y requiere internet para cargar la biblioteca inicialmente; la lectura se realiza en el navegador.
- Este paquete es un prototipo inicial, no una publicación ya alojada en internet.
