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

Una vez terminada la configuración del sensor, este estará con una luz Cian parpadeando lo que indica que está conectado a la red Wifi y listo para comenzar a trabajar.

# Rutinas
Las rutinas más de mayor relevanacia para entender el funcionamiento del sensor son **Muestreo**, **Cálcula de Parámetros**, **Detección**, **Inhibición** y **Sincronización**. A continuación se hace una descripción de cada una de las rutinas.
## Muestreo
- Se toman muestras de la aceleración en los ejes X-Y-Z a 100 [Hz] con una sensibilidad de +-2[mg].
- Se utiliza una filtro pasa altos en 2 [Hz] para que las mediciones sean independientes de la orientación del sensor.
## Calculo de Parámetros
- Se analizan 200 datos, es decir, 2 (s) previos para determinar si un movimiento corresponde a un sismo.
- Se calculan 4 parámetros: R
## Detección

## Inhibición

## Sincronización


# Código de Luces


# Monitoreo y Configuración
## En caso de error
# Consideraciones
# Por Implementar
# Palabras Finales
