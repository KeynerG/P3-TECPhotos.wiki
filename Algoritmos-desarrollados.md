# [Huffman Comprensión](https://github.com/KeynerG/P3-TECPhotos/blob/main/src/HuffmanCoding/HuffmanCompression.h)

## [Compresión de imágenes]()

## [Descompresión de imágenes]()

***

# [RAID 5](https://github.com/KeynerG/P3-TECPhotos/blob/main/src/RAID5/RAID.h)

## [Guardado de imágenes y partición de paridad]()

Para el guardado de las imágenes el programa recibe la imagen anteriormente comprimida por el algoritmo de Huffman, por lo que procede a [separar y guardar]() dicha imagen comprimida en tres particiones de un mismo tamaño, posteriormente se [genera la partición de paridad]() utilizando el método [XOR](), el resultado de este procedimiento se guarda del mismo modo que se hizo con las anteriores particiones. En este caso se utilizó el formato .txt para el guardado de las particiones (inclusive la partición de paridad).

En caso de ser necesario, este algoritmo es capaz de [regenerar una partición perdida](), esto en caso de que alguna de las particiones desaparezca o no fuese accesible o útil; dicha función, del mismo modo que a la hora de guardar la información, utiliza el algoritmo [XOR]() para restaurar la partición faltante, de esta forma todas las imágenes podrán contar con todas sus particiones en caso de ser requeridas.

***

# [MongoDB]()

## [Conexión con la base de datos]()

En el caso de la base de datos, es necesario destacar que esta se encuentra en línea utilizando Atlas (bases de datos en línea de MongoDB), por ende, tanto la [conexión]() como él [envió]() y [solicitud]() de información se llevan a cabo en la misma aplicación, sin necesidad de implementar una segunda aplicación que funja como base de datos.