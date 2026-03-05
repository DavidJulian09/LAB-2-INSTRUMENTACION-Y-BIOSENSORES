# LAB-2: ESTIMACIÓN DEL NIVEL DE ESTRÉS BASADO EN LA RESPUESTA GALVÁNICA CUTÁNEA (GSR)

## I. INTRODUCCIÓN

El estrés a pesar de ser una respuesta fisiológica de nuestro cuerpo, puede afectar en mayor o menor medida la calidad de vida de las personas de no controlarse y monitorearse, por ello, su monitoreo y gestión permite prevenir, comprender y contrarrestar los síntomas negativos causados por estrés. En este contexto, la respuesta galvánica de la piel (GSR) se presenta como una señal fisiológica de gran valor, pues comprende los fenómenéticos eléctricos de la piel, específicamente los cambios en su conductancia, dichos cambios son un indicador objetivo para estimar el estado de activación simpátco causado por el estrés de una persona.

Por lo anterior, el presente laboratorio busca integrar conocimientos de electrónica, fisiología, procesamiento digital de señales e instrumentación biomédica, con el fin medir y analisar los resultados de un pasiente al ser sometido a diferentes estados de estrés. Lo anterior se especifica en los siguientes objetivos [1]:

### Objetivo General: 

Proporcionar un sistema de medición continua de estrésbasado en respuesta galvánica cutánea (GSR).

### Objetivos específicos:
• Identificar las componentes estacionaria y transitoria de la GSR.
• Elaborar un dispositivo vestible que permita capturar de forma continua lasvariaciones de la GSR.
• Plantear hipótesis desde la fisiología humana sobre el rol de la GSR comoindicador de estrés.


## II. MARCO TEÓRICO

### a) Activación electrodérmica (EDA) y respuesta galvánica cutánea (GSR)

La actividad electrodérmica (EDA) es un fenómeno fisiológico que representa los cambios en las propiedades eléctricas de la piel, más en específicamente su conductancia; estos cambios a su vez son controlados por el sistema nervioso simpático.

Fisiológicamente lo anterior se funadamenta en que la piel, especialmente en las palmas de las manos y las plantas de los pies, contiene una alta densidad de glándulas sudoríparas, por tanto cuando el SNS se activa (estrés, excitación, esfuerzo mental o estímulos emocionales), libera acetilcolina, lo que provoca que estas glándulas se llenen de sudor; el sudor, a su vez, es una solución electrolítica que actúa como un conductor eléctrico, al llenarse los conductos sudoríparos, disminuye la resistencia de la piel y, por lo tanto, aumenta su conductancia. [2]

Respecto a la señal de conductancia cutánea (GSR) se compone de dos elementos principales:

1. Nivel de Conductancia Cutánea (SCL - Skin Conductance Level): es el componente tónico o basal, es decir, representa el nivel de coonductancia en ausencia de un estímulo, depende de factores como la hidratación de la piel, la temperatura ambiente y el estado fisiológico general de la persona.

2. Respuesta de Conductancia Cutánea (SCR - Skin Conductance Response): son los componentes fásicos o transitorios, es decir, son aumentos repentinos y rápidos en la conductancia que ocurren en respuesta a un estímulo específico como un sonido fuerte, estado de concentración o una respiración profunda.

Por tanto, el GSR es el mejor indicador de estrés, pues la activación del sistema simpático es involuntaria, no podemos controlarla y por lo tanto la señal GSR ofrece una ventana objetiva al estado de activación interna de una persona.

### b) Efectos de las corrientes directa y alterna en seres humanos (Norma IEC 60479)

La IEC 60479 es una norma internacional que describe los efectos de la corriente eléctrica al pasar por el cuerpo humano, su entendimiento es fundamental para el diseño de cualquier dispositivo biomédico que entre en contacto con la piel, ya que garantiza la seguridad del usuario. Esta norma establece los siguientes conceptos:

1. Umbral de percepción: es el valor mínimo de corriente que una persona puede sentir, para AC este límite es de 0.5mA, para DC el umbral es de 2mA.

2. Umbral de soltura: es el valor máximo de correinete al que una presona puede estar sometido, para AC este valor es de 10 mA y para DC es de 25 mA. Por encima de este valor, se producen tensiones musculares no deseables.

Teniendo en cuantea lo anterior, y que nuestro sistema es dado por un dispositivo que usa fuente DC (5V), el riesgo de de superar el umbral de soltura es menor, a pesar de eso se debe garantizar por medio de un circuito de acondicionamineto. [3]

### c) Cálculos garantización corriente no mayor a 1 mA

