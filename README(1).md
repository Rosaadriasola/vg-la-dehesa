
# Venta de Garage La Dehesa — Starter (PWA)

## Ejecutar local
```bash
npm i
npm run dev
```

## Build
```bash
npm run build
npm run preview
```

## Deploy en Vercel
1. Crea un repo en GitHub y sube el proyecto.
2. En https://vercel.com → "New Project" → importa el repo.
3. Framework Preset: **Vite**. Build command: `npm run build`. Output dir: `dist`.
4. Agrega tu dominio en: Project → Settings → **Domains**.

### DNS típico
- Si usas **Cloudflare / Namecheap**: crea un **CNAME** `www` → `cname.vercel-dns.com` (Proxied OFF al inicio). Luego en Vercel configura redirect raíz → `www`.
- Si usas **NIC.cl / otro** con registros A: apunta `@` a las IPs de Vercel (consulta panel Domains) y crea `CNAME` `www` → `cname.vercel-dns.com`.
- Espera propagación de DNS y verifica en Vercel → Domains → "Check".

## PWA (instalar en iPhone/Android)
- Android Chrome: menú ⋮ → "Agregar a pantalla de inicio".
- iOS Safari: botón "Compartir" → "Añadir a pantalla de inicio".

## Editor de fotos
Incluye un editor simple para **brillo**, **rotar 90°**, **enderezar** (-15° a +15°) y **recortar**. Toca "Editar" en cada foto de la publicación.
