# Reto 6 — Credenciales en venta
## Alcaldía de Valle Escondido

## El caso

Un periodista local le avisa a la alcaldía que, en un foro clandestino de internet, alguien está vendiendo accesos al sistema municipal. Dos días antes de esa noticia, varios funcionarios habían recibido un mensaje de texto que parecía venir de Recursos Humanos, pidiéndoles entrar a un enlace para "actualizar su planilla". El alcalde está preocupado por dos cosas: que los datos personales de los contribuyentes estén expuestos, y que la ley lo obligue a reportar un incidente que todavía nadie entiende del todo. Nadie en la alcaldía sabe con certeza qué cuentas de usuario están comprometidas ni qué tanto acceso tiene el atacante.

Este es el escenario que nuestro equipo recibió como proyecto final de la asignatura Técnicas de Seguridad Informática I (EID1067), en el ITSE. El trabajo se basa en la metodología de Aprendizaje Basado en Retos, que tiene tres fases: primero entender el problema (Involucrar), después investigar a fondo (Investigar), y finalmente construir la solución y responder al incidente (Actuar). No es un trabajo únicamente teórico. Vamos a levantar un laboratorio funcional, simular un ataque real dentro de ese laboratorio, y documentar paso a paso cómo lo detectamos y lo contenemos.

## La pregunta que tenemos que responder

¿Cómo nos damos cuenta de que un atacante está usando credenciales legítimas, si para el sistema esa persona se ve exactamente igual que un empleado normal?

Esta pregunta es el corazón del reto. Cuando alguien roba un usuario y una contraseña reales, no deja huellas obvias: no hay un virus que detectar, no hay una alarma que se dispare sola. El sistema simplemente ve a "un empleado más" iniciando sesión. La única manera de descubrir al impostor es prestando atención al comportamiento. Por ejemplo: si un funcionario siempre entra al sistema entre las 7 y las 9 de la mañana, y de repente alguien inicia sesión con su cuenta a las 2 de la madrugada, eso es una señal de alerta. Si ese mismo usuario siempre se conecta desde su computadora de oficina y de pronto aparece conectado desde un equipo distinto, eso también es sospechoso. Y si una cuenta que nunca tuvo permisos especiales de repente aparece dentro del grupo de administradores del dominio, esa es una de las señales más graves de todas.

## Por qué esto le importa a una alcaldía

Una entidad pública como una alcaldía guarda información sensible de miles de personas: números de cédula, direcciones, datos de impuestos. Si esa información se filtra, no es solamente un problema técnico, es también:

- Una obligación legal. La Ley 81 de 2019 de Protección de Datos Personales, en Panamá, exige que se notifique cualquier incidente que ponga en riesgo los datos de los ciudadanos.
- Un golpe a la confianza pública. La gente confía en que su gobierno local cuide su información, y esa confianza se pierde rápido cuando ocurre un incidente de este tipo.
- Una puerta de entrada más grande de lo que parece. Una sola cuenta comprometida de un funcionario de bajo perfil puede ser el primer paso de un atacante hacia cuentas con mucho más poder dentro del sistema, si nadie está vigilando ese comportamiento.

## Qué vamos a construir para resolver este reto

| Componente | Para qué sirve |
|---|---|
| Active Directory en un servidor Windows (WIN-SRV22) | Organiza a todos los usuarios de la alcaldía en grupos y departamentos, y controla quién tiene acceso a qué |
| Tres políticas de grupo (GPO) | Obligan a usar contraseñas más seguras, bloquean cuentas después de varios intentos fallidos, y guardan un registro detallado de lo que pasa en el sistema |
| Reglas de detección en Wazuh | Avisan automáticamente cuando ocurre algo fuera de lo normal: intentos de adivinar contraseñas, inicios de sesión a horas raras, creación de cuentas nuevas, o cambios en los grupos de privilegios |
| Una línea base de comportamiento normal | Sirve como punto de comparación: así podemos distinguir un día de trabajo normal de uno con actividad sospechosa |
| Un programa de concienciación para el personal | El ataque empezó con un mensaje de texto engañoso, no con una falla técnica, así que parte de la solución tiene que ser educar a las personas |

## Objetivo general del reto

Implementar controles técnicos y administrativos sobre la identidad de los usuarios dentro de un dominio de Active Directory, junto con monitoreo del comportamiento y un programa de concienciación, para poder prevenir y detectar el uso indebido de credenciales.

---

# Charla de concienciación: "No todo el que entra con tu llave es de fiar"

*Material dirigido al personal de la Alcaldía de Valle Escondido. Duración estimada: 5 minutos.*

## Por qué te hablamos de esto

Porque en la mayoría de los casos, el punto más débil de la seguridad de una organización no es la tecnología, eres tú. Si alguien logra conseguir tu usuario y tu contraseña, el sistema no tiene forma de distinguir entre tú y esa persona. Para la computadora, ambos son la misma cuenta.

## Lo que ocurrió en nuestro caso

Varios compañeros de distintos departamentos recibieron un mensaje de texto que parecía venir de Recursos Humanos. El mensaje pedía entrar a un enlace para "actualizar la planilla". Esta técnica se llama smishing, que es la versión del phishing hecha por mensaje de texto en lugar de correo electrónico. Poco tiempo después, alguien empezó a ofrecer accesos al sistema municipal en un foro de internet. Es muy probable que alguna persona haya hecho clic en ese enlace sin darse cuenta de que era falso.

## Cuatro señales para desconfiar de un mensaje

1. **Te meten prisa.** Frases como "actualice ya o perderá su acceso" buscan que actúes sin pensar. Ningún proceso serio de TI funciona así.
2. **El enlace no coincide con el dominio real.** Antes de hacer clic en cualquier enlace, revisa con calma hacia dónde apunta realmente.
3. **Te piden tu contraseña por mensaje, correo o llamada.** Ningún departamento de TI legítimo necesita que le compartas tu contraseña por esos medios.
4. **El mensaje llega en un horario extraño o de alguien que normalmente no te escribe así.** Si Recursos Humanos nunca te ha escrito un sábado por la noche, hay motivo para sospechar.

## Tres hábitos simples que te protegen

- **Verifica antes de hacer clic.** Si tienes dudas sobre un mensaje, confirma por otro medio, no por el mismo canal donde llegó el mensaje sospechoso, si la solicitud es real.
- **No repitas tu contraseña del trabajo en otros lugares.** Si usas la misma contraseña en varios sitios, cuando uno de ellos se filtra, todos quedan en riesgo.
- **Reporta de inmediato si algo salió mal.** Si ya hiciste clic en un enlace sospechoso o compartiste tus datos, avisa a TI enseguida. Cada minuto que pasa le da más tiempo al atacante.

## Qué está haciendo el equipo de TI por su parte

Estamos revisando los horarios en los que cada persona normalmente inicia sesión, los equipos que usa habitualmente, y cualquier cambio en los permisos de una cuenta, incluso cuando ese cambio parece autorizado. Esto nos permite notar cuando algo se sale de lo normal, aunque la cuenta que se está usando sea una cuenta válida.

## El mensaje con el que nos quedamos

La tecnología puede detectar patrones extraños, pero tú eres quien puede evitar que el patrón extraño empiece siquiera. Si algo no se siente bien, repórtalo. No lo dejes pasar pensando que no es importante.

## Cómo vamos a medir si esta charla funcionó

- Porcentaje de funcionarios que completaron la capacitación
- Resultado de un simulacro de phishing controlado, realizado únicamente dentro de nuestro laboratorio, comparando la tasa de clics antes y después de la charla
- Tiempo promedio que tarda una persona en reportar un mensaje sospechoso