Con el objetivo de que no se supere un valor mayor al del umbral de soltura, se estableció la siguiente ecuación con el objetivo de acondicionarlo al futuro circuito a construir:

<img width="632" height="146" alt="image" src="https://github.com/user-attachments/assets/f0eec5f4-e92c-437e-8440-484f12acf81c" />

_(Ecuación 1. Cálculo corriente máxima suministrada al paciente)_

Donde VCC - VEE es el voltaje aplicado al circuito, VCC el de la fuente (5V) y VEE la tierra (GND), el valor de 68kΩ corresponde a una resistencia fija que limita la corriente; Rcuatánea es la resistencia variable de nuestra piel, que para el cálculo la asumimos como 0Ω, cosa que corresponde a un escenario donde la correinte es máxima, de este modo se garantiza la fiabilidad del sistema en el peor de los casos, pues la Rcutánea suele tener un valor cercano a los 10kΩ disminuyendo el valor de la corriente de la persona.
​
## III. METODOLOGÍA EXPERIMENTAL

Para dar inicio a la parte experimental y la captura de la señal GSR, se tuvo que definir cuatro pasos fundamentales, el tipo de electrodos seleccionados, la zona de captura del GSR, el montaje del circuito y, finalmente, la captura de la señal cruda (sin procesamiento digital) inalambricamente. 

### a) Selección de electrodos

En primer lugar los electrodos, al ser la interfaz que conecta el cuerpo y el circuito, y a los cuales se le inyecta la corriente de nuestro cuerpo para posteriormente mdir el voltaje resultante, se debieron escoger con sumo cuidado; para nuestro montaje se escogieron monedas de 50 pesos, cuyo material es acero recubierto de niquel, el níquel es un metal que no se oxida fácilmente con el sudor, lo cual es crucial para evitar reacciones electroquímicas que puedan generar ruido, agregando el acero es un buen conductor eléctrico, sin embargo posee menor conductancia que materiales como el aluminio, de hecho, en un principio se busco usar electrodos de dicho material, pero la incapacidad de soldar el aluminio con los cables conductores nos lo impidio. Agregando, su geometría es ideal, pues su diametro de 17mm provoca un área de contacto mínimo que garantiza un equilibrio entre buena relación señal/ruido sin ser incómoda en el área a ser ubicada. [4]

### b) Selección zona de captura GSR

En relación a la zona de captura (ubicación anatómica), se escogió las yemas de los dedos de la palma no dominante del paciente (para su comodidad), agregando, la densidad de glándulas sudoríparas ecrinas es máxima en palmas de manos y plantas de pies en comparación a otras partes del cuerpo como frente o antebrazos; adicionalmente, las glándulas de las manos están más cerca de la superficie con una mayor inervación, lo que también facilita la captura de las señales. Se consideraron otros sitios anatómicos como la palma de las manos o la frente, pero dificultaba el posicionamiento de los electrodos sobre estas zonas. Por último, los electrodos fueron sujetos a la yema por medio de velcros que garantizan la correcta sujeción entre ambos sin intervenir en la señal capturada. [5]

<img width="1201" height="1600" alt="image" src="https://github.com/user-attachments/assets/7d227d96-d667-4b72-ac18-9f117bd6971f" />

_(Fig 1. Ubicación electrodos)_

### c) Montaje circuito

Prosiguiendo se estableció el montaje del circuito, el cual cumple la función de un divisor de tesión resistivo-capacitivo para la medición de la resistencia cutánea, el sistema se alienta con 5V (tal como se planteó en los cáluculos del marco teórico); un electrodo colocado en el dedo índice se conecta a Vcc, mientras que el segundo electrodo (dedo corazón) establece el nodo de medida (Vout). Ahora bien, R1 limita la corriente a la que se es sometido el paciente, y el paralelo entre R1 y C1 forma un filtro paso bajo de primer orden cuya frecuencia de corte varía con la resistencia de la piel (Rpiel); dependiendo de el valor resultante de el Vout por el segundo electrodo, dependera el saber si el sujeto está en un estado de estres o no. A continuación se muestra el diagrama con su correspondiente ciruito:

<img width="540" height="341" alt="image" src="https://github.com/user-attachments/assets/f0284503-7873-44cf-a484-0c81a0020fe0" />

_(Fig 2. Diagrama circuito)_

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/33d0dd00-257b-4936-9791-59afe3190ad4" />

_(Fig 3. Circuito usado)_

### d) Captura de la señal fisiológica

Finalmente se realizó la conexión inalámbrica mediante UDP, que envia los datos desde la esp32 al computador y su sistema de adquisición de datos por medio de WiFi en tiempo real, y se demostró el correcto funcionamiento del circuito al mostrar una variación del voltaje tras una inspiración profunda, el por qué de este resultado se explicará a profundidad en la sección de análisis de resultados.

