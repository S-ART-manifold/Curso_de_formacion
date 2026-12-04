# Interpretación de Telemetría — Laboratorio B0.3 

## Eventos detectados por subsistema
* **Bateria**
    **Entre 360 y 450 segundos, se aprecia un tramo por debajo del umbral, llegando a un mínimo de 3.38V, y una media de 3.42V, estando por tanto por debajo de 3.5V. Esto implica un riesgo al sistema eléctrico debido a que los componentes podrían no recibir suficiente potencia para su funcionamiento, llevando a un posible reinicio del sistema. La naturaleza de las baterías hace que una descarga reduzca su vida útil, y una caída de voltaje haría eso precisamente. Estos fallos activarían los sistemas de protección del circuito**

* **Comunicación**
    **La potencia recibida cae por debajo de los -85 dBm, llegando a un mínimo de -93.7 dBm y una media de -91.4 dBm. Este evento tuvo una duración de 20 segundos, entre los 600 y los 620 segundos**

* **Térmico**
    **El umbral se supera entre los 734 y 775 segundos, alcanzando un máximo de 48.09 ºC y una temperatura media de 46.62 ºC. Es sostenido debido a la continuidad del intervalo en que este ocurre, probablemente debido a una acumulación de calor sin ningún tipo de disipación en ese intervalo.**

## Cambio de parámetros
**Al cambiar el umbral de 3.5V a 3.6V, el intervalo temporal permanece invariable. Esto indica que la caída de tensión se produce de la misma forma (lo que tiene sentido, dado que lo que hemos hecho ha sido subir el umbral, no bajarlo)**
**Al cambiar el umbral de -85 dBm a -90 dBm, el evento se acorta 14 segundos (de 600-620s a 600-606s). Como el mínimo es -93.7, esto significa que en ese intervalo tras los 600 segundos, la señal sigue bajando, entonces resulta evidente que, si ponemos el umbral más bajo, el evento sucederá en un intervalo menor, al estar más cerca del final de la bajada**

## Acción como operador
**El sistema eléctrico alimenta al resto, por tanto, se considera la acción de mayor prioridad. Para asegurar el funcionamiento, habría que prescindir temporalmente de las cargas secundarias que no supongan mayor problema al conjunto completo del CubeSat y mantener solo lo esencial y el mínimo para el funcionamiento del satélite**

    




