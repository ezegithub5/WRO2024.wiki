**DOCUMENTACION WRO 2024 IITA FUTUROS INGENIEROS**

![image](https://github.com/user-attachments/assets/babecb9a-2286-4813-9143-d89fb3aac2ea)
![image](https://github.com/user-attachments/assets/7091bba0-6863-4573-8431-619401681e2b)

Integrantes del equipo : 
* Joaquin Sanchez
* Nicandro Sanchez
* Mateo Vargas
* Ezequiel Toconás

**Introduccion** : en esta wiki documentaremos toda la informacion de los comopoenetes , armado , herramientas , diagramas de conexion etc que requerimos para el armado del robot que competira en la instancia regional de la Provincia de Salta , siguiendo el orden de las reglas en la parte de la documentacion .

1-**_Gestion de movilidad_**.
Nosotros iniciamos el chasis buscando algun auto a control remoto que cumpla con los requisitos con respecto a la cantidad de motores que podiamos usar osea 1 motor que empuje las ruedas traseras de una forma paralela y al mismo tiempo y que en la parte delantera cuente con un servomotor que gire 180 grados que es el que en si marcara el recorrido del robot, tambien tomamos en cuenta el tamaño del auto y que tan alto podria llegar a ser.

El auto que usaremos sera un : LaTraxs Rally 4WD

![image](https://github.com/user-attachments/assets/0d946ab9-e03f-4b55-ab2b-f55cee630728)

Este auto sin el plastico de carroceria mide 15 centimetros de ancho y 30 centimetros de largo,
la siguiente imagen muestra como es el Traxxas sin la carroceria de plastico:


![image](https://github.com/user-attachments/assets/e8e35027-4a38-4b2f-9af9-7843c8824d88)

En la parte izquierda de la fot esta ubicado la parte del servomotor y en la derecha esta ubicado el motor que hace poner en movimiento a las ruedas que estaran fijas.

Hablando de partes especificas del Traxxas , contiene un motor electrico de tipo Brushed que generalmente funciona con un voltaje de 7.2V que es proporcionado por una bateria ya incluida en el traxxas , su tamaño es de 120 mm de longitud y 36mm de diametro

![image](https://github.com/user-attachments/assets/e35cb99e-d098-4113-9ffe-9dc26c07309d)

Como dijimos anteriormente tambien cuenta con un servomotor llamado LaTraxxas 4.8V Servo que su tamaño es de 20mm de ancho , 20 mm de alto y 30 mm de largo , su velocidad puede hacer que complete un angulo de 60 grados en 0,15 segundos , cuenta con un conector de tres cables , uno para la señal , otro para la positividad y el ultimo para la negatividad

![image](https://github.com/user-attachments/assets/40cef174-4e88-4659-80d8-235735700798)

Sobre la placa que utilizamos , usamos una **Rapsberry py 3** , una placa de las versiones de la popular serie de ordenadores de placa única desarrollada por la Fundación Raspberry Pi. Estos dispositivos son conocidos por su bajo costo y su versatilidad en aplicaciones educativas, de prototipado y de proyectos DIY (hazlo tú mismo). La Raspberry Pi 3, específicamente, ofrece una serie de características que la hacen atractiva para una amplia gama de usos. Aquí te detallo sus principales características:
* Funciona con una alimentacion de 5V por una entrada micro USB.
* Su  tamaño es de : 17 mm de alto , 85.3 mm de largo y 55.5 mm de ancho.
* Su corriente recomendable es de 2.5AM para asegurar que funcione de manera correcta y poder manejar perifericos conectados

Consta de:
* 4 pines USB
* 1 puerto HDMI
* Salida de Audio
* 40 pines GPIO
* Su sistema operativo es  Raspbian (ahora conocido como Raspberry Pi OS).
* Tambien consta de un pin CSI para conectar su camara que se puede usar para tomar videos de alta definicion , asi tomar fotografias.

Motivos de eleccion de la camara : 

1. Facil integracion con rapsberry pi
2. Bajo consumo tamalo compacto
3. alta resolucion

![image](https://github.com/user-attachments/assets/eeaa81e1-6ff2-47d8-8267-2022521ac5b2)

![image](https://github.com/user-attachments/assets/5c18ef12-2cde-478f-b819-364cc17ba84a)

**IMPLEMENTACION DE LA RAPSBERRY PY 3 en el robot :** 

Como vimos , el auto traxxas no tenemos mucho lugar donde implementar la rapsberry ni otros componentes por eso en la aplicacion Fusion 360 diseñamos una plataforma la cual esta ensamblada en el traxxas y en la cual podemos ajustar la rapsberry con tornillos a distintos orificios del soporte que fueron antes vistos con mucha exactitud y aqui esta el diseño 3D de la placa y en que parte del traxxas la ensamblamos.

![image](https://github.com/user-attachments/assets/96661e8d-a641-4e1b-aa31-cda31ba36919)

![image](https://github.com/user-attachments/assets/6564f105-179b-4391-8a32-a81a4d7750ac)

![image](https://github.com/user-attachments/assets/a4e39369-0ed5-45bd-a392-3a6bf45318ce)

Asi quedo el robot en una perspectiva real:

![image](https://github.com/user-attachments/assets/8a833256-3821-48f5-a7fd-e7d23f6076e6)

![image](https://github.com/user-attachments/assets/8e3a577c-16e0-471b-9bb9-c6688036abbf)



2**-_GESTION DE ENERGIA Y SENSORES_**:

Para la cobertura de alimentacion de la rapsberry pi 3 usamos usamos una bateria Floureon de 7.2 V que es recargable y su duracion nos brinda gran autonomia aproximadamente 2 horas. La característica más relevante es que suelen utilizar tecnología de polímero de litio (LiPo) o de iones de litio (Li-ion), conocidas por su alta densidad de energía y su capacidad de proporcionar una fuente de alimentación estable para dispositivos.

![image](https://github.com/user-attachments/assets/c50aa4e4-95a6-4ae8-b24d-4ff39df61614)

Esta bateria para no sobrecargar la rapsberry va conectada a un regulador de tension que convierte 5V a 3a de salida fija.

![image](https://github.com/user-attachments/assets/452d89c5-3b11-46bb-a1a8-af6c1e94bb10)

Para alimentar el traxxas , el auto ya traia sus baterias originales que es una batería LiPo (polímero de litio) de 7.4V con un conector de tipo Traxxas. La batería típica para este modelo es de 2 celdas (2S), y las capacidades comunes son de entre 3000mAh y 5000mAh, dependiendo de tus necesidades de duración y potencia.

![image](https://github.com/user-attachments/assets/35091e68-f5e7-4433-9e99-61bb6beaa726)

Los sensores que incorporamos son los HC04 que es un popular módulo de sensor de distancia basado en ultrasonido utilizado en una variedad de proyectos de electrónica y robótica. Este sensor mide la distancia a un objeto usando ondas ultrasónicas, lo que lo hace útil para aplicaciones como la detección de obstáculos, medición de distancia y navegación de robots.
Su rango de medicion minima es de 2 cm y su distancia maxima es de 4 metros . su angulo de medicion es de 15 grados.

Consta de 4 pines que son los siguientes:
* VCC: Alimentación (5V DC)
* Trig (Trigger): Pin de disparo, se utiliza para iniciar la medición enviando un pulso de al menos 10 microsegundos.
* Echo: Pin de salida, proporciona un pulso de duración proporcional al tiempo que tarda el eco en regresar.
* GND: Tierra (Ground)

Su consumo es tipicamente bajo alrededor de 15 a 20 mA durante su operacion , su tiempo de medicion suele ser de unos pocos milisegundos, dependiendo de la distancia medida.

Razones de eleccion : 
1. Asequible
2. Accesible
3. Facil de usar , mucho contenido disponible en internet

![image](https://github.com/user-attachments/assets/d02c63cb-ceef-4c75-b611-ea44a5d069d0)

**IMPLEMENTACION DEL MPU6050**:

El MPU6050 es una unidad de medicion inercial o IMU de 6 grados de libertad pues combina un acelerometro de 3 ejes y un giroscopio de 3 ejes. Este sensor es muy utilizado en navegacion, goniometrica, estabilizacion.

Interfaz de comunicacion: I2C
Voltaje de trabajo : 3.3v

Motivos de eleccion : 
1. Bajo consumo
2. Medicion precisa
3. Tamaño compacto
4. Asequible

![image](https://github.com/user-attachments/assets/c5e12386-e332-4b60-88c9-58656c0498f1)

3**_GESTION DE OBSTACULO_**

En esta parte de la documentacion explicremos el contexto de la estrategia y el funcionamiento que realizara el robot para superar los obstaculos  y lograr su objetivo

El robot se inicializa colocandolo de forma recta en el medio de la pista , al inicializarse el programa el robot avanza hasta detectar la pared que tiene en frente , luego con los sensores de ultrasonido de su costado define que pared esta mas lejos y supera el valor de 90 grados , en este caso la pared que supera este valor puede ser la izquierda o la derecha es decir que el robot girara para el lado que la pared supere este valor.

Finalmente se definen las vueltas teniendo en cuenta que el robot va contando los lados que detecta , en este caso son 12 , luego de la deteccion de los lados se concluye que tiene que realizar 3 vueltas en total para terminar con el robot quieto.

Lo que explicamos recien lo mostraremos con una diagramaciacion de flujo

<img width="162" alt="Gestion de movilidad (1)" src="https://github.com/user-attachments/assets/a8fb7b93-a5dc-44d0-b55e-48032d7cb487">

6**_ UTILIZACION DEL GIT HUB_**
En este caso decidimos hacer la documentacion directamente en git hub.

Link de documentacion : https://github.com/ezegithub5/WRO2024

Este link pueden compartirlo para que mas gente conozca de nuestro proyecto.


7-**_Factor de ingenieria_**

En este caso nosotros al adquirir ya un chasis armado no requerimos de un kit de construccion.

El auto traxxas lo compramos desde su pagina inicial : 

https://r.search.yahoo.com/_ylt=AwrFSYlTGcFmxcsefH2r9Qt.;_ylu=Y29sbwNiZjEEcG9zAzEEdnRpZAMEc2VjA3Ny/RV=2/RE=1723959764/RO=10/RU=https%3a%2f%2flatrax.com%2f/RK=2/RS=UpNFZERQ4R1_T_O03v6TYARqIbw-

Y para los accesorios, soportes y distintos mecanimos que incorporamos al robot usamos la Diseñacion 3D DE FUSION 360.

Link de pagina: https://r.search.yahoo.com/_ylt=AwrFdmwTHcFmRr4eXaGr9Qt.;_ylu=Y29sbwNiZjEEcG9zAzEEdnRpZAMEc2VjA3Ny/RV=2/RE=1723960724/RO=10/RU=https%3a%2f%2fwww.autodesk.com%2fproducts%2ffusion-360%2fpersonal/RK=2/RS=kXEQWS9Kcc9Gn6HPJb4knI4Vhdk-

Aun que no fue nada facil , fueron varios intentos de prueba y error , diseñar las piezas con su tamaño requerido ,hacer que todo encastre a la perfeccion y tomar medidas de alto ancho y largo de la mayoria de los componentes.



![image](https://github.com/user-attachments/assets/1865511a-b4f1-4634-8f41-858f06bfc173) 
![image](https://github.com/user-attachments/assets/7914e499-9522-449c-bd28-e5fea1f562fb)





































