# Reto 6 — Credenciales en venta
## Alcaldía de Valle Escondido

Un periodista le avisa a la alcaldía que en un foro clandestino están vendiendo accesos al sistema municipal. Días antes, varios funcionarios recibieron un SMS falso de "Recursos Humanos" pidiéndoles actualizar su planilla. Nadie sabe todavía qué cuentas están comprometidas, y la alcaldía tiene la obligación legal de reportar esto si hay datos de ciudadanos en riesgo.

Ese es el punto de partida de nuestro proyecto final de Técnicas de Seguridad Informática I (EID1067, ITSE).

## La pregunta que nos toca resolver

¿Cómo detectas que alguien está usando credenciales robadas, si para el sistema esa persona es simplemente "un empleado más"?

Ahí está el problema real: un atacante con usuario y contraseña legítimos no hace saltar ninguna alarma tradicional. No hay firma de malware, no hay exploit visible. La única forma de atraparlo es fijándose en el comportamiento: ¿este usuario siempre entra a las 8 a.m. y hoy entró a las 2 a.m.? ¿siempre usa el mismo equipo y hoy se conectó desde otro? ¿nunca había tocado el grupo de Domain Admins y de repente lo hizo?

## Qué vamos a construir

- Active Directory en WIN-SRV22, con las unidades organizativas y usuarios de la alcaldía
- 3 políticas de grupo: contraseñas, bloqueo de cuentas, auditoría avanzada
- Reglas en Wazuh que detecten los eventos clave (fuerza bruta, RDP a horas raras, creación de cuentas, escalada de privilegios)
- Una línea base de comportamiento normal, para poder detectar lo que se sale de ahí
- Un plan de concienciación para el personal, porque el ataque empezó con un SMS, no con una falla técnica

---

# Charla de concienciación: "No todo el que entra con tu llave es de fiar"

*Para el personal de la Alcaldía de Valle Escondido — 5 minutos*

## Por qué te hablamos de esto

Porque casi siempre el punto más débil no es la tecnología, eres tú. Si alguien consigue tu usuario y tu contraseña, el sistema no puede distinguirlo de ti.

## Lo que pasó

Varios compañeros recibieron un SMS que parecía de RRHH pidiendo "actualizar la planilla" con un enlace. Eso se llama smishing. Poco después, alguien ofrecía accesos al sistema municipal en un foro. Probablemente alguien hizo clic.

## 4 señales para desconfiar

- Te meten prisa ("actualice ya o pierde el acceso")
- El enlace no apunta al dominio real de la alcaldía
- Te piden la contraseña por SMS, correo o llamada
- El mensaje llega a una hora o de alguien que normalmente no te escribe así

## 3 cosas que puedes hacer

- Antes de hacer clic, confirma por otro medio si el mensaje es real
- No repitas tu contraseña del trabajo en otros sitios
- Si ya hiciste clic o diste tus datos, avísale a TI de inmediato. Los minutos cuentan.

## Qué está haciendo TI por su parte

Estamos vigilando los horarios de inicio de sesión, los equipos desde donde se conectan, y cualquier cambio de privilegios, aunque parezca autorizado.

**Si algo se siente raro, repórtalo. No lo dejes pasar.**
