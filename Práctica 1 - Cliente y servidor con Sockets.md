Los ficheros correspondientes a esta primera sesión están en la carpeta llamada **practica1** del [repositorio](https://bitbucket.org/rcedazo/cyp/src/1008a466ccc1/2016-2017/?at=master). Se puede descargar todo el repositorio comprimido en un zip desde el botón “Downloads” (menú de
la izquierda) o clonarlo en tu Git.

# Objetivo

El objetivo de esta sesión práctica es utilizar la interfaz de Sockets para el desarrollo de
aplicaciones cliente/servidor.

La meta final de esta práctica es tener una Raspberry PI que haga de servidor y que se encargue de comunicarse con la placa y que atienda las peticiones de otro cliente (en nuestro caso otra Raspberry pero podría ser un PC) a través de Internet, en este caso de la Red de Área Local del laboratorio. Las peticiones del cliente serán del estilo: encender un led, consultar la temperatura, encender un interruptor, tomar una foto, etc. 

El esquema propuesto es el siguiente:

![esquema-propuesto.png](https://bitbucket.org/repo/AbBjrB/images/1822679525-esquema-propuesto.png)

Para conseguir tener este esquema, se plantea el siguiente ejercicio que debe desarrollar el alumno
durante la sesión.

# Ejemplo: Calculadora remota

En primer lugar, antes de plantear el ejercicio a desarrollar, se incluye un programa de ejemplo de una
aplicación cliente-servidor utilizando Sockets de tipo stream para que lo pruebe el alumno, tanto localmente en su IP 127.0.0.1 (localhost) como con otro alumno en la misma red (uno hace de cliente y otro de servidor).

También se propone al alumno la ejecución de ciertos mandatos muy comunes en cualquier sistema Linux, como es Raspbian, para visualizar las comunicaciones activas.

El programa servidor se encarga de recibir peticiones por parte de un cliente, el cual le envía
dos números enteros. El servidor calcula la suma de ambos y devuelve el resultado al cliente, tal y
como se representa en la siguiente figura.

![esquema-calculadora.png](https://bitbucket.org/repo/AbBjrB/images/2999981133-esquema-calculadora.png)

Para ejecutar el programa servidor y cliente se debe pasar como parámetro la IP y el puerto, por ejemplo:

```
#!python

python3 server.py 127.0.0.1 8000
```

El siguiente esquema muestra las llamadas al sistema que realizan ambos procesos:

![flujo.png](https://bitbucket.org/repo/AbBjrB/images/2917399970-flujo.png)

Se puede imprimir la información de todas las conexiones activas con
el mandato **netstat**:

```
#!command
netstat -an | more

```

Si se quiere filtrar por conexiones TCP hay que añadir la opción -t y para UDP la opción -u.

Nota: En Linux, puedes ejecutar desde la línea de comandos “man netstat” para obtener la información completa sobre el mandato netstat.

Por último, prueba con un compañero a que uno haga de servidor y otro de cliente. Averigua la IP de tu Raspberry con el mandato **ifconfig** y comprobad que ambos programas se comunican correctamente.

La librería utilizada en el código es **socket.py**, para más detalle se recomienda consultar la [documentación oficial](https://docs.python.org/3/library/socket.html).

# Ejercicio: Control remoto de la Raspberry mediante Sockets

Una vez entendido el funcionamiento de los Sockets, se pide (por parejas):

* Un alumno debe desarrollar el programa servidor y otro el cliente, de modo que el servidor reciba peticiones del
cliente para consultar la temperatura del sensor, encender un LED, leer el estado de los botones, o cualquier otra acción sobre la placa. 
* Los alumnos tendrán que definir un protocolo de comunicación para que cliente y servidor entienda los mensajes intercambiados. Por ejemplo, el cliente podría enviar "rt" al servidor si quiere leer la temperatura o "wb1" si quiere encender el botón 1.
* El programa servidor es el que debe realizar todas las comunicaciones con la Raspberry.