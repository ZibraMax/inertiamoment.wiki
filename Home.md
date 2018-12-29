# Bienvenido a la Wiki de Inertiamoment!

## Objetivo:

Encontrar las caracteristicas geometricas de poligonos por medio de sus coordenadas, en especial el segundo momento de area (inercia) con el objetivo de ser usados en calculos de deflexiones y esfuerzos.

## Funcionamiento:

### Inputs:
Se ingresan las coordendas de un poligono del que se quiere conocer las caracteristicas geometricas, la primera coordenada y la ultima coordenada deben ser la misma, ademas se debe seguir el siguiente formato:

Para un poligono de n vertices
Input: X1,Y1;X2,Y2;X3,Y3;...;Xn,Yn;X1,Y1
donde Xn,Yn es la coordenada X-esima y Y-esima de cada vertice.

Despues de ingresar un poligono la aplicacion debe permitir ingresar mas, y ser capaz de obtener las caracteristicas de la combinacion de poligonos.

Ademas, se debe seleccionar si el poligono pertenece a un hueco, por ejemplo, al querer hacer una seccion hueca se puede agregar una figura negativa que sustituya al hueco, de tal modo los calculos sigan correctos.

Adicionalmente el usuario puede seleccionar un color para la figura que se representara en el futuro, por defecto esta el color negro, para las figuras que tiene huecos, el color SIEMPRE es rojo.

### Outputs:
Los valores del area, centroide e inercia de el poligono en cuestion.

## Metodologia de calculos:

Se usan las formulas del libro Mechanical Symmetry de Joaquín Obregón Cobo.
[Click para ver las formulas y procedimientos de calculos usados](https://github.com/ZibraMax/inertiamoment/wiki/C%C3%A1lculos)

## Funcionalidades adicionales

### Espacio Grafico:
Se tiene un espacio grafico en el que se pueden evidenciar las figuras sobre las cuales se estan calculando, ademas, se tienen colores diferentes para cada figura que se muestran.

### Persistencia:
En la aplicacion se puede obtener un archivo en formato txt en el que se almacena la informacion del conjunto de figuras actuales, dicho archivo puede ser usado posteriormente para importar la figura, los valores de las caracteristicas geometricas siempre seran recalculados.