# Práctica col y row-cols

## Paso 1

añadi las clases `col-12 col-md-6 col-lg-4` en las 6 columnas

- en móvil sale 1 columna
- desde 768 px salen 2
- desde 992 px salen 3

he repetido las clases de breakpoint 6 veces

## Paso 2

puse `row-cols-1 row-cols-md-2 row-cols-lg-3` en la fila. En las columnas solo he dejado `col`

las clases de breakpoint se escriben una vez, se ve igual que el paso 1

## Paso 3

la primera versión he añadido `col-xl-3` en las 6 columnas,he cambiado 6 líneas

en la segunda versión he añadido `row-cols-xl-4` en la fila, cambié 1 línea

## Preguntas

1. ¿Cuántas veces has escrito clases de breakpoint en el paso 1 y en el paso 2?

en el paso 1 las he escrito 6 veces y en el paso 2 solo una vez en la fila

2. ¿Qué ventaja tiene row-cols si hay 30 elementos?

que no tengo que repetir las clases en los 30 elementos, solo las pongo en la fila y es más fácil cambiarlo

3. ¿Qué pasa si pongo col-12 en una columna?

esa columna ocupa todo el ancho de la fila y los otros elementos pasan debajo, porque `col-12` ocupa 12 de 12 partes

4. ¿Cuándo es mejor usar col-* en cada columna? Pon un ejemplo

cuando quiero que unas columnas tengan tamaños diferentes, por ej, una parte grande para el contenido y otra más pequeña para un menú lateral
