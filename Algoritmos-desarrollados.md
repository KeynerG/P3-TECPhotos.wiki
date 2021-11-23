# [Huffman Comprensión](https://github.com/KeynerG/P3-TECPhotos/blob/main/src/HuffmanCoding/HuffmanCompression.h)

## [Compresión de imágenes]()

## [Descompresión de imágenes]()

***

# [RAID 5](https://github.com/KeynerG/P3-TECPhotos/blob/main/src/RAID5/RAID.h)

## [Guardado de imágenes y partición de paridad]()
Para el guardado de las imagenes el programa recibe la imagen anteriormente comprimida por el algoritmo de Huffman, por lo que procede a [separar y guardar]() dicha imagen comprimida en tres particiones de un mismo tamano, posteriormente se [genera la particion de paridad]() utilizando el metodo XOR, el resultado de este procedimiento se guarda del mismo modo que se hizo con las anteriores particiones. En este caso se utilizo  el formato .txt para el guardado de las particiones (inclusive la paricion de paridad).