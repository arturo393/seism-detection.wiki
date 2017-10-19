# Proyecto de detección temprana de Sismos

## Resumen

## Alcance

### Proyecto
### Dispositivo

## Programa
Las caraterísticas que tiene son:
1. Se sincroniza con Particle cloud
2. Se georeferencia con la api de google que utiliza el wifi y la potencia de las antenas más cercanas.
3. Para estabilizar las mediciones tiene la opción de un filtro pasa altos o un offset que se calcula cada x minunos.
4. Para la detección de sismmos se calculan 4 parámetros.
5. Posibilidad de escoger tener referencias fijas o variables.
 
El programa se puede organizar en una rutina de configuración inicial y en eventos.
### Configuración inicial 
Esta configuración ocurre al energizar el dispositivo y ocurre solo una vez.

1. **Wifi**.Al iniciar el programa verifica que el dispositivo tenga SSID y PASWORD de la red guardada. Si esta guardada se conecta y continúa, si no está guardada levanta un punto de acceso con nombre TestXXX (XXX = número del chip) y servidor web para la configuración del wifi. Para configurar se ingresa a la dirección 192.168.4.1 en donde se indican los pasos a seguir. Más detalles de como configurar en los **Casos de uso**
2. **Hora y Fecha**. El programa se sincroniza con servidores [NTP](https://es.wikipedia.org/wiki/Network_Time_Protocol). Se configura para que vuelva a sincronizarse cada 1 hora.
3. **Georeferencia**. Se utiliza Google Maps GeoLocation API a través de la librería [ESPWifiLocation](https://github.com/gmag11/ESPWifiLocation). 
4. **Acelerómetro**. Se ajustan los valores de sensado para el acelerómetro a una presición de +/-2g y a 400 output data rate.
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
# Parametros
# Restricciones

## Dispositivo
# Hardware
# Case
Los materiales que se utilizan para la construcción son:

# Costo
Un resumen de los materiales para un dispositivo y su costo unitario.
1. Acrílico Azul 3 mm. 14 x 7 cm corte y grabado.- $ 3.500 ( incluye material )
2. Acrílico traslucido amarillo 2 mm. 7 x 6 cm. app corte.- $ 2.000 ( incluye material)
3. Pernos de 3 mm x 15 mm, 4 unidades. Pernos de 3 mm x 8 mm, 2 unidades.- $100
4. Placa PBC 5 cm x 7 cm.- $400
5. Placa de desarrollo NODEMCU.- 8.990
6. Placa con acelerometro ADXL345.- $4.990
7. LED ultrabrillantes x 2.- 240
8. Cable USB.- $2.000
9. Cargador USB.- $2.000
10.- Total.- 33.940

Otros costos asociados en la construcción que hay que considerar que se utilizan para varios dispositivos.
1. Cloroformo y pincel para sellar el acrílico.- $2.500 .
2. Silicona para ajustar los pernos y conexiones.- $1.000
3. Cinta doble contacto para pegar el dispositivo(opcional).- $3.000
4. Soldadura.-
5.- Cables.- 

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