# Recuperatorio JavaScript: Catálogo roto

## Modalidad

Tenés 2 horas para arreglar y extender un catálogo de plantas que funciona mal, y para documentar cómo lo hiciste. Se hace de forma individual.

Lo que se evalúa no es que el código funcione, sino que entiendas por qué fallaba y puedas demostrarlo.

El punto de partida es la carpeta `Recuperatorio` del repositorio de la materia. Es el catálogo con carrito que vimos en clase, con algunos errores.

## Parte 1: Depurar

El catálogo tiene 5 errores y ninguno aparece en rojo en la consola: la página carga, pero se comporta mal. Encontralos y corregilos.

Probá como lo haría un usuario:

- Cargá la página y mirá qué se muestra en el catálogo.
- Agregá plantas al carrito, la misma varias veces y también distintas.
- Quitá un ítem y vaciá el carrito.
- Recargá la página con el carrito lleno y con el carrito vacío.
- Abrí la página por primera vez en una ventana privada.

Cada corrección debe ser mínima: cambiá sólo las líneas que causan el error. Reescribir el archivo entero no cuenta como corrección.

## Parte 2: Extender

Agregá la funcionalidad que corresponde al último dígito de tu DNI. Hacé sólo esa.

| Último dígito | Funcionalidad |
| --- | --- |
| 0 o 1 | Descuento por cantidad: un ítem con 3 o más unidades tiene 10% de descuento en su subtotal, y el total del carrito lo refleja. |
| 2 o 3 | Filtro por precio máximo: un campo numérico que oculta las plantas más caras, sin volver a llamar a la API. |
| 4 o 5 | Tope de stock: no se pueden agregar más de 5 unidades de una misma planta; al intentarlo se avisa con el toast y la cantidad no cambia. |
| 6 o 7 | Orden del catálogo: un selector para ordenar por nombre o por precio; la elección se conserva al recargar la página. |
| 8 o 9 | Botones + y − en cada ítem del carrito; al llegar a 0 unidades, el ítem se quita. |

Respetá el estilo del código existente: funciones chicas, nombres en español y sin librerías nuevas.

## Parte 3: Bitácora

En un archivo `bitacora.md` respondé la siguiente consigna, con tus palabras.

Por cada uno de los 5 errores:

- **Síntoma:** qué viste que andaba mal y qué pasos seguiste para reproducirlo.
- **Causa:** en una o dos oraciones, por qué pasaba. Nombrá el concepto de la materia que está en juego.
- **Evidencia:** una captura de DevTools tomada antes de corregir (consola, pestaña Network, Application o un breakpoint) que muestre el problema.
- **Corrección:** las líneas que cambiaste.

Sobre la funcionalidad de la parte 2:

- Qué decisión de diseño tomaste y qué alternativa descartaste.
- Un caso que probaste a mano y su resultado.

## Entrega

Un único `.zip` con tu apellido como nombre, que contenga:

- La carpeta `Recuperatorio` con el código corregido y extendido.
- `bitacora.md` y una carpeta `capturas` con las imágenes.
