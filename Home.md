### Price Shoes
Tienda de venta de artículos por catálogo en México. Sus principales líneas de negocio son Calzado, Ropa y Accesorios. 

### Tienda
Tienda física donde se tienen los artículos organizados por catálogo y marca. Price Shoes cuenta con 17 tiendas en la república mexicana y al rededor de 80 tiendas comunidad que dependen de una tienda matriz.
Tiendas: _Vallejo, Iztapalapa, Ecatepec, Veracruz, León, Puebla, Tijuana, Guadalajara atemajac, Guadalajara centro, Centro, Aguascalientes, Toluca, Naucalpan, Arco norte_.

### Socio
Persona que se asocia a Price Shoes, obtiene una credencial en la compra de un catálogo y tiene precios preferenciales. Lo socios tienen a su vez clientes a los cuales vende con un margen de utilidad. Los socios ofrecen los catálogos a sus clientes para hacer sus pedidos. Los socios surten los pedidos en las tiendas, pagan el total de la mercancía que compran y entregan la mercancía a sus clientes. Los socios llevan el control del cobro de sus clientes.

### Cliente
Personas que compran a los socios, también pueden comprar en las tiendas a un precio normal.

### Catálogo
Catálgo físico donde se muestran los artículos, están oranizados por caballeros, muejeres y niños, marcas y colores.

### Artículo/Modelo
Artículos a la venta que se identifican por Marca-Modelo-Color-Corrida, por ejemplo: _Nike 8044 Blanco RT_.
Los artículos tienen un identificador id_art, si el artículo tiene varios colores, cada color tiene un identificador id_art. Algunas veces los artículos se nombran como _Modelos_

### Artículo sustituto
Artículo que se surte por un proveedor distinto al original, cuenta con su id_art y existe una relación a qué artículo sustituye. Las ventas se deben sumar para considerar la venta total del artículo, lo mismo se debe hacer con la existencia de cada artículo sustituto.

### Marca
Marca del artículo, existen **marcas de proveedor** por ejemplo: _Nike, Flexi, Puma_, etc. También hay **marcas propias** por ejemplo: _Vivi Shoes, Schatz, Tierra bendita,_ etc.
 
### Color
Color principal del artículo, en algunos casos los colores son combinados Azul-Amarillo, Rojo-Rosa.

### Talla
Talla del artículo, puede ser numérica como talla _22_, talla _23_, o alfabética como _Chica_, _Mediana_, _Grande_ o _unitalla_.

### Corrida
Agrupación de tallas, por ejemplo corrida RT que agrupa las tallas 22 a la 30

### Segmentación
La segmentación se compone de 4 niveles de agrupación de artículos:
* División: Por ejemplo _Calzado_
  * Sección: Por ejemplo _Botas_
    * Categoría: Por ejemplo _Dama_
      * Subcategoría: Por ejemplo _Vestir_

### Demanda
Pronóstico de venta por tienda-artículo-semana

### Sugerido
Promedio de venta diario de días anteriores. Por ejemplo:
Sugerido de 7 días: promedio de venta de los últimos 7 días.
Sugerido de 14 días: promedio de venta de los últimos 14 días.
El sugerido puede ser a nivel tienda-artículo o (todas las tiendas)-artículo

### Curva de venta
Participación de venta de cada talla. Por ejemplo

Talla      Venta      Curva 

talla 22    100		 8% 

talla 23    120		10% 

talla 24    130		11% 

talla 25    155		13% 

talla 26    165		14% 

talla 27    160		13% 

talla 28    150		12% 

talla 29    140		12% 

talla 30     90		 7% 

**Total       120        100%**

### Curva de existencia
Porcentaje de participación de las tallas con base a su existencia.

### Existencia
Cantidad de pares o piezas que hay en las tiendas

### Negado
Cantidad 0 de existencia

### Venta bruta
Pares/piezas vendidas del tienda-artículo-talla en el día.

### Devolución de socio
Pares/piezas devueltas del tienda-artículo-talla en el día.

### Venta neta
Pares/piezas vendidas - Pares/piezas devueltas, el resultado puede ser negativo cuando las devoluciones son mayores a las ventas del día.

### Dataset de ventas
El dataset de ventas contiene las ventas en unidades que se tiene por cada día en una Tienda-Artículo-Talla, la estructura es
* **Tienda** por ejemplo 4
* **Id** id del artículo por ejemplo 1560
* **Talla inicial** por ejemplo 25
* **Talla final** por ejemplo 32
* **Talla** por ejemplo 25
* **Fecha** por ejemplo 01/03/2019 00:00:00 El formato es dd/mm/aaaa
* **Existencia** Existencia en inventario por ejemplo 16
* **Venta** Venta en piezas por ejemplo 0

### Dataset de Segmentación
* **ULT_SUST_DEF** id del artículo por ejemplo 10126
* **TALLA_INI_MIN** talla inicial por ejemplo 25
* **TALLA_FIN_MAX** talla final por ejemplo 30
* **MAR_CVE_N** clave de la marca por ejemplo 64
* **MARCA** nombre de la marca por ejemplo CONVERSE
* **MODELO** clave del modelo del artículo por ejemplo 9697
* **COL_CVE_N** clave del color por ejemplo 559
* **COLOR** nombre del color por ejemplo MNO
* **CORRIDAS** clave de las corridas por ejemplo Y1
* **DIV_CVE_N** clave de la división por ejemplo 1
* **DIVISION** nombre de la división por ejemplo CALZADO
* **SEC_CVE_N** clave de la sección por ejemplo 3
* **SECCION** nombre de la sección por ejemplo CABALLERO
* **SBC_CVE_N** clave de la subcategoría por ejemplo 66
* **SUBCATEGORIA** nombre de la subcategoría por ejemplo CHOCLO
* **CAT_CVE_N** clave de la categoría por ejemplo 78
* **CATEGORIA** nombre de la categoría por ejemplo TENIS CASUAL URBANO
* **FPLG_CVE_N** clave de la familia por ejemplo 0
* **FAMILIA** nombre de la familia