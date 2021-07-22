# Pasos
# 1 Preparar el ambiente
Lo primero que debemos de hacer es encender nuestros nodos para que esten esperando cualquier nuevo documento que queramos enviarle.

![encender](https://user-images.githubusercontent.com/66376945/126594140-9674d9b6-e8aa-471d-9a5d-43b94e59a2d1.png)

Una vez encendidos los nodos tendremos habilitados los nodos para apagarlos, el bot&oacute;n enviar, que se encarga de enviar los archivos divididos para los distintos nodos, y el bot&oacute;n enviar a SA, el cual lo que realiza es de enviar el archivo comprimido con el algoritmo de huffman hacia el usuario con el libro solicitado.
![habilidatos](https://user-images.githubusercontent.com/66376945/126594417-fdbfbee4-ea82-4ca7-aa7b-f08db0e1419b.png)

Para el envio de los archivos y dividirlos se deber&aacute;n de seleccionar desde un Combobox y dar clic al bot&oacute;n enviar.
![buscar](https://user-images.githubusercontent.com/66376945/126594498-72e0cbb9-da6c-454a-9e37-ee4fec56053b.png)


# Del lado del SaSEARCH
 
* 2 Buscar libros

Tenemos la opcion de solicitar nuestro libro ingresando palabras claves relacionadas con el mismo, una vez que demos click al boton consultar se desplegaran los diferentes titulos de los libros almacenados en los RAID

![palabra clave](https://user-images.githubusercontent.com/66376945/126594455-6fc67bc2-d235-4563-980c-ee58a991e4ec.png)

* 3 Solicitar libro
Despu&eacute;s de obtener resultados por parte de la base de datos con los titulos o titulo de los libros, se desplegaran en un comboBox, para una navegaci&oacute;n m&acute;s amena con el usuario; una vez el usuario escoja el titulo deseado puede dar click al bot&oacute;n solicitar para pedirle al Controller Node la recuperaci&oacute;n de ese archivo en particular.


![solicitar](https://user-images.githubusercontent.com/66376945/126594475-411dccd8-a8f5-4860-b114-b48f41055864.png)

# Del lado del ControllerNode
 
* 4 Envio de libro

Cuando el usuario escoja su libro a recuperar, esperamos a que esta solicitud llegue al ControllerNode, damos click al bot&oacute;n  Enviar al SA, este mismo muestra en pantalla el nombre del archivo que se enviar&aacute; comprimido con el algorimo de huffman hacia el cliente. Cuando el nombre del Libro se muestre encima del bot&oacute;n de envio, significar&aacute; que el envio ha sido exitoso.

![recuperacion](https://user-images.githubusercontent.com/66376945/126594470-0085f9ef-4fba-4fe0-b313-7043f6095947.png)

# Del lado del SaSEARCH
 
* 5 Envio de libro

Una vez que se reciba el libro recuperado del COntrollerNode y los RAID, podremos darle click al bot&oacute;n abrir, lo que mostrar&aacute; el archivo solicitado previamente.

![abrir](https://user-images.githubusercontent.com/66376945/126594497-bd0adc77-577c-4389-8363-bc9d8f7d9ada.png)


