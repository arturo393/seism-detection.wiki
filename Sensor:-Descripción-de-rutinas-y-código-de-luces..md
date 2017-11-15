# Introducción
En este documento se describen las instrucciones para instalar un sensor, las rutinas de funcionamiento y el código de luces que permiten verificar el funcionamiento del sensor.  

# Instalación
* La posición del sensor idealmente debe ser tal que el logo de Q-Up! se pueda leer de derecha a izquierda y con el conector en la parte inferior.
* El sensor debe quedar fijo en la muralla a una altura máxima de 1 [m] del suelo y cerca de un enchufe que permita energizar el dispositivo. 
* Para energizar el sensor conecte el transformador a la red eléctrica más cercana y el conector micro UBS en la parte inferior del sensor.
* El sensor quedará a la espera de la Configuración.

# Configuración
Para que el sensor quede operativo se necesita que esté constantemente conectado a una red Wifi con acceso a internet, para lograr esto es necesario seguir los siguientes pasos:
1. Descargar la aplicación **Particle** del Google Play Store o del App Store.
2. Abrir la aplicación y crear una cuenta. En caso de tener cuenta, ingresar con el correo y la contraseña.
3. Seleccionar el **símbolo +** para agregar un **Photon** y seguir las instrucciones que aparecen en la aplicación.

Si el sensor viene con el firmware de fábrica, este comenzará a funcionar de inmediato. De lo contrario, si el sensor está configurado en el Cloud, se cargará automáticamente la última versión del firmware que esté en el Cloud (ver documento Monitoreo y Configuración para más detalles.).
# Rutinas
Las rutinas más de mayor relevanacia para entender el funcionamiento del sensor son: **Muestreo**, **Cálculo de Parámetros**, **Detección**, **Inhibición** y **Reinicio**. A continuación se hace una descripción de cada una.

## Muestreo
- Se toman muestras de la aceleración en los ejes (X,Y,Z) a 100 [Hz] con una sensibilidad de +-2[mg].
- Se utiliza una filtro pasa altos en 2 [Hz] para que las mediciones sean independientes de la orientación del sensor.

## Cálculo de Parámetros
- Cada vez que se obtiene un nuevo dato los parámetros son calculados.
- Se analizan 200 datos, es decir 2 (s) previos, para determinar si un movimiento corresponde a un sismo.
- Con los 200 datos se calculan 4 parámetros: Cruces por Cero (ZC), Rango intercuartílico (IQR), Aceleración neta acumulada (CAV) y la Razón Promedio (RSL). Para el detalle de las fórmulas revisar el documento de Cálculo de Parámetros.

## Detección
Se puede establecer referencias variables o referencias fijas. Las referencias variables se calculan cada vez que se ejecuta la rutina Reinicio utilizando los datos de 10 (s) de mediciones y se calculan de la siguiente forma:
```c++
IQRref = max(300, (IQRmax - IQRmin) * Factor_IQR);
CAVref = max(500, (CAVmax - CAVmin) * Factor_CAV);
ZCref = float((ZCmax + ZCmin) / 2) - float((ZCmax - ZCmin) * Factor_ZC);
RSLref = max(155, (RSLmax - RSLmin) * Factor_RSL);
```
Las referencias fijas se ajustan una sola vez al comienzo, en el código, y pueden ser cambiadas a través del Cloud(ver el documento Monitoreo y Configuración para detalles). Actualemten se utilizan los siguientes valores.
```c++
IQRref = 500;
CAVref = 1000;
RSLref = 300;
ZCref = 22;
```
 Cuando los parámetros cumplen la condición según las referencias de la forma:
```c++
if ((IQR > IQRref && CAV > CAVref)) 
```
 se envía un evento al servidor el cual contiene los siguientes campos: 
* Un **identificador**.
* El **tiempo** en formato Unix.
* Los **milisegundos** del tiempo.
* La **aceleración neta máxima** de los 2(s).
* Un **identificador** con el **tipo de referencia** que se uso.
* La referencia ZC
* La referencia IQR
* La referencia CAV
* El parámetro ZC
* El parámetro IQR
* El parámetro CAV
* La georeferencia en latitud y longitud.

Un ejemplo sería  
```c++
23002a0006;1510057616;572;7258;3;22;500;1000;213;688;1003;-33.026890;-71.562660
```
## Inhibición
Existen **3 casos** en donde sensor queda inhibido de enviar eventos de detección al servidor:
1. Luego de enviar un evento queda inhibido por 1 (s) antes de poder enviar otro evento para evitar la saturación de la red y el servidor.
2. Cuando se detectan 5 eventos consecutivos dentro de una ventana de 15 (s) queda inhibido hasta la rutina de Reinicio para evitar eventos de manipulación del sensor.
3. Cuando detectan 3 eventos consecutivos separados al menos por 3 (s) entre ellos en una ventana de 60 (s) queda inhibido hasta la rutina de Reinicio para evitar eventos por sismos largos.

## Reinicio
Para la estabilidad del sensor se ejecuta esta rutina cada **10 minutos**, esto se puede modificar a través del Cloud (ver documento Monitoreo y Configuración). En esta rutina se ejecuta:
- Cálculo de las referencias en caso de ser variables.
- Se restablece la conexión con el servidor Prosismic para asegurar el envío de eventos.

# Código de Luces
El sensor posee 4 luces: 1 en la parte inferior de la tapa y 3 en el costado izquierdo. A continuación se describen los colores y formas de luz que indican el estado en que está el sensor.

### Inicio Correcto
La secuencia de luces de un inicio correcto, una vez Configurado el sensor, es:
1. Verde y Roja durante 2(s).
2. Azul durante 2(s).
3. Verde durante (2).
4. Azul parpadeo rápido.
5. Verde durante 2(s). 
6. Azul 1(s).
7. Verde 1(s).
8. Azul 1(s).
9. Rojo 1(s).
10. Las luces del costado se apagan.

### Luz inferior

* **Respirando Celeste**. Conectado al Cloud.
* **Azul intermitente cada 0.5(s)**. A la espera de la Configuración Wifi.
* **Verde intermitente cada 0.5(s)**. Conectandose al Wifi.
* **Magenta intermitente**. Recibiendo un nuevo firmware.

### Luz del costado
* **Azul intermitente cada 1(s)**. Evento detectado y la luz dura un período de 7 minutos.
* **Azul y Verde intercambiado cada 1(s)**. Inhibido hasta el Reinicio.
* **Verde intermitente rápidamente**. Inhibido por detección durante 1 segundo.
* **Azul y Verde intercabiado seguido de Luz roja**. En Reinicio calculando las referencias.
* **Rojo**. Desconectado del servidor Prosimic.
* **Rojo un parpadeo rápido**. Reconexión con el servidor Prosismic.