<img width="1494" height="1039" alt="image" src="https://github.com/user-attachments/assets/89e1cfe8-857f-4ea8-8abb-81a9f982bf75" /># 5azul-francesco-cannella
Pensamiento computacional 
pregunta 1
El patrón que yo vi es que la cantidad de arepas dependiendo de la cantidad para cantidad se va a multiplicar por cierto número y así sucesivamente.
Cuando aumenta la cantidad de arepas, disminuye el número que va a ser multiplicado. Aquí el ejemplo con la lista que puso el prof 
pregunta 2 
P=n(11-n)
pregunta 3
P=10(11-10)
P=(10)1
P=10 bs
pregunta 4
P=
n. 10
x100 = % de desconto
n- (ll-n)

refelixi
https://www.tinkercad.com/things/eoqZjDptuKu-incredible-kup-hango/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard&sharecode=qs5TLU41_e057dGEnJzimKzCBgzKqnBbZIODge3nvhY
<img width="1420" height="1157" alt="image" src="https://github.com/user-attachments/assets/784c4c9d-a618-42b9-a10e-9b0d56592b4d" />
<img width="1420" height="1157" alt="image" src="https://github.com/user-attachments/assets/6b0b6dcb-a934-4c5d-86dc-8dc799365dd8" />
actividad 22/11
1. Descomposición del problema en subproblemas:
 Llegada de estudiantes: Registrar la hora de llegada del alumno al centro de atención.  
 Registro de datos: Capturar el documento de identidad, el tipo de trámite solicitado y si presenta alguna condición de prioridad.  
 Gestión de prioridades: Clasificar al estudiante en la cola preferencial o en la cola regular según la urgencia y duración del trámite.  
 Atención en ventanilla: Llamar al siguiente estudiante disponible y procesar su solicitud.  
 Cierre: Finalizar la gestión, registrar la hora de salida y liberar la ventanilla para la siguiente persona.

2. Datos necesarios para representar a cada estudiante
Para que el algoritmo pueda gestionar correctamente a cada persona, definimos una estructura de datos (o registro) con los siguientes campos:  
 ⁠ID_Estudiante⁠ (Texto/Número): Identificación única del alumno.  
 ⁠Tipo_Tramite⁠ (Texto): Tipo de gestión (⁠Entrega⁠, ⁠Constancia⁠, ⁠Consulta⁠).  
 ⁠Es_Prioritario⁠ (Booleano): ⁠Verdadero⁠ si aplica algún caso prioritario (discapacidad, emergencia, etc.), ⁠Falso⁠ si no.  
 ⁠Tiempo_Estimado⁠ (Número): Duración en minutos aproximada de la atención según el trámite.  
 ⁠Hora_Llegada⁠ (Tiempo): Momento en que el estudiante ingresa al sistema.  
 ⁠Nivel_Prioridad⁠ (Número): Valor calculado para determinar el orden de atención.

3.  Llegada y registro:
Para cada
estudiante que llega Hacer
Leer ID_Estudiante, Tipo_Tramite, Es_Prioritario, Hora_Llegada
Según Tipo_Tramite Hacer
"Solicitud de
"Entrega de
constancia": Tiempo_Estimado
<- 2
documentos":
"Consulta general"':
Tiempo_Estimado <- 5
Tiempo_Estimado
<- 10
FinSegun
Si Es_Prioritario
== Verdadero Entonces
Insertar_Al_Final (ColaPrioritaria, Estudiante)
Sino
Insertar_Por_Tiempo_Menor(ColaGeneral, Estudiante)
FinSi
FinPara
// Atención y Cierre
Mientras ColaPrioritaria NO vacía O ColaGeneral NO vacía Hacer
Si ColaPrioritaria NO vacía Entonces
EstudianteActual <- Extraer_Primero(ColaPrioritaria)
Sino
EstudianteActual <- Extraer_Primero(ColaGeneral)
FinSi
Atender (EstudianteActual, EstudianteActual.Tiempo_Estimado)
Registrar_Cierre (EstudianteActual)
 

4. Criterio de prioridad utilizado y justificación:
Se utiliza un criterio mixto con prioridad preferencial absoluta y ordenamiento por tiempo de trámite más corto (Shortest Job First):  
 Casos prioritarios: Se atienden primero de forma obligatoria por excepción.  
 Cola general: Se da preferencia a los trámites que toman menos tiempo (como la entrega de constancias frente a consultas generales).  
