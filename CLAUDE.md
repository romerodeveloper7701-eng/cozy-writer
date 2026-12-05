# Cozy Writer

App web de escritura estilo máquina de escribir: efecto de lámpara que
ilumina el cursor, sonidos de teclas y mezclador de sonidos ambiente.

## Contexto del desarrollador
Soy estudiante y estoy aprendiendo frontend con este proyecto.
Explica en español qué cambiaste y por qué, en pocas líneas.
Términos técnicos en inglés (component, state, hook).

## Stack
React + TypeScript + Vite. ESLint. Tailwind para estilos.

## Comandos
- `npm run dev`: servidor de desarrollo (http://localhost:5173)
- `npm run build`: compila para producción
- `npm run lint`: revisa el código con ESLint

## División del trabajo (IMPORTANTE)
Estas carpetas las programo yo para aprender. NO las modifiques
a menos que te lo pida explícitamente:
- `src/features/lampara/` (efecto lámpara, posición del caret)
- `src/features/audio/` (Web Audio API, sonidos y mezclador)
- `src/features/almacenamiento/` (IndexedDB, autosave)
- `src/features/editor/` (el área de escritura y su estado)

Si un cambio tuyo necesita tocar esas carpetas, dime qué cambiarías
y por qué, y espera a que yo lo haga.

Tu parte: estilos y animaciones del panel de ajustes, PWA,
exportar a .md/.txt, responsive y accesibilidad.

## Reglas
- Antes de instalar un paquete nuevo, dime cuál y para qué.
- No hagas commits; yo los hago.