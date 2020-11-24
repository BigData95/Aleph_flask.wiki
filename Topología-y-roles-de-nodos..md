
El simulador de Aleph se puede dividir en dos partes importantes: 
1.	El simulador de eventos discretos que se encuentra en: [back/simulador](https://github.com/BigData95/Aleph_flask/tree/master/back/simuladorhttp:// "back/simulador")
2.	El algoritmo de Aleph que corre sobre el simulador, se encuentra en: [back/aleph](http://https://github.com/BigData95/Aleph_flask/tree/master/back/aleph "back/aleph")

El simulador de eventos discretos permite trabajar con distintas topologías de red, modificando el archivo topo.txt, encontrado dentro de [back/aleph/topo.txt](http://https://github.com/BigData95/Aleph_flask/blob/master/back/aleph/topo.txt "back/aleph/topo.txt")

Cada línea dentro del archivo representa un nodo de la topología, internamente tendrán el id segun el numero de linea donde se encuentren. Se escriben, separados por espacios,  los identificadores de los nodos vecinos en la línea del nodo correspondiente. 
Ejemplo de topología:
Un archivo "topo.txt" de la siguiente forma:

```
2 3
1 3
2 3
```
Genera la siguiente topología:

![ejem](https://i.ibb.co/NsHwkb2/topologia-ejemplo.png)

Dentro de Aleph un nodo puede tomar roles, estos son:
 - Cliente
 - Proxy
 - Nodo Almacenamiento

Típicamente Aleph tiene una configuración parecida a:

![topologia](https://i.ibb.co/6bSpT1Y/Topologia2.png)

Y esta es exactamente la configuración presentada en topo.txt