<img width="685" height="523" alt="image" src="https://github.com/user-attachments/assets/2d6577ef-d19e-4775-9717-9d8d51c010b7" />

_(Fig 4. Señal de salida sin procesar)_

## IV. ANÁLISIS DE RESULTADOS

## a) Análisis experimentntal

Conforme a la señal adquirida, se realizó su debido procesamiento mediante MATLAB, esto con el objetivo de analizarla de forma que se estableciera un umbral donde se determine en que momento está sujeto a estrés o no el paciente. Conforme a lo observado cuando el sujeto de prueba se encontraba en un estado de reposo y calma, el voltaje medido por el sistema rondaba un valor cercano a 1V, pero en el momento que se realizaba una inspiración súbita el nivel de voltaje alcanzaba valores que rondaban los 1.5V, por dicha razón se decidió establecer un "umbral" en el código de programción de 1.25V, en caso de que se superara dicho umbral el sistema inmediatamente mostraria un mensaje de alerta indicando un posible estado de estrés o alerta.

<img width="685" height="520" alt="image" src="https://github.com/user-attachments/assets/885c44f9-5bdb-42af-80e0-805ccae4eef1" />

_(Fig 5. Señal con indicador de alerta)_

Tal como se observa, el paciente poseía un voltaje medido cercano a 1V, y se observa que un aumento pronunciado de dicho voltaje, ese aumento corresponde a la inspiración realizada por el paciente que, al superar el umbral establecido, muestra una alerta indicando las señales anormales, también se observa que conforme el paciente exhala el voltaje vuelve a sus valores predeterminados. Todo lo anterior se tratará  a fondo en las siguientes secciones.

### b) ¿A qué se debe que una inspiración profunda incremente la magnitud de la respuesta galvánica cutánea (GSR)?

La inspiración profunda desencadena una respuesta de reflejo del sistema nervioso autónomo, específicamente del sistema nervioso simpático; durante una inspiración forzada, se produce un estiramiento de los pulmones y cambios en la presión intratorácica, lo que puede estimular mecanorreceptores pulmonares y quimiorreceptores (por variaciones en los niveles de CO₂ en sangre), esta activación simpática generalizada provoca la liberación de acetilcolina en las terminaciones nerviosas que inervan las glándulas sudoríparas, principalmente en palmas y plantas; adicionalmente este aumento en el volumen pulmonar provoca el fenómeno de la arritmia sinusal respiratoria, que asu vez activa el sistema simpático. 

Como consecuencia al fenómeno anterior, los conductos de estas glándulas se llenan de sudor, lo que disminuye la resistencia eléctrica de la piel y, por tanto, aumenta su conductancia, esto se refleja directamente en ese aummento de voltaje; este incremento transitorio en la conductancia se conoce como respuesta de conductancia cutánea (SCR) y es una manifestación de la actividad electrodérmica (EDA), el retorno lento al nivel basal refleja la reabsorción del sudor y la recuperación del equilibrio iónico. [6]

### c) Ventajas y desventajas de utilizar la GSR como indicador de estrés

Como principal ventaja, al ser una respuesta involuntaria controlada por el sistema nervioso simpático, la GSR proporciona una medida fisiológica directa del nivel de activación de forma objetiva, adicionalmente detecta cambios rápidos (segundos) ante estímulos emocionales o cognitivos, lo que la hace útil para monitorear respuestas al estrés. Adicionalmente, pesenta una facilidad de medición, los electrodos al ser superficiales y no invasivos, el acondicionamiento de la señal puede realizarse con circuitos electrónicos sencillos, esto relacionado la versatilidad de integración sobre el paciente, y la implementación de otras señales como frecuencia cardiaca o temperatura, permitiria el estudio del estrés a mayor detalle.

Por otro lado, sus principales desventajas radican en su inespecificidad, la GSR no distingue entre diferentes tipos de activación simpática; puede aumentar tanto por estrés negativo como por emociones positivas (excitación y alegría) o incluso por esfuerzo físico; por tanto, no es un marcador exclusivo de estrés. Otra desventaja a destacar es la variabilidad de cada individuo, pues la componente basal de la activación eléctrica de cada persona depende de multitud de factores, por lo que para cada paciente sería requerido una calibración en especial. Por último la señal depende de determinados factores externos que pueden dificultar la toma de la señal, como el nivel de hidratación de la piel, le temperatura y humedad del ambiente, entre otros. [7]

