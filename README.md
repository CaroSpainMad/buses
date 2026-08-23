# MIS ENLACES - PWA

Gestor de enlaces como Progressive Web App. Funciona offline y se puede instalar en tu dispositivo.

## CARACTERÍSTICAS

✅ Agregar/eliminar enlaces dinámicamente  
✅ Almacenamiento persistente (localStorage)  
✅ Funciona sin conexión (offline)  
✅ Se instala como app nativa en móvil/desktop  
✅ Sincronización automática entre pestañas  
✅ Diseño responsive  

## INSTALACIÓN EN GITHUB PAGES

### INSTRUCCIONES PARA GITHUB (SIN TERMINAL)

1. Ve a https://github.com/CaroSpainMad/buses
2. Click en **"Add file"** → **"Upload files"**
3. Arrastra estos 4 archivos:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `README.md`
4. Click en **"Commit changes"**
5. Ve a **Settings** → **Pages**
6. En "Source" selecciona **"Deploy from a branch"**
7. En "Branch" selecciona **"main"** y **"/ (root)"**
8. Click en **"Save"**

**Tu app estará en**: `https://CaroSpainMad.github.io/buses`

## INSTALAR COMO APP

### En móvil Android/iPhone:
1. Abre el enlace en Chrome/Safari
2. Pulsa el menú (⋮) → "Instalar app"
3. Confirma

### En desktop (Windows/Mac/Linux):
1. Abre el enlace en Chrome/Edge
2. Pulsa el icono de instalar (arriba a la derecha)
3. Confirma

## USAR LA APP

✏️ **Agregar enlace**: Escribe título + URL y pulsa "Agregar"  
🗑️ **Eliminar enlace**: Pasa el ratón y pulsa la ✕  
📱 **Offline**: Funciona sin conexión a internet  

Los enlaces se guardan automáticamente en tu dispositivo.

## ACTUALIZAR LA APP

Si quieres cambiar algo:

1. Edita los archivos (`index.html`, etc.)
2. Sube los cambios:
   ```bash
   git add .
   git commit -m "Tu mensaje"
   git push origin main
   ```
3. La app se actualiza automáticamente en 5-10 minutos

## ESTRUCTURA DE ARCHIVOS

```
mis-enlaces/
├── index.html      # Página principal
├── manifest.json   # Configuración de la PWA
├── sw.js           # Service Worker (offline)
└── README.md       # Este archivo
```

## NOTAS

- **Primer enlace**: "De billares s Legazpi" viene por defecto
- **Almacenamiento**: Los datos se guardan localmente en cada dispositivo
- **Sin servidor**: No necesita backend, todo es client-side
- **Seguro**: HTTPS automático en GitHub Pages

---

Creado con ❤️
