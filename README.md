# Luciérnaga · Meditación

App web de respiración guiada, instalable en el celu y con funcionamiento sin internet.

## Archivos

- `index.html`: la app completa
- `manifest.webmanifest`: nombre, colores e íconos para instalarla
- `sw.js`: guarda la app en el celu para usarla sin señal
- `icons/`: íconos de la app
- `vercel.json`: encabezados para que la instalación y las actualizaciones funcionen bien

## Subir a Vercel

### Opción rápida (desde la terminal)

```bash
cd luciernaga
npx vercel          # la primera vez te pide loguearte y confirmar el proyecto
npx vercel --prod   # publica en producción
```

### Opción con GitHub (se actualiza sola en cada push)

```bash
cd luciernaga
git init
git add .
git commit -m "Luciérnaga: primera versión"
git branch -M main
git remote add origin https://github.com/Jet24can/luciernaga.git
git push -u origin main
```

Después, en vercel.com: **Add New → Project → importar `luciernaga`**. Framework: **Other**. No hace falta configurar build. Tocá **Deploy**.

## Instalar en el celu

- **Android (Chrome):** abrí el link y tocá "Instalar en el celu", abajo de todo en la app.
- **iPhone (Safari):** Compartir → "Agregar a inicio".

Si mantenés apretado el ícono en Android, aparece el atajo **Calmarme ya**.

## Cuando cambies algo

Subí la versión en la primera línea de `sw.js` (por ejemplo `luciernaga-v3`). Si no la cambiás, los celulares que ya la tienen instalada pueden seguir mostrando la versión vieja.