Como otro punto a destacar, la calibración personalizada al establecerse empíricamente dependiendo del paciente, implica un problema de aplicabilidad, pues el umbral no es generalizado, inclusive esta sujeto a errores a un solo paciente, pues puede presentar alteraciones en toma durante el día como los ya mencionados (hidratación piel, temperatura...), o como respuesta al ruido ambiente, aunque dicho ruido es sujeto a un filtro pasa bajos que impide este margen de error.

### d) Eficiencia de monitoreo ambulatorio

Primeramente, se evaluó su eficacia del sistema para monitoreo ambulatorio del estrés en entornos como oficinas, aulas o el propio hogar, el sistema demostró ser parcialmente eficaz para el monitoreo ambulatorio del estrés en entornos cotidianos, aunque con limitaciones importantes que deben considerarse para su aplicación. A pesar de su portabilidad y bajo costo, aún esta sujeto a error causado por movimientos del paciente, es decir, el paciente se vería limitado en sus actividades diarias al no poder usar una de sus manos con naturalidad. Además, tal como se planteó, la incapacidad del sistema de diferenciar un incremento del voltaje causado por estrés o por una excitación positiva, o incluso por cambios en el ambiente, limita la interpretación de los valores realmente deseados. [8]

### e) Alcance y limitaciones para detectar estrés neonatal en recién nacidos

Respecto a su alcance y limitaciones para la detección de estrés neonatal, el sistema presenta determinados desafios fisiológicos y técnicos; por ejemplo, al depender de la madurez del sistema nervioso simpático, que en los recién nacidos (especialmente en prematuros), el sistema nervioso autónomo aún está en desarrollo, por tanto las respuestas de conductancia cutánea son más lentas, de menor amplitud y menos consistentes que en adultos. Sin contar que la relación entre activación simpática y sudoración no se establece en las prieras semanas de los neonatos, esto dificulta la interpretación de la señal GSR.

Como una limitación técnica, los electrdod escogidos (17mmm) son de un gran tamaño en relación a un recien nacido, por lo que serian requeridos electrodos de menor tamaño para garantizar una buena toma de la señal; por últmo el sistema requerire un mejor sistema de sujeción, pues los recien nacidos se mueven involuntariamente, causando errores en la medida o, directamnete, el desprendimiento de los electrodos. [9]

## V. CONCLUSIONES

Finalmente, en la presente práctica se logró integrar conocimientos de electrónica, fisiología y procesamiento de señales, lo cual nos permitió capturar el estrés basado en GSR, que a su vez se logró identificar sus componentes tónica y fásica, y correlacionarla con estímulos controlados como la inspiración profunda. También se analizó la la eficacia del sistema en entornos cotidianos y su posible aplicación neonatal evidenció la importancia de considerar el contexto de uso y las limitaciones del sistema en el contexto biomédico.

En cuanto al GSR, su medición aunque sensible, no nos permite tener un enfoque específico en el nivel de estrés, por lo que para aislar esta variable, se podría complementar con otras mediciones, como por ejemplo las frecuencias cardiacas y respiratorias o inclusive, hacer uso de electroencefalografía; todo con el propósito de tener una lectura más clara y precisa del estrés como sujeto a medir. 

## VI. BIBLIOGRAFÍA

[1] A. Rosero, Estimación del nivel de estrés basada en la respuesta galvánica cutánea (GSR), Colombia, UMNG facultad de ingeniería biomédica, sep. 2025.

[2] W. Boucsein, Electrodermal Activity. Nueva York, NY, EE. UU.: Springer Science & Business Media, 2012. 

[3] International Electrotechnical Commission, *IEC 60479-1:2018 - Effects of current on human beings and livestock - Part 1: General aspects*. Ginebra, Suiza: IEC, 2018.

[4] W. Boucsein, Electrodermal Activity, 2ª ed. Nueva York, NY, EE. UU.: Springer, 2012.

[5] M. van Dooren, J. J. de Vries, y J. H. Janssen, "Emotional sweating across the body: Comparing 16 different skin conductance measurement locations," Physiology & Behavior, mayo 2012.

[6] P. D. Clouston, C. J. Lim, C.V de Faria, y J. W. Lance, "Sudomotor nerve conduction velocity and central processing time of the skin conductance response," Clinical Neurophysiology, nov. 2003. 

[7] W. Boucsein, Electrodermal Activity, 2ª ed. Nueva York, NY, EE. UU.: Springer, 2012.

[8] B. Cowley y J. Torniainen, "A short review and primer on electrodermal activity in human computer interaction applications," arXiv preprint, vol. 1608, no. 06986, 2016. 

[9] J. Hu, S. Modanloo, J. Squires, J. Harrold, y D. Harrison, "The validity of skin conductance for assessing acute pain in infants: A scoping review", *NIST COVID-19 Database*, 2020. 







