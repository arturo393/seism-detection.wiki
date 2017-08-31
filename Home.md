# Proyecto de detección temprana de Sismos

## Resumen

## Alcance

### Proyecto
### Dispositivo

## Algoritmo Central
# Muestreo
# Parametros
# Restricciones

## Dispositivo
# Hardware
# Case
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