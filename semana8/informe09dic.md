# INFORME DEL 09 DE DICIEMBRE DEL 2026
Steven Fernando Morocho Barbecho

Instituto Superior Tecnologico Sudamericano

Cuenca 09 del 2026
## Informe: Grupo 1  Tipos de ataque a la red

---

## Resumen

En este informe explicamos de forma clara y sencilla los principales tipos de ataques que pueden sufrir las redes informáticas. Clasificamos las amenazas en cinco grupos reconocimiento, acceso, denegación de servicio, malware e ingeniería social detallando cómo funciona cada uno, un ejemplo real, cómo se detecta y cómo podemos prevenirlo. También respondemos las preguntas del taller e incluimos un cuadro resumen y el caso real de WannaCry (2017) para apoyar nuestra exposición[cite: 1, 2].

---

## Introducción

Hoy en día casi todo funciona conectado a una red, desde las computadoras de una oficina hasta nuestros celulares. Sin embargo, esa misma conexión abre la puerta a distintos ataques si no se configuran bien las defensas. Para quienes estudiamos redes y seguridad informática, entender cómo piensan y actúan los atacantes es clave para saber cómo proteger los equipos. Este informe desarrolla todos los puntos pedidos para el **Grupo 1 (Tipos de ataque a la red)** con explicaciones directas y fáciles de entender[cite: 1, 2].

---

## Metodología

Para realizar este trabajo aplicamos una metodología descriptiva y práctica enfocada en el aprendizaje estudiantil:

* Revisamos la guía del Grupo 1 para asegurarnos de cubrir todos los temas, subtemas y preguntas solicitadas
* Organizamos cada tipo de ataque con la misma estructura (cómo funciona, ejemplo real, detección y prevención) para que sea fácil de leer y estudiar
* Redactamos respuestas claras y puntuales a las preguntas de control sobre *malware*, escaneo de puertos y seguridad en *switches*
* Preparamos una tabla comparativa y el resumen del caso WannaCry (2017) para facilitar la exposición en clase[cite: 1, 2]

---

## Procedimiento

El trabajo se desarrolló paso a paso de la siguiente manera:

1. Leímos la consigna del Grupo 1 e identificamos los cinco tipos de ataque, sus detalles específicos, las preguntas y la idea para la exposición
2. Buscamos y ordenamos los conceptos clave de cada amenaza (escaneo de puertos y equipos, fuerza bruta y diccionario, hombre en el medio, suplantación ARP y DHCP, DoS/DDoS, *botnets*, virus, gusanos, troyanos, *ransomware* y *phishing*)
3. Redactamos la explicación de cada ataque usando un lenguaje claro, agregando siempre su funcionamiento, un ejemplo real, su forma de detección y su prevención
4. Contestamos las tres preguntas del trabajo diferenciando bien cada concepto
5. Construimos el cuadro «ataque → cómo funciona → defensa» y resumimos el caso real de WannaCry (2017)
6. Ordenamos el documento en las secciones solicitadas (resumen, introducción, metodología, procedimiento, materiales, resultados y conclusiones) y verificamos que quedara listo en formato Markdown[cite: 1, 2]

---

## Materiales

Para elaborar este informe utilizamos los siguientes recursos:

* Guía de trabajo del **Grupo 1: Tipos de ataque a la red**
* Apuntes y conceptos básicos de redes y ciberseguridad (protocolos TCP/IP, ARP, DHCP, SMB, *firewalls*, IDS, antivirus, *port security* y *DHCP snooping*)
* Referencias de herramientas usadas en redes y seguridad (escáneres como *Nmap*, sistemas de monitoreo y copias de seguridad)
* Información documentada sobre el ataque mundial del *ransomware* WannaCry ocurrido en mayo de 2017[cite: 1, 2]

---

![alt text](image-1.png)
## Resultados

### 1. ¿Cómo se clasifican los ataques a la red?

Los ataques a la red se dividen en cinco grandes grupos según lo que busca hacer el atacante:

* **Reconocimiento:** es la etapa previa de "espionaje" o exploración para ver qué equipos están conectados y qué puertos tienen abiertos antes de lanzar un ataque
* **Acceso:** son los intentos para entrar a un sistema sin permiso o meterse en medio de las comunicaciones para robar información
* **Denegación de servicio (DoS y DDoS):** buscan tumbar un servidor, página web o servicio saturándolo de peticiones hasta que colapsa
* **Malware:** son programas maliciosos creados para infectar computadoras, propagarse, robar datos o secuestrar archivos
* **Ingeniería social:** en lugar de atacar directamente a una máquina, engañan a las personas para que entreguen sus contraseñas o abran archivos peligrosos[cite: 1, 2]

### 2. Explicación detallada por tipo de ataque

#### Reconocimiento

* **¿Qué busca el atacante y cómo funciona?** El atacante hace un **escaneo de equipos** (enviando paquetes de prueba para ver cuáles computadoras están encendidas) y un **escaneo de puertos** (probando puertos como el 22, 80, 443 o 445) para descubrir qué servicios están activos y qué versión de programa usan. Lo que busca es hacer un "mapa" de la red y encontrar puertas abiertas o programas desactualizados por donde entrar
* **Ejemplo real:** Un atacante usa una herramienta como *Nmap* para escanear las IP de una empresa o universidad y encuentra un servidor con acceso remoto abierto y sin actualizar
* **¿Cómo se detecta?** Revisando los registros del *firewall* o con sistemas de alerta (IDS) que avisan cuando una misma IP está tocando muchos puertos diferentes en pocos segundos
* **¿Cómo se previene?** Cerrando todos los puertos y servicios que no se usen, dividiendo la red por zonas (segmentación) y configurando reglas de *firewall* para bloquear escaneos externos[cite: 1, 2]

#### Ataques de acceso

* **¿Cómo funciona?**
  * *Contraseñas (fuerza bruta y diccionario):* En la **fuerza bruta**, un programa prueba miles de combinaciones de letras, números y símbolos al azar hasta acertar la clave. En el ataque de **diccionario**, prueba listas de palabras comunes, fechas o contraseñas filtradas anteriormente para adivinarla más rápido
  * *Hombre en el medio (MitM):* El atacante se mete invisiblemente entre dos equipos que se comunican (por ejemplo, entre tu PC y el router) para leer o cambiar los datos que envías
  * *Suplantación (ARP y DHCP):* En la suplantación **ARP** (*ARP spoofing*), el atacante envía mensajes ARP falsos en la red local para hacer creer a los demás equipos que su computadora es el router, logrando que todo el tráfico pase por él. En la suplantación **DHCP** (*DHCP spoofing*), conecta un servidor DHCP falso que entrega direcciones IP, puertas de enlace o DNS falsos a los equipos nuevos que se conectan
* **Ejemplo real:** En una red Wi-Fi pública o de oficina sin protección, un atacante aplica *ARP spoofing* para interceptar el tráfico de un compañero y capturar contraseñas enviadas en páginas sin cifrado (HTTP), o levanta un servidor DHCP falso para desviar su navegación
* **¿Cómo se detecta?** Viendo alertas de muchos intentos fallidos de inicio de sesión, revisando si una IP cambia de dirección física (MAC) de forma sospechosa en el *switch* o detectando respuestas DHCP que vienen de puertos no autorizados
* **¿Cómo se previene?** Usando contraseñas largas y verificación en dos pasos (2FA), navegando solo en sitios cifrados (HTTPS/SSH) y activando **Port Security** y **DHCP Snooping** en los *switches*[cite: 1, 2]

![alt text](image-2.png)
#### Denegación de servicio (DoS y DDoS)

* **¿Qué buscan, qué es una botnet y cómo funciona?** Un ataque **DoS** busca dejar fuera de servicio una web, servidor o red enviando millones de peticiones basura desde una sola computadora hasta agotar su memoria, CPU o ancho de banda. Un ataque **DDoS** busca el mismo bloqueo, pero se lanza desde miles de puntos a la vez usando una **botnet**, que es una red de computadoras, celulares o dispositivos IoT infectados y controlados a distancia por un atacante sin que sus dueños