Por qué: Al procesar primero las solicitudes más rápidas, la cantidad de personas esperando disminuye a mayor velocidad, lo que reduce de forma óptima el tiempo promedio de espera global de la fila sin dejar de atender a nadie.
 
Tarea #2

1. Representación de las paradas y distancias:
 Tramo 1: Colegio a Parada 1 (Distancia: 2 km / Estudiantes: 4)
 Tramo 2: Parada 1 a Parada 2 (Distancia: 3 km / Estudiantes: 6)
 Tramo 3: Parada 2 a Parada 3 (Distancia: 2.5 km / Estudiantes: 3)
 Tramo 4: Parada 3 a Parada 4 (Distancia: 4 km / Estudiantes: 5)
 Tramo 5: Parada 4 a Parada 5 (Distancia: 2 km / Estudiantes: 2)
 Tramo 6: Parada 5 a Parada 6 (Distancia: 3 km / Estudiantes: 4)
 Tramo Final: Parada 6 al Colegio (Distancia: 5 km)

2. Algoritmo paso a paso para construir la ruta:
1. Inicio: Partir desde el Colegio hacia la primera parada no visitada más cercana.  
2. Selección: Identificar la parada pendiente que presente la menor distancia desde la posición actual.  
3. Recogida: Ir a esa parada y recoger a los estudiantes.  
4. Registro: Marcar la parada como "Visitada".  
5. Repetición: Repetir los pasos 2 a 4 hasta completar las 6 paradas.  
6. Retorno: Volver al Colegio con todos los estudiantes recogidos.  

3. Ruta propuesta y aplicación del algoritmo:
 Ruta: Colegio -> Parada 1 -> Parada 2 -> Parada 3 -> Parada 4 -> Parada 5 -> Parada 6 -> Colegio.  
 Distancia total: 2 + 3 + 2.5 + 4 + 2 + 3 + 5 = 21.5 km.  
 Total de estudiantes recogidos: 4 + 6 + 3 + 5 + 2 + 4 = 24 estudiantes. 
 
4. Comparación con ruta alternativa y explicación:
 Ruta Propuesta (Secuencial por cercanía): Recorre 21.5 km visitando las 6 paradas de forma progresiva desde el punto de partida.  
 Ruta Alternativa (Inversa: Parada 6 a Parada 1): Obliga al autobús a realizar un primer trayecto largo de 5 km directo hasta la Parada 6 y luego regresar recorriendo las demás paradas.  
 Conclusión: La Ruta Propuesta es mejor bajo el criterio de menor distancia y tiempo en tránsito. Evita recorridos vacíos iniciales muy largos y garantiza que el promedio de tiempo acumulado que pasa cada estudiante dentro del autobús sea menor. 

Tarea #3

1. Descomposición del problema en subproblemas:
 Llegada de estudiantes: Registrar la hora de llegada del alumno al centro de atención.
 Registro de datos: Capturar el documento de identidad, el tipo de trámite solicitado y si presenta alguna condición de prioridad.
 Gestión de prioridades: Clasificar al estudiante en la cola preferencial o en la cola regular según la urgencia y duración del trámite.
 Atención en ventanilla: Llamar al siguiente estudiante disponible y procesar su solicitud.
 Cierre: Finalizar la gestión, registrar la hora de salida y liberar la ventanilla para la siguiente persona.
2. Datos necesarios para representar a cada estudiante:
 ⁠ID_Estudiante⁠ (Texto): Cédula o carnet de identificación.
 ⁠Tipo_Tramite⁠ (Texto): "Entrega de documentos", "Solicitud de constancia" o "Consulta general".
 ⁠Es_Prioritario⁠ (Booleano): Verdadero si aplica caso prioritario; Falso si no.
 ⁠Tiempo_Estimado⁠ (Entero): Duración en minutos según el tipo de trámite.
 ⁠Hora_Llegada⁠ (Hora): Hora exacta de ingreso a la fila.

Llegada y registro
Para cada
estudiante
que llega
Hacer
Leer ID_Estudiante, Tipo_Tramite, Es_Prioritario, Hora_Llegada
Según Tipo_Tramite Hacer
"Solicitud de
constancia": Tiempo_Estimado <- 2
"Entrega de documentos":
"Consulta general":
Tiempo_Estimado
<- 5
FinSegún
Tiempo_Estimado <- 10
Si Es_Prioritario == Verdadero
Entonces
Insertar_Al_Final (ColaPrioritaria, Estudiante)
Sino
Insertar_Por_Tiempo_Menor(ColaGeneral, Estudiante)
FinSi
FinPara
// Atención y
Mientras ColaPrioritaria NO vacía O ColaGeneral NO
vacía Hacer
Si ColaPrioritaria
NO vacía
Entonces
EstudianteActual <- Extraer_Primero(ColaPrioritaria)
Sino
EstudianteActual <- Extraer_Primero(ColaGeneral)
FinSi
Atender (EstudianteActual, EstudianteActual.Tiempo_Estimado)
Registrar_Cierre(EstudianteActual)
FinMientras

