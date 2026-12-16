
# Festival Control - Frontend demo

Demo web creada con React Native y Expo. Incluye datos de ejemplo y permite crear,
editar, filtrar, cambiar el estado y eliminar eventos desde la interfaz.

Esta versión no incluye backend ni persistencia: los cambios se mantienen solo en
memoria mientras la página está abierta y se reinician al recargarla.

## Requisitos e inicio rápido

Se recomienda Node.js 22.15 o superior.

```bash
npm ci
npm run web
```

## Publicación en Amplify Hosting

```bash
npm run build:web
```

La exportación estática se genera en `dist/`. Conecta la rama en Amplify Hosting
y utiliza `amplify.yml`; el pipeline solo instala dependencias y publica la web,
sin desplegar recursos de backend.


