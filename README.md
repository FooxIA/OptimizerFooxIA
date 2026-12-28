# OptimizerFooxIA v1.3.0

Herramienta gratuita de FooxIA para optimizar cortes de tableros de melamina y preparar presupuestos en soles.

**[Abrir OptimizerFooxIA en el navegador](https://fooxia.github.io/OptimizerFooxIA/)** · **[Descargar OptimizerFooxIA](https://github.com/FooxIA/OptimizerFooxIA/raw/refs/heads/main/OptimizerFooxIA.zip)**

1. Abre la versión web. Si prefieres trabajar sin conexión, descomprime el ZIP y abre `OptimizerFooxIA.html` en tu navegador.
2. Importa un despiece de Sistema Matriz (XML o Excel), OpenCutList o Excel. También puedes arrastrar el archivo a la app. Configura las medidas de los tableros y pulsa **Optimizar cortes**.
3. Exporta la lista de piezas, los planos o el presupuesto. Para obtener un PDF, selecciona **Guardar como PDF** en el diálogo de impresión del navegador.

[Ver versiones y notas de publicación](https://github.com/FooxIA/OptimizerFooxIA/releases)

## Despiece, materiales y personal

- Edita las celdas directamente en **Despiece**. Pulsa un encabezado para alternar el orden. La casilla **Girar** permite el giro cuando la veta lo admite. En **Detalles** puedes fijar la orientación.
- En **Tableros → Unificar materiales**, marca primero el tablero que conservará el precio, las medidas, la veta y el stock. Después marca los materiales equivalentes del mismo grosor. La app conserva los nombres alternativos para próximas importaciones.
- En **Presupuesto → Personal del proyecto**, añade el pago diario y los días de cada ayudante. El nombre es opcional. Movilidad y alimentación figuran en el detalle cuando tienen un importe mayor que cero.

## Tableros y trabajos del taller

Las medidas sugeridas son **2440 × 2150 mm** para los tableros de 18 mm y **2440 × 1830 mm** para el Fibroplus de 3 mm. Puedes cambiarlas según tu proveedor.

El despiece de Excel de Sistema Matriz conserva el **Ranurado** y el **Abisagrado** en campos separados. Pueden editarse junto con las observaciones y aparecen en el PDF. Si el XML que exporta Sistema Matriz carece de estos campos, usa el Excel para conservar los mecanizados.

## Cotización para el cliente

En **Presupuesto → PDF para cliente**, puedes completar los datos de la empresa y, si quieres, indicar el cliente, la descripción y la vigencia. El documento muestra el proyecto y el precio total. Usa **PDF interno** para consultar el detalle de costos del taller.

La ganancia se aplica al subtotal de tableros, cantos e insumos. El personal, la movilidad y la alimentación se suman al precio como costos.

## XML de Sistema Matriz

El importador usa el largo y el ancho de corte del XML tal como vienen. Los cantos se conservan por lado. Elige el XML con **Importar XML, CSV o Excel** o arrástralo al navegador.

En Windows, instala la versión web desde Chrome o Edge y elige **OptimizerFooxIA** en **Abrir con** para un XML. Si Sistema Matriz abre el archivo con la asociación de Windows, puede usar esa misma aplicación. Si pide una ruta a un ejecutable propio, abre el XML desde OptimizerFooxIA.

## Acomodos y veta

Pulsa **Optimizar cortes** para ver el primer plan. Si se encuentran otras distribuciones con las mismas piezas pendientes y la misma cantidad y formato de tableros, usa **Ver otro acomodo** o los botones del plano para comparar. Al cambiar de acomodo también cambia el plano que se exportará.

En **Tableros**, indica si la veta corre por el largo o por el ancho. En **Editar pieza**, indica si la veta debe correr por el largo o por el ancho de la pieza, o si quieres fijar su orientación en el plano. **Girar** permite que el motor pruebe 90° cuando la veta lo admite. Para pedir un giro específico, selecciona la pieza en el plano y pulsa **Girar 90° y reacomodar**. Cuando el material tiene media plancha y el giro no cabe en el tablero actual, se busca un acomodo entre todas sus planchas con las medidas y los precios ya configurados. Si la pieza cambia de plancha, el plano abre ese tablero y la deja seleccionada.

Antes de ofrecer un acomodo, el motor intenta eliminar los tableros menos ocupados. Aplica el cambio únicamente cuando todas las piezas siguen colocadas con cortes válidos.

## Reacomodar el plano

En **Plano de corte**, elige un tablero y pulsa **Reacomodar**. El motor explora otras distribuciones en todas las planchas de ese material, incluidas las medias planchas. Conserva los formatos, las cantidades y los precios. Prueba distintos órdenes de colocación, cortes de guillotina y los giros permitidos por la veta y las orientaciones fijadas.

Cada búsqueda da prioridad a un retazo rectangular grande y también puede mostrar una distribución distinta con un retazo igual o menor. Compara sus medidas y usa **Deshacer reacomodo** para recuperar el plano anterior. Pulsa **Reacomodar** otra vez para buscar más variantes. Si la búsqueda no encuentra una distribución nueva, se conserva el plano actual.

## Motor de corte por franjas

Al pulsar **Optimizar cortes**, el motor compara el acomodo directo con búsquedas que agrupan piezas en franjas y prueban árboles de corte. En un árbol de corte, una pieza puede ampliar un bloque, iniciar otro bloque dentro de la franja, abrir una franja o pasar a otra plancha. El ancho de las franjas se puede ajustar durante la búsqueda y solo se fija al generar el plano. Se priorizan los resultados completos con menos planchas, respetando las fases, la veta, el disco y el refilado.

Este enfoque se contrastó con la [documentación de PackingSolver](https://fontanf.github.io/packingsolver/internals/rectangleguillotine.html), que describe la búsqueda en árboles y la generación de franjas antes de distribuirlas en planchas.

## Reducir planchas

En **Plano de corte**, selecciona un tablero del material que quieres reducir y pulsa **Reducir planchas**. Si el plano usa solo planchas enteras, la búsqueda también prueba distribuir todas las piezas entre planchas enteras y una media plancha. Usa la media plancha configurada para el material o sugiere la mitad del ancho y del precio. Cuando ya hay una media plancha, **Reducir planchas** busca reducir a planchas enteras. La búsqueda extensa puede tardar hasta unos 32 segundos. Solo aplica el resultado si coloca todas las piezas con la veta, los giros, el disco y el refilado configurados. Usa **Deshacer reacomodo** para volver a los formatos anteriores.

## Media plancha

En **Plano de corte**, elige un tablero y pulsa **Convertir a media plancha**. **Automático** prueba la mitad del largo y la mitad del ancho. Elige un formato viable según la veta, el giro, el disco y el refilado. Para usar una medida diferente, selecciona **Personalizado**. El precio sugerido es la mitad del tablero completo y se puede editar. Si las piezas de ese tablero no caben juntas, el programa busca redistribuir las piezas entre los tableros del mismo material. Puedes recuperar el plano anterior con **Deshacer reacomodo**.

Cada plan empieza con cortes paralelos de borde a borde que separan franjas. La segunda fase subdivide las franjas con cortes transversales. La tercera permite ajustes finales paralelos a los primeros cortes. Usa **Ver franjas iniciales** para consultar solo la primera fase. Los planos anteriores guardados en el navegador se deben volver a optimizar para aplicar estas reglas.

Marca **Mostrar sobrantes** para ver y añadir al PDF del plano las medidas de los retazos del tablero.

## Impresión

Puedes sacar la lista de materiales y piezas sola, con los planos o imprimir solo los planos. Si necesitas los pasos numerados, marca **Incluir orden de corte en PDF** en la sección **Orden de corte**.

## Datos del taller

La app guarda el catálogo y los proyectos en el navegador que estés usando. En **Mis proyectos** puedes abrir o eliminar trabajos guardados. Si pasas del HTML descargado a la versión web, usa **Guardar catálogo** y **Guardar copia** en la versión anterior para importar tus datos en la nueva. También puedes usar estas copias como respaldo.

## Apoya el proyecto

[Patrocinar a FooxIA en GitHub Sponsors](https://github.com/sponsors/FooxIA). Los aportes son voluntarios.

## Licencia y código fuente

Los talleres de carpintería, fabricación de muebles y corte de tableros pueden usar OptimizerFooxIA gratis para cotizar y preparar trabajos pagados. Pueden cobrar por sus trabajos y entregar a sus clientes los presupuestos, listas y planos que genere la app.

Vender o revender la aplicación, su código o versiones modificadas, o cobrar por descargarla, acceder a ella o usarla, requiere autorización escrita de FooxIA. La [licencia de uso gratuito](LICENSE) también permite compartir copias gratis bajo sus condiciones. Los [archivos fuente editables](OptimizerFooxIA-fuentes.zip) se pueden descargar por separado.