2. 1. Representación de las paradas y distancias:
 Tramo 1: Colegio a Parada 1 (Distancia: 2 km / Estudiantes: 4)
 Tramo 2: Parada 1 a Parada 2 (Distancia: 3 km / Estudiantes: 6)
 Tramo 3: Parada 2 a Parada 3 (Distancia: 2.5 km / Estudiantes: 3)
 Tramo 4: Parada 3 a Parada 4 (Distancia: 4 km / Estudiantes: 5)
 Tramo 5: Parada 4 a Parada 5 (Distancia: 2 km / Estudiantes: 2)
 Tramo 6: Parada 5 a Parada 6 (Distancia: 3 km / Estudiantes: 4)
 Tramo Final: Parada 6 al Colegio (Distancia: 5 km)
2. Algoritmo paso a paso para construir la ruta:
1. Inicio: Partir desde el Colegio hacia la primera parada no visitada más cercana.
2. Selección: Identificar la parada pendiente que presente la menor distancia desde la posición actual.
3. Recogida: Ir a esa parada y recoger a los estudiantes.
4. Registro: Marcar la parada como "Visitada".
5. Repetición: Repetir los pasos 2 a 4 hasta completar las 6 paradas.
6. Retorno: Volver al Colegio con todos los estudiantes recogidos.
3. Ruta propuesta y aplicación del algoritmo:
 Ruta: Colegio -> Parada 1 -> Parada 2 -> Parada 3 -> Parada 4 -> Parada 5 -> Parada 6 -> Colegio.
 Distancia total: 2 + 3 + 2.5 + 4 + 2 + 3 + 5 = 21.5 km.
 Total de estudiantes recogidos: 4 + 6 + 3 + 5 + 2 + 4 = 24 estudiantes.
4. Comparación con ruta alternativa y explicación:
 Ruta Propuesta (Secuencial por cercanía): Recorre 21.5 km visitando las 6 paradas de forma progresiva desde el punto de partida.
2.  Ruta Alternativa (Inversa: Parada 6 a Parada 1): Obliga al autobús a realizar un primer trayecto largo de 5 km directo hasta la Parada 6 y luego regresar recorriendo las demás paradas.
3.  Conclusión: La Ruta Propuesta es mejor bajo el criterio de menor distancia y tiempo en tránsito. Evita recorridos vacíos iniciales muy largos y garantiza que el promedio de tiempo acumulado que pasa cada estudiante dentro del autobús sea menor.

4. Tarea 

