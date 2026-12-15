# Catálogo de ventas — resumen (v42)
Plataforma multi-tienda (catálogo + pedidos por WhatsApp). Un solo archivo `plataforma.html`, backend Supabase (proyecto `catalogo`, ref ocwrpyumrquxiquvgnbl), login con Google, alojada en GitHub Pages (klavdivsjac-arch/Tienda) y copia en Netlify. La tienda de Cami (`index.html`, Firebase) NO se toca.

## Novedades v42 — importar el Excel de otras apps de inventario
- El importador busca productos en TODAS las hojas del Excel (detecta la fila de títulos aunque haya títulos arriba) e ignora las que no sirven (Comparativa, Proveedores, Clientes, Ventas, Movimientos de stock…).
- Reconoce nombres de columnas de otras apps: Nombre/Producto, Precio de venta/PVP/Precio, Stock/Existencia, Stock mínimo (= aviso de stock bajo), Categoría, Unidad, y columnas de imagen (Imagen, Foto, Foto URL, Image, Img…, también numeradas).
- Solo carga datos del catálogo. NUNCA carga precio de compra, proveedor, código de barras, SKU ni ubicación. Antes de importar muestra qué hojas y columnas se usan y cuáles no.
- Categorías: si se parecen a las de la app se usan esas (Almacén → Almacén y supermercado); si no, se crean con el nombre original.
- Fotos: links en columnas de imagen o fotos pegadas en la hoja de productos.

## Novedades v41 — Backup y restauración en Excel
- **Administrar → "Backup e importar (Excel)":**
  - **💾 Descargar backup en Excel:** un .xlsx con todos los productos: nombre, precio, precio anterior, stock, unidad, pedido mínimo, categoría, descripción, escalas por mayor, estado, tipo, variantes, disponible desde, aviso de stock bajo, WhatsApp de la publicación y **Imagen 1 … Imagen N** (hasta 12 fotos por producto, con sus links). Incluye hoja "Leeme" con instrucciones. Muestra hace cuántos días hiciste el último backup.
  - **📥 Restaurar / cargar:** se elige el .xlsx (o CSV). Si el nombre ya existe se actualiza; si no, se crea. Muestra una revisión antes de importar (nuevos, a actualizar, fotos, filas con problemas).
  - **Fotos:** (1) links https en las columnas Imagen 1…12 (también varios links en una celda), (2) fotos pegadas sobre la fila del producto en Excel (flotantes; se achican y se suben a la tienda). Si la fila trae fotos reemplaza las del producto; si no, se conservan. Respeta el máximo de fotos del plan.
  - **Plantilla Excel de ejemplo** descargable (y `PLANTILLA_PRODUCTOS_EJEMPLO.xlsx` en este zip). El CSV queda en "Opciones avanzadas".
- Sin librerías nuevas: el lector y escritor de .xlsx están dentro del propio archivo.
- Límite conocido: las imágenes "dentro de la celda" (función nueva de Excel) no se pueden leer; la app avisa y sugiere "Colocar sobre las celdas" o links.
- Las escalas por mayor siguen privadas (documento wsecret); el backup las incluye porque lo descarga el dueño.

## Versiones anteriores
v40: teléfonos con código de país (+595/+54/+55), miles con punto, categorías con buscador (47), "Próximamente" con foto. v39: datos mayoristas privados, alerta de precios, caché IndexedDB, anti-XSS, páginas legales, accesibilidad, borrar mis datos. v38 cabecera comercial, v37 diseño moderno, v36 14 mejoras, v35 catálogo rápido, v34 modo mayorista.
SQL: todo aplicado en Supabase (incluye el límite anti-spam de denuncias). La v41 no necesita SQL nuevo.

## v43 — Selección y acciones en grupo en "Mis productos"
- Casilla en cada producto + casilla general en el encabezado.
- Filtros: por categoría (con cantidad), con foto / sin foto (con cantidad), más el buscador.
- Botones: "Seleccionar todos (N)" (todos los de la vista filtrada) y "Quitar selección".
- La selección se mantiene al cambiar de filtro o tocar "Ver más".
- Barra de acciones sobre lo seleccionado: Pausar, Activar, Cambiar categoría (o escribir una nueva), Eliminar (doble confirmación si son 10 o más).
- Guarda en tandas de 100; los productos sin foto muestran 🚫📷.

## v44 — Abrir bien desde WhatsApp / Instagram / Facebook
- Detecta el navegador interno de otras apps (Android e iPhone).
- En pantallas que piden Google (#/registro, admin, plataforma) muestra una tarjeta: "Abrir en Chrome" (Android), "Copiar link" y "Continuar de todas formas".
- El catálogo de clientes NO se bloquea: se ve normal desde WhatsApp.
- El link de Chrome conserva la pantalla (#/registro) mediante el parámetro ?h=.
- Si las librerías externas fallan, usa un servidor alternativo (unpkg / jsdelivr).
- Si la app tarda más de 15 s en arrancar, muestra "Reintentar" en lugar de quedarse tildada.

## v45 — Corrección
- La tarjeta "Abrilo en Chrome" ahora también aparece en #/crear (crear tienda) y #/super.
- Links correctos: inicio de la plataforma = plataforma.html (sin ?t=); crear tienda = plataforma.html#/crear. (#/registro es "Mi cuenta" de clientes dentro de una tienda.)
