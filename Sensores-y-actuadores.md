agrego el link del documento para poder visualizar: https://docs.google.com/document/d/1SYODT8eZCptLI9aFFdpsb44glh1ijroVx0uAlN6jEW8/edit?usp=drive_link

Dejo asentado

 # SENSORES


## Sensores de temperatura y humedad (DHT11,DHT22, BME280)

* Sensores de calidad del aire (MQ-135)

* Sensores de luz (BH1750)

* Sensores de movimiento (PIR)



Los sensores de temperatura y humedad son fundamentales para monitorear las condiciones ambientales. Dos de los más utilizados en proyectos IoT son el DHT22 y el BME280.

### DHT22: Este sensor es conocido por su simplicidad y precisión. Mide la temperatura en un rango de -40 a 80°C con una precisión de ±0.5°C y la humedad en un rango de 0 a 100% con una precisión de ±2-5%. Es fácil de usar y se comunica con el microcontrolador a través de un protocolo de comunicación digital.

### BME280: Este sensor ofrece mediciones de alta precisión para temperatura, humedad y presión barométrica. La temperatura se mide en un rango de -40 a 85°C con una precisión de ±1°C, la humedad en un rango de 0 a 100% con una precisión de ±3%, y la presión en un rango de 300 a 1100 hPa con una precisión de ±1 hPa. Su versatilidad y precisión lo hacen ideal para aplicaciones avanzadas.

### Sensores de calidad del aire (MQ-135)

El MQ-135 es un sensor de calidad del aire que detecta una variedad de gases peligrosos, como amoníaco, óxidos de nitrógeno, alcohol, benceno, humo y CO2. Es útil para monitorear la contaminación del aire en interiores y exteriores. El sensor proporciona una salida analógica que varía en función de la concentración de los gases detectados, permitiendo al ESP32 procesar y analizar estos datos para mantener un entorno saludable.


### Sensores de luz (BH1750)

El BH1750 es un sensor de luz digital que mide la intensidad de la luz ambiental en lux. Es ideal para aplicaciones que requieren monitoreo de iluminación, como sistemas de iluminación inteligentes y dispositivos de monitoreo ambiental. El BH1750 se comunica con el ESP32 a través del protocolo I2C, proporcionando una salida digital precisa y fácil de integrar.

### Sensores de movimiento (PIR)

Los sensores de movimiento PIR (Passive Infrared) detectan la presencia de personas o animales basándose en los cambios en los niveles de radiación infrarroja. Son ampliamente utilizados en sistemas de seguridad, automatización del hogar y control de iluminación. Estos sensores son económicos, de bajo consumo y fáciles de implementar, ya que proporcionan una señal digital al ESP32 cuando se detecta movimiento.

## Actuadores

usaremos led para monitorizar la tensión de luminosidad a modo de prueba

Usaremos rele para controlar en qué momento se accionaran los dispositivos

