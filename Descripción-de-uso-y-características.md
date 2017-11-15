# Introducción
En este documento se indican y describen las instrucciones para instalar un sensor, verificar su funcionamiento y rutinas
# Instalación
El sensor debe queda fijo en la muralla máximo a un metro de altura del suelo y cerca de un enchufe que permita energizar el dispositivo. Puede ser fijado con:
- Tornillos de 3 mm en caso de ser madera.
- Cinta doble contacto gruesa en caso de que no sea madera.
- Algún pegamento que se adhiera a la base acrílico del sensor y a la muralla.

Para energizar el sensor conecte la fuente a red eléctrica más cercana y el conector micro UBS en la parte inferior del sensor. Una luz azul estará parpedeando indicando que está a la espera de la conexión Wifi. 
# Configuración
Para que el sensor quede operativo se necesita que esté constantemente conectado a una red Wifi con acceso a internet, para lograr esto es necesario seguir los siguientes pasos:
1. Descargar la aplicación Particle del Google Play Store o del App Store.
2. Abrir la aplicación y crear una cuenta. En caso de tener cuenta, ingresar con el correo y la contraseña.
3. Seleccionar el símbolo + para agregar un Photon y seguir las instrucciones que aparecen en la aplicación.

Una vez terminada la configuración del sensor, este estará con REINICIOuna luz Cian parpadeando lo que indica que está conectado a la red Wifi y listo para comenzar a trabajar.

# Rutinas
Las rutinas más de mayor relevanacia para entender el funcionamiento del sensor son **Muestreo**, **Cálcula de Parámetros**, **Detección**, **Inhibición** y **Sincronización**. A continuación se hace una descripción de cada una de las rutinas.

## Muestreo
- Se toman muestras de la aceleración en los ejes (X,Y,Z) a 100 [Hz] con una sensibilidad de +-2[mg].
- Se utiliza una filtro pasa altos en 2 [Hz] para que las mediciones sean independientes de la orientación del sensor.

## Calculo de Parámetros
- Los parámeros se calculan con cada nueva muestra.
- Se analizan 200 datos, es decir, 2 (s) previos para determinar si un movimiento corresponde a un sismo.
- Con los 200 datos se calculan 4 parámetros: Cruces por Cero (ZC), Rango intercuartílico (RSL), Aceleración neta acumulada (CAV) y la Razón Promedio (RSL). Para más detalles revisar el documento de Cálculo de Parámetros.

## Detección
- Se puede establecer referencias variables o referencias fijas.
- Las referencias variables se calculan cada vez que se entra en la rutina de reinicio.
```c++
IQRref = max(300, (IQRmax - IQRmin) * Factor_IQR);
CAVref = max(500, (CAVmax - CAVmin) * Factor_CAV);
ZCref = float((ZCmax + ZCmin) / 2) - float((ZCmax - ZCmin) * Factor_ZC);
RSLref = max(155, (RSLmax - RSLmin) * Factor_RSL);
```
- Las referencias fijas se ajustan una sola vez al comienzo, en el código, y pueden ser cambiadas a través del Cloud.
```c++
IQRref = 500;
CAVref = 1000;
RSLref = 300;
ZCref = 22;
```
- Cuando los parámetros cumplen la condición según la referencia  se notifica como sismo al servidor.
```c++
if ((IQR > IQRref && CAV > CAVref)) 
```
- La información de sismo contiene los siguientes campos: un identificador, hora en formato unix, los milisegundos del tiempo, la aceleración neta máxima de los 2(s), id con el tipo de referencia que se uso, ZCref, IQRref, CAVref, parámetro ZC, parámetro IQR, parámetro CAV, latitud y longitud. Un ejemplo sería  
```c++
23002a000651353530373132;1510057616;572;7258;3;22;500;1000;213;688;1003;-33.026890;-71.562660
```
## Inhibición
Evisten 3 casos en donde sensor queda inhibido de enviar eventos de sismos al servidor:
1. Luego de enviar un evento queda inhibido por 1 (s) antes de poder enviar otro evento.
2. Cuando se detectan 5 eventos consecutivos dentro de una ventana de 15 (s) queda inhibido hasta la rutina de Reinicio
3. Cuando detectan 3 eventos consecutivos separados al menos por 3(s) entre ellos en una ventana de 60 (s) queda inhibido hasta la rutina de Reinicio.

## Reinicio
Para la estabilidad del sensor se ejecuta esta rutina cada **10 minutos**, esto se puede modificar a través del Cloud. En esta rutina se ejectuan:
- Calculo de las referencias en caso de que sean variables.
- Se restablece la conexión con el servidor Prosismic para asegurar el envío de eventos.

# Código de Luces
Se decriben los colores y formas de luz que indican en el estado que está el sensor.
### Luz inferior

* **Respirando Celeste**. Conectado al Cloud.
* **Azul intermitente cada 0.5(s)**. A la espera de la configuración Wifi.
* **Verde intermitente cada 0.5(s)**. Conectandose al Wifi.
* **Magenta intermiente**. Recibiendo un nuevo firmware.

### Luz del costado
* **Azul intermitente cada 1(s)**. Evento detectado. La luz dura 15 minutos.
* **Azul y Verde Intermitente cada 1(s)**. Inhibido hasta el Reinicio.
* **Verde intermiente rápidamente**. Ihibido por detección durante 1 segundo.
* **Azul y Verde Intermitente seguido de Luz roja**. En Reinicio calculando las referencias.
* **Rojo**. Se conectado con el servidor Prosismic.  



White pulse: Start-up (happens when the Photon is first powered on or when it's reset)
Flashing blue: Listening Mode, waiting for Wi-Fi credentials
Flashing green: Connecting to Wi-Fi network
Flashing cyan: Connecting to Particle Cloud. Connected to the network, but not necessarily the internet yet.
High-speed flashing cyan: Particle Cloud handshake
Breathing cyan: Connected to Particle Cloud
Flashing magenta: Receiving new firmware update over-the-air (OTA)
Breathing magenta Safe mode, connected to Particle Cloud but user firmware not running




# Monitoreo y Configuración
## En caso de error
# Consideraciones
# Por Implementar
# Palabras Finales
