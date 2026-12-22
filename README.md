# Inventario Físico — Carga Local

App standalone (sin backend, sin conexión requerida) para cargar en el celular un conteo
físico de inventario. Pensada para depósitos sin señal: todo corre en el navegador y los
datos se guardan en el celular.

## Cómo funciona

### 1. Base de artículos (opcional)
- Arranca con la **planilla vacía**.
- Con el botón **Importar** se puede cargar un Excel base (.xlsx/.xls). La app busca en
  cualquier hoja la fila de encabezados con las columnas **Part Number** y **Descripción**
  y crea esos artículos con cantidad 0.
- Importar **borra todo el inventario actual** (pide confirmación antes).

### 2. Buscar un artículo
- Escribís o escaneás un **Part Number** en el buscador (lector físico que actúa como
  teclado + Enter, o cámara con el botón 📷). Al escribir también se filtra la lista por
  Part Number o descripción.
- Si el código ya existe en el inventario (importado o cargado antes), abre su ficha.
- Si **no existe**, la app pide confirmación antes de agregarlo como artículo nuevo (puede
  ser un error de lectura del código de barras).

### 3. Ficha del artículo (una sola pantalla)
1. **SPQ (Q x Caja)**: obligatorio, se carga una sola vez por artículo. Hasta que no esté
   cargado, el resto de la ficha queda bloqueado. La **Descripción** es opcional.
2. **Cantidad**: se tipea con el teclado numérico en pantalla (hasta 6 dígitos).
3. **Unidad**: `CAJA` (se multiplica automáticamente x SPQ) o `UNIDADES` (piezas directas).
4. **Columna** de destino:
   - Caja cerrada en depósito
   - Caja abierta en depósito
   - Línea producción
   - Scrap
   - Terceros
   - Module Case
   - Producto terminado
5. **Sumar** guarda la carga y **no cierra la ficha**, para seguir cargando otras columnas
   del mismo artículo. **Deshacer** descarta la carga que se está armando (todavía no
   sumada). **Otro artículo** cierra la ficha y lleva al buscador.

Cada carga queda registrada en el listado "Cargas de este artículo" (con ✕ para eliminar
una carga puntual) y se ve el acumulado por columna y la **cantidad total** de piezas.
Desde la ficha también se puede **eliminar el artículo completo**.

### 4. Guardado
- Todo se guarda solo en el celular (`localStorage` del navegador): no se pierde si se
  cierra la pestaña ni si se corta la señal.
- **Guardia de memoria (~2 MB):** si se llega al tope, la app avisa, descarga el Excel y
  vacía las cantidades (los artículos quedan creados) para poder seguir cargando.

### 5. Exportar
- Botón **Exportar** genera `Inventario_Fisico_AAAA-MM-DD_HH-MM-SS.xlsx` con dos hojas:
  - **Inventario**: un renglón por artículo (Item, Part Number, Descripción, SPQ, una
    columna por cada destino, cantidad total y cantidad de cargas) y el total general.
  - **Cargas**: detalle de cada carga puntual (fecha y hora, columna, unidad, cantidad,
    piezas).
- Al exportar se ofrece **vaciar las cantidades** manteniendo los artículos creados (con
  SPQ y descripción), listos para un conteo nuevo.

### 6. Reiniciar
- Botón **Reiniciar** borra todo el inventario cargado (pide confirmación).

## Funciona sin internet
Las dos librerías que usa (lectura de códigos de barra y generación/lectura de Excel) están
copiadas dentro de la carpeta `vendor/` — no se descargan de internet en cada uso. Una
vez que el navegador cargó la página una vez, todo lo demás (cargar artículos, calcular
totales, importar y exportar el Excel) funciona sin señal.

## Cómo usarla 100% local (sin depender de ningún hosting)
Si el depósito no tiene señal ni siquiera para la primera carga, la forma más simple es
copiar la carpeta entera al celular y abrir `index.html` directamente desde el
explorador de archivos del teléfono (o con una app tipo "servidor local" / navegador que
permita abrir carpetas). Con esto:
- La carga manual y el lector físico (teclado) funcionan siempre.
- El **escaneo con cámara** puede no funcionar al abrir el archivo directamente
  (`file://`), porque los navegadores exigen HTTPS o `localhost` para dar permiso de
  cámara. Si necesitás cámara, usá la opción de instalar la PWA (ver abajo) al menos una
  vez con señal, y después te sigue funcionando offline.

## Instalar como app (recomendado)
1. Abrí la URL publicada (ver abajo) una sola vez con señal/wifi.
2. Desde el menú del navegador, "Agregar a pantalla de inicio".
3. A partir de ahí funciona como una app normal, sin necesidad de conexión.

## Actualizaciones
La app revisa si hay una versión nueva cada vez que se abre (con señal) y se recarga sola
cuando la encuentra, así todos los celulares quedan en la misma versión.

## Publicar / actualizar
Repo en GitHub Pages: `gustavozaltzman-lgtm/inventario-metagal-tasa`, rama `main`.
Cualquier cambio en estos archivos y `git push` actualiza el sitio publicado en uno o
dos minutos.
