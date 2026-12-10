# Interrupciones


**Índice**   
- [Interrupciones](#interrupciones)
  - [Introducción](#introducción)
  - [Interrupciones con un botón](#interrupciones-con-un-botón)
  - [Ejercicio propuesto: lectura de un encoder](#ejercicio-propuesto-lectura-de-un-encoder)

## Introducción

Las interrupciones son un mecanismo que permite al microcontrolador detectar y responder a determinados eventos sin necesidad de estar comprobando continuamente si se han producido.

Hasta ahora, en los ejemplos anteriores, hemos utilizado instrucciones dentro de `loop()` para ejecutar diferentes tareas. Por ejemplo, si queremos detectar cuándo se pulsa un botón, podríamos utilizar `digitalRead()` para consultar continuamente el estado del pin y actuar cuando detectemos un cambio.

Sin embargo, este método tiene una limitación: tenemos que comprobar el estado del botón continuamente. Si el programa realiza otras operaciones que requieren bastante tiempo, podríamos tardar en detectar una pulsación.

Aquí es donde entran en juego las interrupciones. Cuando se produce un evento configurado previamente, el microcontrolador interrumpe temporalmente la ejecución normal del programa y ejecuta una función específica, denominada ISR (Interrupt Service Routine) o rutina de servicio de interrupción. Una vez finalizada esta función, el programa continúa ejecutándose desde el punto en el que se había interrumpido.

Las interrupciones son especialmente útiles cuando necesitamos responder rápidamente a determinados eventos, por ejemplo:
- Pulsadores: detectar una pulsación sin tener que consultar continuamente el estado del botón.
- Sensores: detectar cambios de estado o eventos, como la activación de un sensor de proximidad.
- Encoders: contar los pulsos generados al girar un motor para conocer su posición o velocidad.
- Comunicaciones: detectar la llegada de datos a través de determinados periféricos. 
  
No obstante, hay que tener en cuenta que las funciones de interrupción deben ser lo más breves y sencillas posible. No es recomendable realizar operaciones complejas, utilizar `delay()` o realizar comunicaciones serie directamente desde ellas. Lo habitual es modificar una variable para indicar que se ha producido un evento y dejar que `loop()` se encargue de procesarlo. Si la acción requiere una respuesta inmediata, puede ejecutarse directamente dentro de la interrupción.

## Interrupciones con un botón
Vamos a utilizar un pulsador conectado al ESP32 para controlar el encendido y apagado de un LED mediante interrupciones. Cada vez que pulsemos el botón, se generará una interrupción que cambiará el estado del LED. Además, añadiremos un intervalo mínimo entre pulsaciones para evitar que los rebotes del botón provoquen múltiples cambios de estado.

El objetivo es realizar este control sin tener que comprobar continuamente el estado del pulsador dentro de `loop()`.


<details>
<summary>Ver código</summary>

```
#define pin_int 35
#define pin_LED 2

const int freq = 5000;           // 5 KHz
const int resolution = 8;        // 8 bits
bool interrupcion = false;
int brillo = 0;

//Tiempos para evitar rebotes
unsigned long t_actual = 0;
unsigned long t_interrupcion = 0;
int intervalo = 1000;

void IRAM_ATTR manejador_interrupcion()
{
  interrupcion = true;
}

void setup() {
  //Configurar puerto serie
  Serial.begin(115200);

  //Configurar interrupción
  pinMode(pin_int, INPUT);
  attachInterrupt(digitalPinToInterrupt(pin_int), manejador_interrupcion, RISING);

  //Configurar LED
  ledcAttach(pin_LED, freq, resolution);
}

void loop() {
  //manejo de la interrupción
  if(interrupcion)
  {
    t_actual = millis();
    interrupcion = false;

    if(t_actual - t_interrupcion >= intervalo){ // Añadimos este if para evitar rebotes
      Serial.println("Interrupción detectada");
      t_interrupcion = millis();
      

      if(brillo == 0){ // Encender
        brillo = 255;
      }
      else if(brillo == 255){ // Apagar
        brillo = 0;
      }

      ledcWrite(pin_LED, brillo);
    }
  }
}
```
</details>

&nbsp;

<details>
<summary>Ver esquema .json</summary>

```
{
  "version": 1,
  "author": "Anonymous maker",
  "editor": "wokwi",
  "parts": [
    { "type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {} },
    {
      "type": "wokwi-led",
      "id": "led1",
      "top": -13.2,
      "left": 128.6,
      "attrs": { "color": "red" }
    },
    {
      "type": "wokwi-resistor",
      "id": "r1",
      "top": 99.95,
      "left": 124.8,
      "rotate": 90,
      "attrs": { "value": "1000" }
    },
    {
      "type": "wokwi-pushbutton",
      "id": "btn1",
      "top": 121.4,
      "left": -105.6,
      "attrs": { "color": "green", "xray": "1" }
    }
  ],
  "connections": [
    [ "esp:TX", "$serialMonitor:RX", "", [] ],
    [ "esp:RX", "$serialMonitor:TX", "", [] ],
    [ "esp:GND.2", "led1:C", "black", [ "v0" ] ],
    [ "esp:2", "r1:2", "red", [ "h0" ] ],
    [ "r1:1", "led1:A", "green", [ "h0" ] ],
    [ "esp:5V", "btn1:2.r", "red", [ "h0" ] ],
    [ "btn1:1.l", "esp:35", "green", [ "v-57.6", "h110.21" ] ]
  ],
  "dependencies": {}
}
```
</details>

&nbsp;

Para utilizar interrupciones en el ESP32, primero debemos configurar el pin que queremos utilizar como entrada y después asociarlo a una función que se ejecutará automáticamente cuando se produzca el evento correspondiente.

Para ello utilizaremos la función `attachInterrupt()`, cuya estructura es la siguiente:
```
attachInterrupt(digitalPinToInterrupt(pin), funcion, modo);
```

El modo: determina qué cambio en la señal eléctrica provocará la interrupción. Los modos más habituales son:
- `RISING`: cuando la señal pasa de `LOW` a `HIGH`.
- `FALLING`: cuando la señal pasa de `HIGH` a `LOW`.
- `CHANGE`: cuando se produce cualquiera de los dos cambios anteriores.

```
void IRAM_ATTR funcion(){

}
```
IRAM_ATTR es un atributo específico del ESP32 que indica que la función de interrupción debe almacenarse en la memoria RAM interna (IRAM), permitiendo que pueda ejecutarse incluso cuando la memoria Flash no esté disponible temporalmente.

Cuando pulsamos un botón, sus contactos metálicos pueden producir pequeñas conexiones y desconexiones antes de estabilizarse. Este fenómeno se conoce como rebote (bouncing) y puede provocar que el microcontrolador detecte varias pulsaciones cuando realmente solo hemos pulsado una vez.

Para evitarlo, podemos implementar un sistema de debouncing que ignore las nuevas interrupciones durante un breve intervalo de tiempo después de detectar una pulsación. Por ello se ha hecho un debouncer sencillo, el cual tras la primera interrupción, ingnora las siguientes durante un segundo.

![ESP32_interrupcion_boton](/talleres/ESP32/gif/wokwi_esp32_boton_interrupcion.gif)

## Ejercicio propuesto: lectura de un encoder

Un encoder rotativo es un dispositivo que permite detectar el giro de un eje, así como determinar el sentido de giro y cuánto ha girado. En nuestro caso utilizaremos un encoder KY-040, que dispone de dos salidas digitales: CLK y DT.

Ambas salidas generan señales digitales que cambian de estado al girar el encoder. Estas señales están ligeramente desfasadas entre sí (desfase de 90°), lo que se conoce como cuadratura.

![Esquema_encoder](/talleres/ESP32/images/dibujo_encoder_A_B.jpg)
![Esquema_encoder](/talleres/ESP32/images/esquema_encoder_A_B.jpg)

La recomendación es configurar una interrupción para cada una de las señales (CLK y DT). Analizando el desfase entre ambas señales, podemos determinar el sentido de giro del encoder y, en función de este, incrementar o decrementar un contador.

Existen diferentes formas de detectar estos cambios. Una opción sencilla consiste en configurar una interrupción únicamente para el flanco `RISING` de una de las señales (por ejemplo, CLK) y consultar el estado de DT para determinar el sentido de giro. De esta manera, solo procesamos un cambio por cada ciclo de la señal.

Sin embargo, si configuramos las interrupciones con el modo `CHANGE` en ambas señales, detectaremos todos sus cambios de estado. Por cada ciclo completo de las señales obtendremos cuatro interrupciones (dos por cada señal), lo que permite aprovechar toda la resolución del encoder y detectar movimientos más pequeños. Esto resulta especialmente útil cuando necesitamos un control más preciso.

Para leer el estado de las señales se puede utilizar la función `digitalRead(pin)`

En nuestro caso, el simulador Wokwi genera varios cambios de estado incluso con un pequeño giro del encoder, por lo que no necesitamos aprovechar toda esa resolución. No obstante, utilizaremos esta segunda configuración porque nos permite aprender a trabajar con interrupciones en ambos canales y comprender mejor el funcionamiento de las señales en cuadratura.

<details>
<summary>Ver esquema .json</summary>

```
{
  "version": 1,
  "author": "Anonymous maker",
  "editor": "wokwi",
  "parts": [
    { "type": "board-esp32-devkit-c-v4", "id": "esp", "top": 48, "left": -14.36, "attrs": {} },
    { "type": "wokwi-ky-040", "id": "encoder1", "top": -7.9, "left": -212, "attrs": {} }
  ],
  "connections": [
    [ "esp:TX", "$serialMonitor:RX", "", [] ],
    [ "esp:RX", "$serialMonitor:TX", "", [] ],
    [ "esp:18", "encoder1:CLK", "gold", [ "h38.4", "v-153.6" ] ],
    [ "esp:19", "encoder1:DT", "blue", [ "h28.8", "v-134.5" ] ],
    [ "esp:GND.2", "encoder1:GND", "black", [ "v0" ] ],
    [ "esp:3V3", "encoder1:VCC", "red", [ "h0" ] ]
  ],
  "dependencies": {}
}
```

</details>

&nbsp;

![Funcionamiento_encoder](/talleres/ESP32/gif/wokwi_esp32_encoder_funcionamiento.gif)