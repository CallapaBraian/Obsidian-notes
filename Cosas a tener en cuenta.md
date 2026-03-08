En VS Code, los archivos aparecen en **verde/amarillo/rojo** según el control de cambios de Git **solo cuando tienen modificaciones sin commitear**:

- 🟩 **Verde** → archivo **nuevo** que todavía no estaba en Git.
    
- 🟨 **Amarillo** → archivo ya versionado pero con cambios **no commiteados**.
    
- 🔴 **Rojo** → archivo eliminado.
    
- ⚪ (sin color) → archivo ya está en Git y **no tiene cambios pendientes**.




# Flujo estándar (actualizar el deploy)

1. **Guardá** los archivos en VS Code
    
2. **Ver el estado**
    

`git status`

3. **Traer lo último del remoto** (evita conflictos)
    

`git pull origin main`

4. **Preparar cambios**
    

- Todos:
    

`git add .`

- O selectivo:
    

`git add index.html style.css script.js`

5. **Crear el commit**
    

`git commit -m "Describe claramente lo que cambiaste"`

6. **Enviar al remoto (GitHub)**
    

`git push origin main`

7. **Verificar el deploy**
    

- En tu repo → pestaña **Actions** → workflow **“pages build and deployment”** debe quedar en verde.
    
- Abrí tu página: `https://callapabraian.github.io/Lenguaje-IV/` (refrescá con **Ctrl+F5**).
    

---

## Atajo en una sola línea

`git pull origin main && git add . && git commit -m "update" && git push origin main`

---

## Si algo falla (rápidas)

- **Pide autenticación** → ya lo solucionaste con autorización / token.
    
- **Push rechazado (non-fast-forward)**:
    

`git pull --rebase origin main git push origin main`

- **No se ve el cambio en la web**:
    
    - Confirmá que el workflow de **Actions** terminó OK.
        
    - Revisá rutas en `index.html` (usa relativas: `style.css`, `script.js`).
        
    - Forzá refresco del navegador (**Ctrl+F5**).
        
- **Conflictos al hacer pull**: resolvelos en los archivos marcados, luego:
    

`git add . git rebase --continue   # si estabas en rebase git commit              # si fue un merge normal git push origin main`

---

## Recordatorio de configuración de Pages

En **Settings → Pages**:

- **Source:** _Deploy from a branch_
    
- **Branch:** `main`
    
- **Folder:** `/ (root)`
    

Con eso, **cada push a `main`** dispara automáticamente el deploy.



# Version COMPLETA
# 🚀 Flujo completo de Git + GitHub Pages

## 🔹 A) Crear un repo desde cero (local → GitHub)

1. Crear carpeta y entrar:
    

`mkdir mi-proyecto cd mi-proyecto`

2. Iniciar Git:
    

`git init`

3. Crear un archivo (ej. `index.html`) y guardarlo.
    
4. Agregar los archivos:
    

`git add .`

5. Crear el primer commit:
    

`git commit -m "Primer commit"`

6. Conectar con GitHub (copiás la URL de tu repo nuevo):
    

`git remote add origin https://github.com/TU-USUARIO/TU-REPO.git`

7. Subir al remoto:
    

`git branch -M main git push -u origin main`

---

## 🔹 B) Clonar un repo existente (GitHub → local)

1. Clonar:
    

`git clone https://github.com/TU-USUARIO/TU-REPO.git`

2. Entrar a la carpeta:
    

`cd TU-REPO`

3. Revisar rama actual:
    

`git branch`

---

## 🔹 C) Flujo diario de trabajo

Cada vez que trabajás en el proyecto:

1. Traer lo último:
    

`git pull origin main`

2. Hacer cambios en tu código y **guardar**.
    
3. Ver el estado:
    

`git status`

4. Preparar cambios:
    

`git add .`

5. Crear commit:
    

`git commit -m "Descripción de los cambios"`

6. Subir al remoto:
    

`git push origin main`

---

## 🔹 D) Verificar el deploy en GitHub Pages

1. En GitHub → **Settings → Pages**
    
    - Source: `Deploy from a branch`
        
    - Branch: `main`
        
    - Folder: `/ (root)`
        
2. Esperar que el workflow **Actions → pages build and deployment** termine en verde.
    
3. Abrir tu sitio:
    

`https://tu-usuario.github.io/tu-repo/`

---

✅ Con esto tenés el **flujo completo**:

- `git init` → si empezás de cero.
    
- `git clone` → si traés un repo ya creado en GitHub.
    
- `add → commit → push` → para subir cambios y actualizar el deploy.


### 🔹 `npm run build`

- Lo que hace es **compilar tu proyecto React/Vite** para producción.
    
- Toma todo tu código (`.jsx`, `.css`, imágenes, etc.) y lo convierte en archivos **optimizados y estáticos** (HTML, CSS, JS) que se guardan en la carpeta `dist/`.
    
- Esos archivos son los que realmente entiende el navegador cuando un usuario entra a tu página.
    

👉 En pocas palabras:  
Pasa de _"código de desarrollo"_ → _"archivos finales optimizados para publicar en internet"_.

---

### 🔹 `npm run deploy`

- Este comando lo configuraste gracias al paquete **gh-pages**.
    
- Lo que hace es **subir la carpeta `dist/`** al branch especial llamado `gh-pages` de tu repositorio en GitHub.
    
- Ese branch es el que **GitHub Pages usa para mostrar tu sitio online**.
    

👉 En pocas palabras:  
Automáticamente manda tu proyecto al hosting gratuito de GitHub Pages y actualiza tu sitio.

---

⚡ **Flujo completo:**

1. `npm run build` → genera los archivos listos para producción en `dist/`.
    
2. `npm run deploy` → sube `dist/` a GitHub Pages → tu web queda publicada.


Flujo de Trabajo

git add .
git commit -m "TP4: contacto con mapa y EmailJS"
git push origin main
npm run build
npm run deploy