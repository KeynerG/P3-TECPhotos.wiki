## [Registro de álbumes del usuario]()
Se implementó un [QMap]() en la clase [DataManager](https://github.com/KeynerG/P3-TECPhotos/blob/main/src/Communication/DataManager.cpp) con el objetivo de almacenar, de un modo superficial y con mínima información, los álbumes que posee el usuario activo, de este modo, se facilita la identificación de las galerías que se deben mostrar gráficamente y el cargado de las imágenes pertenecientes a las diferentes galerías.

## [Creación del arbol binario para la compresión]()
Para el algoritmo de compresión utilizamos una estructura de [nodo]() con dos hijos, izquierdo y derecho, esta estructura de nodo nos permite armar un arbol binario de manera que podemos recorrerlo y establecer los códigos de los carácteres.

## [Diccionario de códigos y carácteres]()

Una vez se completa el arbol binario en el algoritmo de compresión utilizamos un [QMap]() para poder guardar keys y values siendo estos los carácteres y los códigos binarios respectivamente. Esta estructura nos permite acceder fácilmente a los carácteres y sus códigos correspondientes en una sola variable y nos ayuda a poder guardar los datos en un cml de manera sencilla.