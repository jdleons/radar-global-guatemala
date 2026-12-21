# Radar Global Guatemala (sitio estático)

Copia pública del dashboard semanal de WhyGuatemala.

- `index.html`: la página.
- `data/noticias.json` y `data/semanas.json`: el archivo acumulado. Para actualizar, reemplaza estos dos archivos y vuelve a publicar.

## Publicar en Vercel

```
npm i -g vercel   # o usa npx vercel
cd radar-global-guatemala
vercel --prod
```

La primera vez te pide iniciar sesión y crear el proyecto; después, cada `vercel --prod` actualiza el mismo sitio.