Inicio
Leer notal, nota2, nota3
// Validación para que las notas
Si (notal ›= 0 Y nota1
estén entre 0 y 100
<= 100) Y (nota2 ›= 0 Y nota2 <= 100) Y (nota3
>= 0 Y nota3 <= 100]
promedio = (notal + nota2 + nota3) / 3
Escribir "El promedio obtenido es: ", promedio
Si promedio ›= 60 Entonces
Escribir "Resultado: Aprueba"
Sino Si promedio ›= 50 Entonces
Escribir "Resultado: Debe ir a recuperación"
SiNo
Escribir "Resultado: No aprueba"
FinSi
SiNo
Escribir "Error: Una o más notas ingresadas no
son válidas (deben
estar entre 6 y 100,
FinSi

actividad 22/10

Los servomotores trabajan con un sistema de control de lazo cerrado. Para moverse, reciben una señal PWM (Modulación por Ancho de Pulsos) que suele ir a 50 Hz, es decir, un pulso cada 20 ms. El tiempo que dura ese pulso define hacia dónde gira el eje: por lo común, un pulso de 1 ms lo lleva a 0°, uno de 1.5 ms a 90° y uno de 2 ms a 180°. Por dentro, una pequeña placa electrónica revisa qué tan lejos está el eje usando un potenciómetro pegado a él, compara ese dato con la señal que llegó y mueve el motorcito de corriente continua a través de sus engranajes hasta dejarlo en el punto exacto.
Conexiones básicas (alimentación, tierra y señal)
La mayoría de los servos vienen con un cable de tres hilos:
Viñeta Alimentación (VCC): Suele ser rojo y va al polo positivo de la fuente (normalmente 5 V en los servos chicos).
Viñeta Tierra (GND): Viene en marrón, negro o café, y se conecta a la tierra general del circuito.
Viñeta Señal (PWM): Casi siempre es amarillo o naranja, y va a un pin digital del Arduino para mandarle las órdenes de giro.
Control desde el código de Arduino
Para manejar un servo con Arduino se usan pines digitales que generan señales PWM. Desde el programa se envían pulsos constantes que le dicen al circuito interno qué ángulo alcanzar. El Arduino se encarga de armar toda esa señal por debajo, así que tú solo tienes que indicar a qué grados quieres que vaya.
Cómo usar la librería Servo
Arduino ya trae incluida la librería Servo.h, lo que ahorra tener que programar los pulsos a mano:
1. Empiezas el código cargando la librería con #include <Servo.h>.
2. Creas un objeto servo, por ejemplo Servo miServo;.
3. Dentro de setup(), le dices en qué pin está conectado usando miServo.attach(pin);.
4. Ya en loop(), le pasas el ángulo que buscas con miServo.write(angulo);, moviéndose por lo general entre 0° y 180°.
Qué tener en cuenta con varios servos o servos potentes
Cuando conectas más de un servo o usas alguno de mayor fuerza, conviene no sacar su energía directo del Arduino. Al arrancar o cuando hacen fuerza, piden más corriente de golpe; eso puede exigir de más al regulador de la placa, bajar el voltaje y hacer que el Arduino se reinicie. Lo ideal es darles energía con una fuente externa aparte y unir las tierras (GND) de esa fuente y del Arduino para que ambos compartan la misma referencia.
Dos formas clásicas de moverlos
Viñeta Barrido (Sweep): Consiste en hacer que el eje vaya y vuelva solo entre 0° y 180° de forma continua, usando bucles que suman y restan grados con pequeñas pausas (delay) para que el giro se vea suave.
Viñeta Control con potenciómetro (Knob): Aquí lees la perilla de un potenciómetro por una entrada analógica (valores de 0 a 1023), conviertes ese rango a grados con map() y se lo mandas al servo para que el eje copie lo que giras con la mano.

<img width="1494" height="1039" alt="image" src="https://github.com/user-attachments/assets/7bdd9bad-5e97-4b22-8027-6e68a281579b" />

#include <Servo.h>
/ --- Declaración de objetos
Servo servol;
Servo servo2;
// --- Definición de pines
const int pinServol = 9;
const int pinServo2
• 10;
const int pinLedAmarillo
= 12;
const int pinPulsador • 2;
const int
pinSwitch = 4;
--- Variables de estado y tiempo ---int
estadoPulsador
= 0;
int
estadoSwitch
unsigned long tiempoAnterior
= 0;
const
Long intervalo = 1000;
bool
estadoled
= false;
/ Intervalo de parpadeo del LED (1 se
/ Variable para recordar si el pulsador ya fue procesado (evita el
bool
pulsadorPresionado false;
void setup()
// Inicialización de servomotores servol.attach (pinServo1);
servo2.attach (pinServo2);
// Configuración de pines
pinMode (pinPulsador, INPUT);
pinMode (pinSwitch,
INPUT):
pinMode (pinLedAmarillo, OUTPUT);
// Posiciones iniciales
servol.write(0);
servo2.write (0);
digitalwrite(pinLedAmarillo, LOW):
void 100p() {
CONDICIÓN 1: Servomotor
estadoPulsador =
1 activado mediante pulsador ---
digitalRead (pinPulsador);
if (estadoPulsador •= HIGH && pulsadorPresionado •= false) {
servol.write(90); // Gira delay (500);
/ Espera a que llegue
servol.write(0);
N Regresa a 0 grados
// Espera a que llegue
pulsadorPresionado = true; // Marca que ya se procesó
servo2.attach (pinServo2);
/ Configuración de pines
pinMode (pinPulsador,
pinMode (pinSwitch,
INPUT);
INPUT):
pinMode (pintedAmarillo, OUTPUT):
// Posiciones iniciales
servol.write(0);
servo2.write(0);
digitalwrite (pinLedAmarillo, LOW);
void loop() {
CONDICIÓN 1:
Servomotor
activado mediante pulsador
estadoPulsador
digitalRead (pinPulsador);
431
(estadoPulsador •• HIGH && pulsadorPresionado •• false) { servol.write(90); // Gira a 90 grados delay (500);
// Espera a que
// Regresa a 0 grados
delay (500);
/ Espera a que llegue
pulsadorPresionado =
true; |/ Marca que ya se procesó
N Reinicia
if
la bandera cuando se suelta el pulsador
(estadoPulsador == LOW)
pulsadorPresionado • false;
--- CONDICIÓN 2: Servomotor 2 controlado por el switch desliza
estadoSwitch
= digitalRead (pinSwitch);
if
(estadoSwitch == HIGH) {
servo2.write(135);
) else (
servo2.write(45);
// --- CONDICIÓN 3: Actuación independiente del LED Amarillo (Pir
unsigned long tiempoActual =
millis();
if (tiempoActual - tiempoAnterior >= intervalo) {
tiempoAnterior
= tiempoActual;
if (estadoled == false)|
digitalwrite(pinledAmarillo, HIGH); // Enciende el LED
estadoled = true;
} else (
digitalwrite(pinLedAmarillo, LOW);
estadoLed = false;

actividad 05/11

a) Cómo trabaja un servomotor
Un servomotor funciona mediante un sistema de control en lazo cerrado: evalúa su posición actual y hace ajustes hasta alcanzar el ángulo indicado. Por dentro, un servo de tipo hobby suele integrar cuatro piezas clave:
Viñeta Un motor de corriente continua (DC)
Viñeta Un conjunto de reductores o engranajes
Viñeta Un potenciómetro
Viñeta Una placa o circuito de control  
El motor DC tiene mucha velocidad pero poca fuerza de giro; al pasar por los engranajes, su rapidez baja a unos 60 RPM y gana torque. Acoplado al eje de salida, el potenciómetro genera una tensión eléctrica que refleja el ángulo real en ese momento. El circuito comparador contrasta ese voltaje con la señal recibida y, si nota una diferencia, acciona un puente H interno para girar el motor hacia un lado u otro hasta anular el error. En aplicaciones industriales, el potenciómetro se sustituye por un encoder de alta precisión.
Para comandarlo se emplea una secuencia de pulsos a 50 Hz (un pulso cada 20 ms), donde la duración de cada pulso define la posición:


<img width="1290" height="521" alt="image" src="https://github.com/user-attachments/assets/44336646-7226-4ea0-b402-3a08abde1044" />

Dependiendo del fabricante, este rango puede moverse entre 0.5 ms y 2.5 ms. Los modelos convencionales se limitan a unos 180° por topes mecánicos internos, mientras que los de 360° (giro continuo) no permiten fijar un ángulo concreto, sino regular la rapidez y el sentido de rotación.
b) Cableado esencial (energía, masa y señal)
Este tipo de actuador cuenta únicamente con tres conductores:
Viñeta Marrón: referencia a tierra (GND)
Viñeta Rojo (central): entrada de alimentación positiva (5 V)
Viñeta Amarillo o naranja: línea de señal de control, conectable a cualquier pin digital del Arduino  
Cuando se alimenta desde una fuente externa, es indispensable unir la tierra de esa fuente y del servo con la tierra del Arduino; sin esa referencia compartida, la señal no se lee bien.
La guía contrasta dos modelos habituales:
Viñeta SG90 (micro servo): pesa 9 g y opera entre 3.5 V y 6 V. Demanda cerca de 100–200 mA al desplazarse y puede llegar a unos 650 mA si se queda trabado.
Viñeta MG996R: incorpora piñones metálicos y entrega un torque elevado (alrededor de 10–13 kg·cm), trabajando entre 4.8 V y 7.2 V. Consume entre 500 y 900 mA en marcha y hasta 2.5 A al bloquearse, por lo que conviene no alimentarlo directamente desde el Arduino.  
c) Manejo por código en Arduino
En primer lugar, se explica cómo construir la señal de forma manual, sin recurrir a librerías: se mantiene el pin en HIGH durante el tiempo del pulso y en LOW el resto del ciclo de 20 ms. Si se busca llevarlo a ~90° con un pulso de 1450 µs, el pin permanece en alto 1450 µs y en bajo 18 550 µs (20 000 - 1450).
En pruebas prácticas, el autor obtuvo estas correspondencias reales

metas portafolio 

1.tener el git hub más organizado y todas las evaluaciones 
2.repasar lo visto en clase para mejorar la nota 
