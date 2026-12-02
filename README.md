# Cómo actualizar tu catálogo (760 Mayorista)

Los precios, el stock y las fotos salen de una planilla de Google. Lo que cambies ahí aparece en el catálogo en unos 5 minutos, sin pedirle nada a nadie.

## Configuración (una sola vez)

1. Subí el archivo **Planilla 760 Mayorista.xlsx** a tu Google Drive.
2. Abrilo y andá a **Archivo > Guardar como Hojas de cálculo de Google**. A partir de ahora trabajás siempre sobre esa copia.
3. En esa planilla: **Archivo > Compartir > Publicar en la web**.
   - En el primer menú elegí la hoja **Productos**.
   - En el segundo elegí **Valores separados por comas (.csv)**.
   - Tocá **Publicar** y copiá el link que aparece.
4. Mandá ese link. Se pega una sola vez en el catálogo y queda conectado.
5. Subí la carpeta **catalogo** a **app.netlify.com/drop**: entrás, arrastrás la carpeta y te da un link propio y gratis para pasarle a tus clientes. Si querés que el link no se venza, creá una cuenta gratis en Netlify.

## Uso diario

Abrí la planilla en Google Sheets, en la compu o en el celular.

| Columna | Qué poner |
|---|---|
| precio | Precio del cajón, pack o unidad, sin $ ni puntos. Ej: `27000` |
| precio medio | Solo si vendés medio cajón o medio pack. Si no, vacío. |
| stock | `si` o `no`. Con `no` el producto se ve pero no se puede pedir. |
| etiqueta | `Nuevo` u `Oferta` (opcional) |
| nota | Texto corto bajo el nombre, ej: `mínimo 5 bolsas` (opcional) |
| unidad | `cajón`, `pack`, `caja`, `unidad` o `bolsa` |
| categoria | Escribila igual en todos los productos del mismo grupo |
| foto | Vacío = usa la foto que ya tiene. Para una nueva, ver abajo. |

- **Producto nuevo:** agregá una fila al final con un código que no se repita.
- **Sacar un producto:** borrá la fila.
- **No cambies los títulos de la fila 1.**

## Fotos nuevas

1. Sacá la foto con el celular, mejor sobre un fondo claro.
2. Subila a una carpeta de Google Drive.
3. En la foto: **Compartir > Cualquier persona con el enlace > Copiar enlace**.
4. Pegá ese enlace en la columna **foto** del producto.

## Si algo no anda

- Si la planilla no carga, el catálogo muestra la última lista que se subió, así que nunca queda vacío.
- Los cambios tardan unos 5 minutos porque Google demora en actualizar la versión publicada.
