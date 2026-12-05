---
name: pwa-offline
description: Convierte Cozy Writer en PWA instalable y offline.
  Úsala cuando se pida instalar la app, modo offline, manifest,
  service worker o caché.
---

# PWA de Cozy Writer

## Objetivo
1. Instalable desde el navegador (manifest con nombre, íconos, colores).
2. Funciona sin internet, incluidos los audios de ambiente.
3. Al haber versión nueva, avisa al usuario en lugar de
   actualizar en silencio.

## Procedimiento
1. Antes de instalar paquetes, propón cuáles y explica para qué.
2. Configura el manifest con los colores de la skill estilo-cozy.
3. Cachea los archivos de la app y los audios de `public/`.
4. Los textos del usuario viven en IndexedDB (carpeta
   `src/features/almacenamiento/`, que NO debes modificar);
   el service worker no debe tocarlos.
5. Explica cómo probarlo: `npm run build`, `npm run preview`,
   DevTools > Application > Service Workers, y modo offline.

## Al terminar
Explica en español qué es cada archivo nuevo y qué hace.