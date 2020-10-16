Cada nodo cuenta con ciertos elementos internos necesarios para su funcionamiento. Cada elemento interno tiene su propia clase y  son instanciados cuando se crea cada nodo. La cantidad de cada elemento se define por[ variables globales.](https://github.com/BigData95/Aleph_flask/wiki/Variables-Configurables " variables globales.") Sin embargo, hay algunos que no son un elemento interno en si, solamente tiene la función de marcar un rol en un nodo, este es el caso de: Cliente y Proxy.
A continuación se listan todos los elementos internos:


-	**QManager(Administridor):** Controla la atención de las solicitudes de un servicio(Almacenamiento o recuperación). Para evitar que el sistema caiga en congestión por falta de recursos, cuenta con tres tipos de colas, diferenciadas por la prioridad que tienen: Alta, media , baja. La atención de las colas se define por medio de una política de servicio que dicta cuantas operaciones de cada prioridad se realizarán antes de pasar a la siguiente. Las operaciones encoladas son atendidas por algún daemon tipo 1 o 2, según esté definido. 
-	**Buffer:** Es la parte del sistema donde se almacena, recupera, borra y procesa la información o los derivados de esta (dispersos).
-	**T1Daemon (Daemon tipo 1):**  Recibe tareas que se confirman hasta que han concluido con éxito.
-	**T2Daemon (Daemon tipo 2):**  Recibe tareas e inmediatamente las confirma, pero nunca informa el momento en que se concluyen. 
-	**T3Daemon (Daemon tipo 3):**  Recibe tareas cuya acción es diferida o puede cancelarse. 
-	**Proxy:** Es la interfaz  del cliente de la aplicación,por lo que es el único elemento que tiene la capacidad de iniciar las solicitudes de almacenamiento y recuperación. Se encarga de almacenar los metadatos asociados a las operaciones que se llevan a cabo. 
-	**Cliente:** Realiza la petición de almacenamiento de un archivo. Tiene contacto con algun proxy aleatorio. Y al final recibe los resultados de la petición. 





