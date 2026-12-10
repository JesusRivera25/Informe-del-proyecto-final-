# Políticas de Grupo (GPO)
## Alcaldía de Valle Escondido

Ya tenemos a la gente organizada en departamentos, con sus grupos y sus cuentas. Ahora toca ponerle candado a todo eso. De nada sirve tener un directorio bien construido si cualquiera puede poner "123456" como contraseña o intentar adivinar la clave de alguien mil veces sin que nada pase. Aquí es donde entran las Políticas de Grupo, o GPO: son reglas que Windows aplica automáticamente a todo el dominio, sin que tengamos que ir cuenta por cuenta configurando nada a mano.

Para este reto necesitamos tres GPO: una que obligue a usar contraseñas decentes, otra que frene los ataques de fuerza bruta, y una tercera que deje registro de todo lo que pasa en el sistema. Esta última es, sin exagerar, la más importante de las tres, porque sin ella no habría nada que enviarle a Wazuh más adelante.

---

## Política de contraseñas

Esta GPO le pone requisitos mínimos a cualquier contraseña que se use en el dominio. Sin esto, un usuario podría poner una contraseña de tres caracteres y quedarse tan tranquilo.

1. Abre **Administración de directivas de grupo**.
2. Clic derecho sobre el dominio → **Crear un GPO en este dominio y vincularlo aquí**.
3. Nómbrala algo como `GPO-Politica-contrasenas`.
4. Edítala y entra a: Configuración del equipo → Directivas → Configuración de Windows → Configuración de seguridad → Directivas de cuenta → Directiva de contraseñas.

<img width="837" height="718" alt="image" src="https://github.com/user-attachments/assets/1e490f49-6fd5-4956-84ab-de4560d1ebcf" />


Los valores que usamos en el proyecto fueron:

- La contraseña debe cumplir los requisitos de complejidad: **Habilitada**
- Longitud mínima de la contraseña: **12 caracteres**
- Vigencia máxima de la contraseña: **60 días**
- Vigencia mínima de la contraseña: **1 día**
- Exigir historial de contraseñas: **24 contraseñas recordadas**
- Almacenar contraseñas con cifrado reversible: **Deshabilitada**

<img width="842" height="718" alt="image" src="https://github.com/user-attachments/assets/792644e8-8e6f-4036-9ff0-57a9604d3e9b" />


<img width="852" height="723" alt="image" src="https://github.com/user-attachments/assets/ba709136-f4c1-4677-9991-621a1e8fd40c" />


Vale la pena explicar por qué elegimos estos números y no otros. Los 60 días de vigencia y las 24 contraseñas en el historial son más estrictos que lo que mucha gente usa por defecto, y seguimos ese criterio a propósito: entre más corto el ciclo de cambio y más largo el historial, más difícil es que alguien reutilice una contraseña vieja con una pequeña variación, que es justo lo que suele pasar cuando las políticas son laxas. Y lo del cifrado reversible deshabilitado no es opcional en ningún escenario serio: si se habilita, Windows guarda las contraseñas de una forma que se puede descifrar, lo cual literalmente anula el propósito de tener contraseñas en primer lugar.

---

## Política de bloqueo de cuentas

Esta es la que le pone un freno a cualquiera que intente adivinar una contraseña a punta de prueba y error, un ataque conocido como fuerza bruta. Sin esta política, un atacante podría sentarse a probar miles de combinaciones sin que nada lo detenga.

1. Crea una nueva GPO: `GPO-Bloqueo-cuentas`.
2. Entra a Directiva de bloqueo de cuenta, justo al lado de la directiva de contraseñas.
3. Configura:

- Umbral de bloqueo de cuenta: **5 intentos fallidos**
- Duración del bloqueo de cuenta: **30 minutos**
- Restablecer el contador de bloqueos después de: **30 minutos**

<img width="815" height="608" alt="image" src="https://github.com/user-attachments/assets/3ee42d0a-130d-4c7a-a0d8-2f76f6e7ce92" />


Esto significa que, si alguien falla cinco veces seguidas al intentar iniciar sesión, la cuenta se bloquea automáticamente durante media hora. No es un bloqueo permanente ni requiere que un administrador intervenga cada vez, pero sí le da tiempo al equipo de respuesta para notar que algo raro está pasando antes de que el atacante consiga entrar por pura insistencia.

---

## Política de auditoría avanzada

Esta es la GPO que conecta todo lo que hicimos hasta ahora con el trabajo de detección que viene después. Sin esta política, Windows simplemente no registra muchos de los eventos de seguridad que necesitamos vigilar, y da igual qué tan buenas sean las reglas de Wazuh si no hay nada que esas reglas puedan leer.

1. Crea una nueva GPO: `GPO-Auditoria-avanzada`.
2. Entra a Configuración de directiva de auditoría avanzada.
3. Configura lo siguiente:

- Validación de credenciales: **correcto y erróneo**
- Inicio de sesión: **correcto y erróneo**
- Inicio de sesión especial (tipo 10, que cubre las conexiones por escritorio remoto): **correcto**
- Administración de cuentas de usuario: **correcto y erróneo**
- Administración de grupos de seguridad: **correcto y erróneo**

📸
Cada una de estas categorías corresponde a un tipo de evento que más adelante vamos a necesitar en Wazuh. La validación de credenciales y el inicio de sesión nos van a avisar de intentos de fuerza bruta y de accesos fuera de horario. La administración de cuentas de usuario nos va a decir si alguien crea una cuenta nueva de la nada. Y la administración de grupos de seguridad es la que nos va a avisar si alguien, de repente, entra al grupo de Domain Admins sin que nadie lo haya autorizado, que es exactamente el tipo de escalada de privilegios que este reto nos pide detectar.

---

## Verificación final

Con las tres políticas creadas y vinculadas a nivel del dominio completo, toca confirmar que realmente están activas:

```powershell
gpupdate /force
gpresult /r
```

El primer comando obliga a que las políticas se apliquen de inmediato, sin esperar al ciclo automático de Windows. El segundo te muestra cuáles políticas están aplicadas sobre el equipo y el usuario actual.


Después de esto, abre el Visor de eventos escribiendo `eventvwr.msc`, entra a Registros de Windows → Seguridad, y confirma que empiezan a aparecer los eventos 4624, 4625, 4720 y 4728 o 4732.


---

## Por qué esto cierra el ciclo

Con estas tres políticas, el dominio ya no depende de la buena voluntad de cada usuario para estar protegido: las contraseñas débiles quedan prohibidas, los intentos de fuerza bruta se frenan solos, y cada movimiento sospechoso queda registrado en el sistema. Esta última parte es la que realmente importa para el reto, porque convierte a Windows en una fuente de datos confiable para todo lo que viene después.

## Siguiente paso

Con el dominio protegido y generando registros de seguridad, el siguiente trabajo es conectar WIN-SRV22 a Wazuh y escribir las reglas que van a convertir estos eventos en alertas reales.
