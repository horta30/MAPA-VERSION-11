# 🚵 MAPA MTB ARAUCO V11

Mapa interactivo de senderos de Mountain Bike en la región de Arauco, Chile.

## 🎯 Mejoras V11

### ✨ Nuevas Características

1. **Diseño Limpio y Optimizado** ✅
   - Formato como foto de referencia
   - Interfaz más limpia y profesional
   - Negro optimizado para mejor lectura

2. **Líneas en UN SOLO COLOR** ✅
   - Todas las líneas en verde (#00e5a0)
   - SIN diferencia de color entre XC y DH
   - Evita confusión con colores de dificultad
   - Tags mantienen información de tipo

3. **Un Botón de Descarga Inteligente** ✅
   - Botón verde "DESCARGAR SENDERO"
   - Al presionar → muestra dropdown
   - Opciones: GPX / KMZ
   - Descarga directa de archivos

4. **Desnivel Visible** ✅
   - Popups muestran desnivel
   - Tarjetas muestran desnivel
   - Formato: "+XXXm / -XXXm"

## 🚀 Instalación en GitHub

### Paso 1: Descomprime
```bash
unzip MAPA_ARAUCO_V11.zip
cd MAPA_ARAUCO_V11
```

### Paso 2: Crea Repositorio
1. https://github.com/new
2. Nombre: `mapa-mtb-arauco`
3. Público
4. Create repository

### Paso 3: Sube Archivos

**Con Git:**
```bash
git init
git add .
git commit -m "Initial commit - Mapa MTB Arauco V11"
git remote add origin https://github.com/TU-USUARIO/mapa-mtb-arauco.git
git branch -M main
git push -u origin main
```

### Paso 4: Activa GitHub Pages
1. Settings → Pages
2. Branch: `main`, Folder: `/`
3. Save

## 📁 Estructura

```
mapa-mtb-arauco/
├── index.html
├── README.md
├── css/styles.css      ← Diseño limpio optimizado
├── js/app.js          ← Un botón de descarga
├── data/trails.js
├── gpx/               ← 14 archivos GPX
├── kmz/               ← 16 archivos KMZ
└── rutas.geojson
```

## 🎨 Uso

### Tarjetas:
```
┌─────────────────────────────┐
│ LOS ALAMOS XC    [XC][AZUL] │
├─────────────────────────────┤
│ DISTANCIA     58.30 km      │
│ DESNIVEL      +450m / -450m │
├─────────────────────────────┤
│ [DESCARGAR SENDERO]         │  ← Click aquí
│    ↓ Muestra:               │
│    • Descargar KMZ          │
│    • Descargar GPX          │
└─────────────────────────────┘
```

### Mapa:
- Todas las líneas en verde
- Click en línea → selecciona
- Popup con información completa

## 📊 Rutas

- **15 senderos** mapeados
- **345.7 km** totales
- **14 GPX** para Strava
- **16 KMZ** originales

## 📝 Changelog

### V11 (Actual)
- ✅ Todas las líneas en verde (sin XC/DH)
- ✅ Un botón "DESCARGAR SENDERO"
- ✅ Dropdown con GPX / KMZ
- ✅ Diseño limpio optimizado
- ✅ Negro mantenido y mejorado

### V10
- ✅ Desnivel en todos los lugares
- ✅ Botones KMZ/GPX en tarjetas

## 🛠️ Tecnologías

- MapLibre GL JS 4.0
- JSZip 3.10
- Vanilla JavaScript
- CSS Variables
- OpenStreetMap

## 📄 Licencia

MIT License

---

**Mapa MTB Arauco V11** - ❤️ Chile 🚵‍♂️
