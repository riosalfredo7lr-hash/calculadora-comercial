# Calculadora Comercial

Aplicación web progresiva (PWA) para Android, en español y con persistencia local offline.

## Incluye
- Presupuestos con foto desde cámara o galería.
- Precio abreviado: `1340` se interpreta como `$1.340.000`.
- Planes de tarjeta por recargo porcentual o con importe de cuota manual.
- Planes de crédito personal por coeficiente o con importe de cuota manual.
- Vista previa y generación de imagen PNG vertical.
- Compartir mediante el menú nativo de Android (cuando el navegador admite compartir archivos) y guardar imagen.
- Administración de bancos, promociones, créditos, empresa/logo y contraseña.
- Exportar e importar backup JSON.
- IndexedDB local y service worker para uso offline.

## Ejecutar en Android
1. Descomprimí el proyecto en una carpeta.
2. Publicá la carpeta en un hosting HTTPS estático (por ejemplo GitHub Pages).
3. Abrí la dirección HTTPS desde Chrome en Android.
4. Menú de Chrome → **Instalar aplicación** o **Agregar a pantalla principal**.
5. Abrí la aplicación instalada. Después de la primera carga, los recursos principales quedan disponibles offline.

Para probar localmente desde una computadora, serví la carpeta con un servidor HTTP. No alcanza con abrir `index.html` como archivo `file://` porque IndexedDB y el service worker requieren un origen web.

## Contraseña inicial
`1234`. Cambiala desde Administración → Empresa → Seguridad.

## Cálculos
- Contado: valor ingresado × 1.000.
- Tarjeta: total financiado = contado × (1 + recargo / 100); cuota = total financiado / cantidad de cuotas.
- Crédito personal: total financiado = contado × coeficiente; cuota = total financiado / cantidad de cuotas.

Los coeficientes y recargos son parámetros comerciales configurables; deben ser cargados y verificados por el comercio.

## Alcance y advertencias
Esta entrega es una primera versión funcional para uso personal, no una certificación de producción. Los datos permanecen en el almacenamiento del navegador/dispositivo: borrar datos del sitio o desinstalar puede eliminarlos. Exportá backups con frecuencia. La contraseña es una barrera de acceso local, no seguridad criptográfica; no almacenes datos sensibles. La función de compartir archivos depende de la compatibilidad del navegador Android. Para enviar a WhatsApp, si el navegador no admite adjuntar archivos directamente, guardá el PNG y adjuntalo desde WhatsApp.

## Estructura
- `index.html`: pantallas y estructura.
- `css/styles.css`: interfaz adaptable.
- `js/db.js`: IndexedDB, datos iniciales, backup e importación.
- `js/app.js`: navegación, validaciones, cálculos, imagen y administración.
- `manifest.json`: instalación PWA.
- `service-worker.js`: caché offline.
- `assets/icon.svg`: icono.
