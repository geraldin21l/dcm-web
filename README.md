# Web de DCM Design & Construction

- `index.html`: la web completa (textos, estilos y funciones).
- `.nojekyll`: indica a GitHub que publique los archivos tal cual.

## 0. Antes de publicar
- [ ] Confirmar que 928 755 795 tiene WhatsApp.
- [ ] Confirmar que los miembros del equipo autorizan aparecer con su nombre.
- [ ] Añadir el logo oficial y las fotos o renders, o aceptar publicar con espacios reservados.
- [ ] Validar colores y tipografías contra el manual de marca.
- [ ] No subir el Documento Maestro: es de uso interno.

## 1. Probar en tu computadora
Descomprime el .zip y abre `index.html` con doble clic (con internet, para cargar las tipografías).

## 2. Subir a GitHub
1. Crea una cuenta en github.com y verifica tu correo.
2. Botón **+** > **New repository**. Nombre: `dcm-web`. Visibilidad: **Public** (en el plan gratuito, Pages requiere repositorio público). Pulsa **Create repository**.
3. Pulsa **uploading an existing file**.
4. Arrastra `index.html`, `README.md` y `.nojekyll` (los archivos descomprimidos, no el .zip).
5. Pulsa **Commit changes**.

`.nojekyll` es un archivo oculto. Si no lo ves, créalo en GitHub con **Add file > Create new file**. La web funciona igualmente sin él.

## 3. Activar GitHub Pages
1. En el repositorio: **Settings** > **Pages**.
2. En **Source**, elige **Deploy from a branch**.
3. Rama **main**, carpeta **/ (root)**, y **Save**.
4. Espera unos minutos y recarga. La dirección será `https://TU-USUARIO.github.io/dcm-web/`.

## 4. Dominio propio (opcional)
1. Compra el dominio (.com en un registrador; .pe en punto.pe o un distribuidor).
2. En **Settings > Pages > Custom domain**, escribe `www.tudominio.com` y guarda.
3. En el panel DNS del proveedor del dominio crea:

| Tipo | Nombre | Valor |
|---|---|---|
| CNAME | www | TU-USUARIO.github.io |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |

4. Espera la propagación (puede tardar hasta 24 horas) y marca **Enforce HTTPS**.

## 5. Revisión después de publicar
- [ ] Abrir en celular y computadora.
- [ ] Probar el menú, las capas del dibujo y la lista de sectores.
- [ ] Enviar una consulta de prueba por WhatsApp.

## 6. Actualizar la web
Abre `index.html` en GitHub, pulsa el lápiz, edita y haz **Commit changes**. La web se actualiza sola en unos minutos.

Para agregar una foto: súbela al repositorio (por ejemplo `clinica.jpg`) y en `index.html`, dentro de `<style>`, añade:

    .work div:first-child{background:linear-gradient(transparent,#2a1a2e),url(clinica.jpg) center/cover}

## Problemas comunes
- **Error 404:** revisa que el archivo se llame `index.html` y esté en la raíz.
- **No se ven los cambios:** espera unos minutos y recarga con Ctrl+F5.
