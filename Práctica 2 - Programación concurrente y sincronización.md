El objetivo de esta sesión práctica es utilizar los principales servicios para el desarrollo de aplicaciones multi-hilo mediante threads (procesos ligeros) y el uso de algún mecanismo de sincronización.

El objetivo final de esta práctica es desarrollar un servidor concurrente en la Raspberry PI que se comunique con la placa y que atienda las peticiones de varios clientes a través de Internet. Un hilo debe monitorizar los datos de todos los componentes de la placa cada X segundos (temperatura, estado de los LEDs, sensor de proximidad magnético, ...) y realizar acciones sobre ellos (por ejemplo, si la temperatura alcanza los 28 grados entonces que se enciendan los tres LEDs, ...).

El esquema propuesto es el siguiente:

![esquema-comunicaciones.png](https://bitbucket.org/repo/AbBjrB/images/4050407386-esquema-comunicaciones.png)

Un ejemplo de aplicación concurrente se encuentra en el repositorio de la [práctica 2](https://bitbucket.org/rcedazo/cyp/src/f749665f259cf5487f12f4ac7e90a54375fbfb22/2016-2017/practica2/?at=master).

Para conseguir tener este esquema final, se plantean unos pasos que debe desarrollar el alumno durante la sesión. 

# Ejercicio propuesto
El código necesario para comenzar este ejercicio es el realizado tras completar el ejercicio propuesto de la práctica 1.

Se pide: 

* Modificar el código de partida para que el servidor pueda atender a varios clientes concurrentemente, siguiendo el esquema mostrado en la siguiente figura:

![esquema-threads.png](https://bitbucket.org/repo/AbBjrB/images/3714321299-esquema-threads.png)

El acceso a la placa se debe realizar en exclusión mutua, por lo que tendrá que protegerla mediante secciones críticas.

* Añadir un hilo en el servidor que se encargue de monitorizar los datos de la placa cada 10 segundos. Esta monitorización consiste en imprimir por pantalla los datos. Además, este hilo debe realizar alguna acción automatizada que combine los componentes de la placa (por ejemplo, si se detecta que el sensor de proximidad magnético (podría simular una ventana) está cerrado y la temperatura es menor de 22 grados, se podría encender un LED (simulando la calefacción)), ...).

Nota: El código del cliente no debería ser necesario modificarlo.

Consulta la [documentación oficial de la librería threading de Python3](https://docs.python.org/3/library/threading.html).