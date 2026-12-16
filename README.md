
## Requisitos

- Node.js 22.15 o superior para las herramientas de despliegue de Amplify.

## Inicio rápido

```bash
npm ci
npm run web
```

La app necesita `amplify_outputs.json`, generado al desplegar el backend. Este archivo está ignorado por Git y no debe subirse al repositorio.

## Exportación para AWS Amplify Hosting

```bash
npm run build:web
```

El resultado estático se genera en `dist/`. Conecta en Amplify Hosting la rama que usarás para la demo, activa Fullstack CI/CD y usa `amplify.yml`. El pipeline despliega Amplify Data y después publica `dist/`.

El modelo `Event` está en `amplify/data/resource.ts`. Amplify Data genera la API GraphQL de AppSync y la tabla DynamoDB. La API usa una API key pública para esta demo; no guardes datos sensibles.


