# Casa Alofoke — One Tab (Vite + React)

Tracker no oficial hecho por fans. Muestra:
- Video en vivo primero
- Contador de espectadores (livecounts.io) y visitas (CountAPI)
- Tabla de posiciones con %
- Panel de Ajustes con autenticación local (usuario/clave en el código)

## 🚀 Cómo correr local
```bash
npm i
npm run dev
```

## 🏗️ Build de producción
```bash
npm run build
# salida en dist/
```

## 🌐 Desplegar en Cloudflare Pages
1. Crea un repo en GitHub y sube todo el contenido de esta carpeta.
2. En Cloudflare Pages: **Create a project** → **Connect to Git** → elige tu repo.
3. **Build command:** `npm run build`
4. **Output directory:** `dist`
5. (Opcional) Node: 18+

## 🔧 Ajustes rápidos
- Click en **Ajustes** (arriba a la derecha). Primero pide autenticación.
- Credenciales por defecto (puedes cambiarlas en `src/App.jsx`):
  - Usuario: `Alofoke`
  - Contraseña: `PrinceMatias1`

La configuración (colores, ID de YouTube, participantes y votos) se guarda en `localStorage` para tu navegador.

## ⚠️ Notas
- Si livecounts no carga embebido, usa el botón **Ver contador externo**.
- Asegúrate de usar el **ID** correcto: puedes poner el ID de **video** o el ID de **canal** (empieza por `UC...`).

---
Hecho con ♥
