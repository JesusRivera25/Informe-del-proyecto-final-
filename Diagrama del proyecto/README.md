## Integración y análisis de registros en Wazuh

Los registros de seguridad llegan a la plataforma Wazuh mediante tres mecanismos principales. El primero es el agente instalado en Windows Server, que envía los eventos al servidor Wazuh mediante el puerto **1514/TCP**. El segundo corresponde al firewall FortiGate, que transmite sus registros mediante Syslog a través del puerto **514/UDP**. Finalmente, los contenedores envían sus registros en formato JSON, utilizando archivos almacenados en volúmenes para que puedan ser recopilados y analizados.

### ¿Cómo detectar que un atacante utiliza credenciales legítimas y parece ser un empleado?

Uno de los mayores desafíos de la seguridad informática ocurre cuando un atacante consigue las credenciales válidas de un funcionario. En esta situación, el acceso puede parecer legítimo porque el sistema reconoce un usuario y una contraseña correctos. Por lo tanto, no siempre es posible identificar la amenaza mediante la detección de malware o firmas de ataques.

Para enfrentar este problema, es necesario analizar el comportamiento de las cuentas y observar si existen diferencias entre la actividad habitual de un usuario y sus acciones recientes. Esta detección se puede fortalecer mediante cuatro elementos.

**1. Conocer el comportamiento habitual de los usuarios (línea base)**

El primer paso consiste en identificar cómo se comporta normalmente cada funcionario dentro de la red. Para ello, se toman en cuenta aspectos como sus horarios habituales de inicio de sesión, los equipos desde los que se conecta y el tipo de acceso que utiliza.

Por ejemplo, si un funcionario del departamento de Finanzas normalmente trabaja de 8:00 a. m. a 4:00 p. m., pero su cuenta registra un inicio de sesión remoto mediante RDP a las 2:00 a. m., esta actividad podría considerarse sospechosa.

En Windows, el evento **4624, tipo de inicio de sesión 10**, permite identificar un acceso remoto mediante RDP. Al comparar este registro con los horarios y hábitos habituales del funcionario, se pueden detectar situaciones que requieren una investigación, incluso cuando las credenciales utilizadas son correctas.

Este análisis constituye una forma básica de UEBA (*User and Entity Behavior Analytics*), ya que permite identificar comportamientos inusuales a partir de la actividad de los usuarios y sus dispositivos.

<img width="2040" height="1890" alt="image" src="https://github.com/user-attachments/assets/a6ec5ae3-c1da-4a32-980d-76e516a6a317" />
