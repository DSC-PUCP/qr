# QR de DSC PUCP

Este repositorio publica un redireccionador estático para el QR del banner de DSC PUCP. El QR impreso apunta siempre a:

- https://dsc-pucp.github.io/qr/

Esa dirección no cambia cuando se actualiza el sitio de destino, por lo que basta editar el redireccionador para reutilizar los QR impresos. GitHub Pages publica este repositorio desde la rama `main`, carpeta raíz.

## Cambiar el destino

1. Abre `index.html` y cambia la URL en el atributo `content` de la etiqueta `meta` `http-equiv="refresh"`. Por ejemplo:

   ```html
   <meta http-equiv="refresh" content="0; url=https://dsc.inf.pucp.edu.pe/">
   ```

2. Guarda el cambio, haz commit y súbelo a `main`:

   ```bash
   git add index.html
   git commit -m "Cambia destino del QR"
   git push origin main
   ```

3. Espera a que GitHub Pages publique el cambio y abre https://dsc-pucp.github.io/qr/ para comprobarlo. La publicación puede tardar unos minutos.

El script toma la URL de esa etiqueta, actualiza el enlace visible **Ir a DSC PUCP** y redirige con `location.replace`. La etiqueta `noindex` evita pedir a buscadores que indexen esta página. No hay analítica, frameworks ni proceso de compilación.

## Archivos del QR

- `assets/qr.svg`: formato vectorial para imprenta.
- `assets/qr.png`: imagen de 2000 × 2000 píxeles.

Ambos códigos contienen la dirección estable de GitHub Pages, con corrección de errores H y margen blanco de cuatro módulos. No hace falta regenerarlos al cambiar el destino.

**No renombres este repositorio ni la organización `DSC-PUCP`: la URL impresa del QR dejaría de funcionar.**
