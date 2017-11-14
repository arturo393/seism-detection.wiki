# Proyecto de detección temprana de Sismos Versión 1
Este documento intenta explicar el funcionamiento general del código de detección de sismos utilizando el hardware y software. Este documento no prentede ser una versión final, solo es una documentación de los avances que se van logrando. A continuación una breve descripción del programa.

## Características del Algoritmo
Una breve descripción de las características generales del sensor.
1. Se georeferencia con la api de google que utiliza el wifi y la potencia de las antenas más cercanas.
2. Para estabilizar las mediciones tiene la opción de un filtro pasa altos en 
3. Para la detección de sismmos se calculan 4 parámetros.
4. Posibilidad de escoger tener referencias fijas o variables.

## Funciomnamiento
El algoritmo se puede organizar en una rutina de configuración inicial y en eventos.
### Configuración inicial 
Esta configuración ocurre al energizar el dispositivo y ocurre solo una vez.

1. **Wifi**.Al iniciar el programa verifica que el dispositivo tenga SSID y PASWORD de la red guardada. Si esta guardada se conecta y continúa, si no está guardada levanta un punto de acceso con nombre TestXXX (XXX = número del chip) y servidor web para la configuración del wifi. Para configurar se ingresa a la dirección 192.168.4.1 en donde se indican los pasos a seguir. Más detalles de como configurar en el documento de configuración.
2. **Hora y Fecha**. El programa se sincroniza con servidores [NTP](https://es.wikipedia.org/wiki/Network_Time_Protocol). La sincronización ocurre cada 1 hora.
3. **Georeferencia**. Se utiliza Google Maps GeoLocation API para obtener la posición del sensor.
4. **Acelerómetro**. Se ajustan los valores de sensado para el acelerómetro a una presición de +/-2g y a 400 hz output data rate.

## Evento-Muestro
El programa toma muestras en X-Y-Z del acelerómetro a 100[KHz]. Se almacenan 200 datos, es decir, una ventana de 2 segundos. Con estos 200 datos se calculan los valores ZICR.  
* Z de ZC, Zero-Crossing. Cuenta las veces que las muestras cruzan por cero.
* I de IQR, Interquarquile Range. 
* C de CAV, Cumulative Accelerator Vector. Es la suma acumulada del vector de aceleración.
* R de RSL, Razon Short Long. Es la razón del CAV entre el promedio de las 25 ultimas muestras con el promedio de todas las muestras del vector. 

Estos parámetros se calculan cada vez que llega una nueva muestra, es decir, cada 10[ms].

## Evento-Detección
Una vez calculado los parámetros estos son comparados con una referencia. Existen dos tipos de referencia, discutidas en [Programación parametros ZIC en tiempo real] (https://github.com/arturo393/seism-detection/issues/5). 
Se utilizan parámetros fijos:

     IQRref = 500; // [mg] integer
     CAVref = 1000; // [mg] integer
     RSLref = 300;  // 
     ZCref = 22;    // `  

O bien parámetros móviles:

    IQRref = max(300, (IQRmax - IQRmin) * Factor_IQR);
    CAVref = max(500, (CAVmax - CAVmin) * Factor_CAV);
    ZCref = float((ZCmax + ZCmin) / 2) - float((ZCmax - ZCmin) * Factor_ZC);
    RSLref = max(155, (RSLmax - RSLmin) * Factor_RSL);

## Evento-ihibición
El sitema tiene 2 situación donde inhibe el envío de datos al servidor.(1) El sensor deja de enviar dataos al servidor cuando detecta 5 eventos consecutivos dentro de una ventana de 15 (s), y cuando detecta 3 eventos consecutivos separados por 3(s) entre ellos en una ventana de 60 (s). El sensor queda inibido hasta el próximo próximo reinicio de variables.

## Evento-Reinicio
El sensor entra en este evento cada 10 minutos con el fin de asegurar el buen funcionamiento del sensor. Si al momento de entrar en Evento-Reinicio se encuentra en se encuentra en Evento-detección, el evento se retrasa otros 10 minutos. Se reinician las siguientes variables:
1. Variables de estados.
2. Contadores.
3. Referencias, en caso que de que sean variables.

#Funcionamiento
# Muestreo
Se toman muestras a 100[Hz].
Se utiliza un filtro pasa alto con frecuencia de corte en 2[Hz]. La libraría es [Filters](https://github.com/JonHub/Filters)


# Codigo de Luces
El código de luces consta de las siguientes estapas: **Inicio del sistema**, **Funcionamiento normal**, **Inhibición**, **Detección** y **Reajuste de Wifi**. El dispositivo cuenta con 3 luces frontales: Azul, Verde y Azul/Rojo (dependiendo del dispositivo). Como muestra la figura.

### Inicio de sistema
Al conectar el dispositivo a la energía se enciende la luz Azul/Rojo durante 3(s) para pasa a la estapa Reajuste de Wifi. Si no se pasa al Reajuste de Wifi. Luego se encienden las tres luces (Azul,Verde y Azul/Rojo) por cada una de las configuraciones del dispositivo y se apagan durante 0.5(s) entre cada configuración. Si todas las luces se quedan encendidas sin parpadeo quiere decir que el dispositivo se quedo estancado en una configuración y el sensor debe desconectarse de la energía. Son 3 configuraciones por lo tanto son 3 parpadeos de 0.5 (s). Finalmente se enciende la luz verde, la azul y la Azul/Roja consecutivamente y se termina el inicio del sistema pasando al Funcionamiento.

## Funcionamiento
Durante el funcionamiento la luz Azul/Rojo parpadea cada 1 (s) indicando que esta tomando muestras y conectado a la red Wifi. Esto sucede hasta la Detección.

## Detección 
Al detectar un sismo una la luz Azul parpadea durante el tiempo de inhibición entre muestra, en este caso es de 1(s), la luz de funcionamiento se apaga. Pasada la inhibición la luz verde parpaea cada 0.5(s) durante 7 minutos indicando que hubo detección y la luz Azul/Rojo vuelve a parpadear durante 1(s).

## Inhibición
Cuando el dispositivo ihnibe los avisos al servidor este enciende la luz Azul y Verde intercalado cada 0.5(s) y la luz Azul/Rojo se apaga.

## Reajuste de Wifi
Cuando se entre en este modo,la luz Azul/Roja queda encendida todo el tiempo y la luz Verde con la Azul se encienden y bajan su intensidad cada 1 (s) durante 5(s) hasta apagarse completamente. Finalmente se encienden todas las luces indicando que esta listo para configurar el Wifi. Luego de configurado el Wifi comienza el Inicio del sistema.


# Proyecto de detección temprana de Sismos Versión 2
La razón de crear una versión 2 es la de cambiar la arquitectura de software para el monitoreo,desarrollo y control de versiones de los sensores. La migración fue utilizar el Photon de Particle para aprovechar todas las características del Particle Cloud para desarrollar una solución más segura y robusta.

## Características
- Sicronización del tiempo con el Particle Cloud.
- Google Maps Api a través del Particle Cloud para obtener la Georeferencia.
- Paramétros de detección de sismos ZIRC.(El mismo de la versión 1).
- Código de luces LED para indicar estados del sensor.
- Cambio de parámetros ZIRC a través de Cloud.
- Cambio de paráemtros de tiempo de reinicio y estado del sensor a través del Cloud.
- Funciones de ihibición contra eventos indeseados.
- Lectura de parámetros ZIRC a través del Cloud.
- Actualizar el firmware a todos los dispositivos conectados a través del Cloud.
- Monitoreo del estado de cada sensor a través del Cloud.
- Filtro pasa altos en con frecuancia de corte en 2[hz] para quitar el offset de las mediciones.

## Funcionamiento
El código se puede clasificar en Configuración Inicial , Eventos.

En la configuraucón 

## Consideraciones
- Se demora 10 [ms] en enviar el dato debido a que tiene que calcular los parámetros y luego enviarlos. En calcular se demora 6[ms].
## Revisar
- Tiempo de POST al servidor.
- 100 muestras por segundo.
- Se demora 0.2 segundos en conectarse al servidor.


## Por Implementar
#Software
- ~Cambiar variables referencias a través del cloud~.
- ~Leer las variables del sensor a través del cloud~.
- ~Modificar el tiempo de reset y de online a través del cloud~.
- Limpiar código.
- Programar un softAP de prosismic.
- Documentación del código
- Mejorar los parámetros de detección variables y fijos.