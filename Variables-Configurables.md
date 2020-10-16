
Las variables que pueden cambiar el comportamiento del sistema están definidas dentro de[ back/aleph/config.py](https://github.com/BigData95/Aleph_flask/blob/master/back/aleph/config.py " back/aleph/config.py")
A continuación se describen todas:


Variable | Función | Valor recomendado
------------ | ------------- | -------------
TIME | Tiempo en el que se intercambia cualquier mensaje entre nodos.No aplica a timers | 1
MAX_FAILURES | Cantidad de intentos que hace un buffer para la operación de almacenamiento(primera etapa) antes de regresar FAILURE | 3
NUM_COPIES | Cantidad de copias que hace un buffer al recibir un archivo por primera vez. La GUI solo muestra la traza de tres. | 3
PRIORIDAD_ALTA | Cantidad de elementos en la cola de prioridad alta del Qmanager, que se despachan antes de cambiar de política de servicio (prioridad) |  5
PRIORIDAD_MEDIA | Cantidad de elementos en la cola de prioridad media del Qmanager, que se despachan antes de cambiar de política de servicio (prioridad) | 3
PRIORIDAD_BAJA | Cantidad de elementos en la cola de prioridad baja del Qmanager, que se despachan antes de cambiar de política de servicio (prioridad) | 1
T1_DAEMONS | Cantidad de daemons tipo uno para cada nodo | 5
T1_TIMER_STATE | Cantidad de intentos que hace el daemon tipo uno para cualquier operación antes de regresar FAILURE | 3
T2_DAEMONS |Cantidad de daemons tipo dos para cada nodo | 5
T3_DAEMONS | Cantidad de daemons tipo tres para cada nodo | 1
BUFFERS |  Cantidad de  buffers para cada nodo | 5
CONFIRM_COPIES | Cantidad de copias confirmadas hacia el Proxy necesarias para regresar “SUCCESS” a el cliente | 1
NODO_CLIENTE | Id del nodo con el rol de cliente. Tiene que coincidir con la topología | 1
NODO_PROXY_LOWER | Los nodos con rol de proxy están definidos por un intervalo. ID del nodo de límite inferior de los nodos con rol “Proxy”. Tiene que coincidir con la topología | 2
NODO_PROXY_UPPER | Los nodos con rol de proxy están definidos por un intervalo. ID del nodo de límite superior de los nodos con rol “Proxy”. Tiene que coincidir con la topología | 4
NODO_SERVER_LOWER | Los nodos con rol de servidor de almacenamiento están definidos por un intervalo. ID del nodo de límite inferior para nodos de dicho rol | 5
NODO_SERVER_UPPER | Los nodos con rol de servidor de almacenamiento están definidos por un intervalo. ID del nodo de límite superior para nodos de dicho rol | 8
DAEMON_TIMER | Tiempo de expiración del temporizador programado por algún deamon tipo uno o dos | 4
UMA | Unidad máxima de almacenamiento | 5