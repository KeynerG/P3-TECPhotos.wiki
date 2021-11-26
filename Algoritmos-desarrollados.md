# [Huffman Comprensión](https://github.com/KeynerG/P3-TECPhotos/blob/main/src/HuffmanCoding/HuffmanCompression.h)

La compresión con el [algorimo de Huffman]() implementado está hecho para comprimir texto, este hace un checkeo del texto a comprimir y hace un conteo de carácteres para saber qué carácteres hay y cuáles son sus frecuencias, una vez hecho esto este algoritmo crea un arbol binario colocando a los carácteres menos utilizados en las hojas para que los códigos de los carácteres más usados sean más cortos. Una vez armnado el arbol este lo recorre y obtiene el código de cada carácter armando un diccionario de carácter y código. Una vez armado el diccionario procedemos a crear el código sustituyendo el carácter por su código, obteniendo así al final un solo binario con los códigos de los carácteres y un diccionario para poder leer este único código binario.

## [Compresión de imágenes]()

A la hora de comprimir una imagen tomamos la ruta de la misma y la cargamos en una [QImage](), esto para podeer accerder a los colores de cada pixel, hacemos un recorrido por la imagen y vamos guardando en una lista el valor de cada pixel hasta tener una lista con todos los pixeles de la imagen. Completada la lista procedemos a crear un string con todos los valores de los pixeles separados por una coma, una vez tenemos este único string con los datos lo enviamos al [algoritmo de compresión Huffman](). Una vez obtenemos el código binario y el diccionario procedemos a enviarle el código binario al [RAID 5]() y el diccionario lo guardamos en un archivo xml para poder hacer la descompresión de la imagen, ambos son enviados con el id de la imagen  a guardar para poder buscar fácilmente los archivos.

## [Descompresión de imágenes]()

Para este método necesitaremos un id asociado a la imagen que cargaremos desde [MongoDB](), con este id solicitamos al [RAID 5]() el código binario y leemos el xml con el diccionario. A la hora de la [descompresión con Huffman]() el algoritmo empieza a leer el código binario aadiendo elementos de uno en uno en un código temporal y evalúa si este código está en el diccionario, si no está en el diccionario sigue añadiendo elementos. Una vez encontrado un código este crea un string y coloca el carácter asociado al código temporal, después de esto se vacía el código temporal para seguir econtrando elementos y así hasta terminar eel código binario por completo. Al finalizar este proceso de descompreción obtendremos un string de números separados por coma, estos números son los valores de los pixeles por lo que le hacemos un split al string delimitándolo por comas y estos valores los añadimos a una [QImage]() y al fina mostramos la imagen solicitada en pantalla.

***

# [RAID 5](https://github.com/KeynerG/P3-TECPhotos/blob/main/src/RAID5/RAID.h)

## [Guardado de imágenes y partición de paridad]()

Para el guardado de las imágenes el programa recibe la imagen anteriormente comprimida por el algoritmo de Huffman, por lo que procede a [separar y guardar]() dicha imagen comprimida en tres particiones de un mismo tamaño, posteriormente se [genera la partición de paridad]() utilizando el método [XOR](), el resultado de este procedimiento se guarda del mismo modo que se hizo con las anteriores particiones. En este caso se utilizó el formato .txt para el guardado de las particiones (inclusive la partición de paridad).

En caso de ser necesario, este algoritmo es capaz de [regenerar una partición perdida](), esto en caso de que alguna de las particiones desaparezca o no fuese accesible o útil; dicha función, del mismo modo que a la hora de guardar la información, utiliza el algoritmo [XOR]() para restaurar la partición faltante, de esta forma todas las imágenes podrán contar con todas sus particiones en caso de ser requeridas.

***

# [MongoDB]()

## [Conexión con la base de datos]()

En el caso de la base de datos, es necesario destacar que esta se encuentra en línea utilizando Atlas (bases de datos en línea de MongoDB), por ende, tanto la [conexión]() como él [envió]() y [solicitud]() de información se llevan a cabo en la misma aplicación, sin necesidad de implementar una segunda aplicación que funja como base de datos.