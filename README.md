# IO Lab — Ecosistema web de aprendizaje

Proyecto listo para GitHub Pages, Netlify y Vercel.

Archivos de despliegue agregados:
- `index.html`: entrada raíz y redirección al Sitio A.
- `.github/workflows/deploy-github-pages.yml`: despliegue automático en GitHub Pages.
- `netlify.toml`: configuración para Netlify.
- `vercel.json`: configuración para Vercel.
- `.gitignore`: evita subir claves, dependencias y archivos temporales.
- `DEPLOYMENT.md`: guía paso a paso.
- `scripts/deploy-github.sh`: script opcional para subir a GitHub.


## Sitios
- `sitio-a/index.html`: aprendizaje, módulos, ejercicios, quices, tutor demo y glosario.
- `sitio-b/index.html`: solucionario completo para todos los ejercicios.
- `backend/`: plantilla Node/Express para integrar un tutor IA con clave segura.

## Ejecución local recomendada
```bash
cd io-ecosistema-web
python -m http.server 8080
```
Abra:
- http://localhost:8080/sitio-a/
- http://localhost:8080/sitio-b/

También puede abrir `index.html` directamente, aunque algunas políticas del navegador pueden limitar rutas relativas.

## Despliegue GitHub Pages
```bash
git init
git add .
git commit -m "Publicar ecosistema IO"
git branch -M main
git remote add origin https://github.com/USUARIO/io-ecosistema-web.git
git push -u origin main
```
En GitHub: Settings → Pages → Deploy from branch → main / root.

## Netlify
Arrastre la carpeta `io-ecosistema-web` al panel de Netlify o use:
```bash
npm install -g netlify-cli
netlify deploy --dir .
netlify deploy --prod --dir .
```

## Vercel
```bash
npm install -g vercel
vercel
vercel --prod
```

## Checklist
- Verificar carga de MathJax y Chart.js con internet activo.
- Probar buscador, quices, LocalStorage y formularios.
- Confirmar contraste y navegación por teclado.
- No subir `.env` con claves privadas.


## Actualización de teoría ampliada

Cada módulo del Sitio A incorpora ahora un marco teórico ampliado con descripción detallada, supuestos, variables, problemas de aplicación, ventajas, limitaciones y chequeos de validación antes de aplicar el modelo.
