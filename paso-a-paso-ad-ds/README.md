# Paso a paso: despliegue de Active Directory para la Alcaldía de Valle Escondido

Esta guía explica, paso por paso y en orden, cómo convertimos el servidor WIN-SRV22 en el controlador de dominio de la alcaldía, cómo organizamos a los usuarios, y cómo aplicamos las políticas de seguridad que pide el reto.

Antes de empezar, es importante saber que esta guía asume que el servidor WIN-SRV22 ya está levantado, con 2 procesadores virtuales, 4 GB de memoria RAM y 60 GB de disco, tal como quedó definido en el diseño general del proyecto. También se recomienda tomar una instantánea (snapshot) de la máquina virtual antes de empezar, por si algún paso sale mal y necesitamos regresar atrás sin perder el trabajo ya hecho.

## Paso 1: Configurar una dirección IP fija

Un controlador de dominio necesita una dirección de red que no cambie, porque todos los demás equipos van a depender de encontrarlo siempre en el mismo lugar. Para esto:

1. Entra a Configuración, luego a Red e Internet, y después a Cambiar opciones del adaptador.
2. Haz clic derecho sobre la tarjeta de red y entra a Propiedades, luego a Protocolo de Internet versión 4 (TCP/IPv4).
3. Coloca los siguientes valores:
   - Dirección IP: `10.10.10.10`
   - Máscara de subred: `255.255.255.0`
   - Puerta de enlace predeterminada: `10.10.10.1`
   - Servidor DNS preferido: `127.0.0.1`, porque este mismo servidor será también el servidor de nombres del dominio.

## Paso 2: Instalar el rol de Servicios de Dominio de Active Directory

Este es el componente de Windows Server que nos permite crear y administrar un dominio.

1. Abre el Administrador del servidor.
2. Entra a Administrar y luego a Agregar roles y características.
3. Elige la opción de instalación basada en roles o características.
4. Selecciona el servidor WIN-SRV22 de la lista que aparece.
5. En la sección de roles de servidor, marca la casilla de Servicios de dominio de Active Directory.
6. El asistente te va a pedir instalar algunas características adicionales que ese rol necesita para funcionar, entre ellas la Administración de directivas de grupo. Acepta esa solicitud.
7. Continúa hasta llegar al botón de Instalar, y espera a que el proceso termine.

## Paso 3: Promover el servidor a controlador de dominio

Instalar el rol no es suficiente, todavía hay que convertir formalmente a este servidor en el controlador del nuevo dominio.

1. Cuando la instalación anterior termina, aparece una notificación en forma de bandera amarilla en la parte superior del Administrador del servidor. Haz clic ahí y elige la opción Promover este servidor a controlador de dominio.
2. Selecciona la opción de agregar un nuevo bosque, ya que estamos creando el dominio desde cero.
3. Escribe el nombre del dominio raíz: `valleescondido.local`
4. Elige un nivel funcional de Windows Server 2016, tanto para el bosque como para el dominio.
5. Deja marcadas las opciones de Servidor de Sistema de nombres de dominio (DNS) y Catálogo global (GC).
6. Establece una contraseña para el modo de restauración de servicios de directorio, conocido como DSRM. Esta contraseña se usa solamente en situaciones de emergencia, así que guárdala en un lugar seguro.
7. El asistente puede mostrar algunas advertencias sobre la delegación de DNS. Esto es normal en un entorno de laboratorio como el nuestro, y se pueden ignorar sin problema.
8. Revisa el resumen de las rutas de la base de datos, los archivos de registro y la carpeta SYSVOL. Las rutas predeterminadas funcionan bien para este proyecto.
9. Haz clic en Instalar y espera. El servidor se va a reiniciar de forma automática al terminar.

## Paso 4: Comprobar que el dominio quedó funcionando

Una vez que el servidor reinicia, inicia sesión usando la cuenta `VALLEESCONDIDO\Administrador`, y abre una ventana de PowerShell para ejecutar dos comandos de verificación:

```powershell
Get-ADDomain
dcdiag
```

El primer comando te muestra información general del dominio que acabamos de crear. El segundo comando revisa la salud general del controlador de dominio y te avisa si hay algún error. Si ambos comandos responden con información y sin mensajes de error graves, el dominio está funcionando correctamente.

## Paso 5: Crear las unidades organizativas

Las unidades organizativas, conocidas como OU, son como carpetas dentro del dominio que nos permiten agrupar a los usuarios según el departamento al que pertenecen. Esto facilita aplicar políticas distintas a distintos grupos de personas, y también facilita encontrar y administrar cuentas después.

Para la Alcaldía de Valle Escondido usamos una OU principal llamada **Alcaldia**, y dentro de ella colocamos el resto de las unidades organizativas. Esta estructura quedó así:

```
valleescondido.local
└── Alcaldia
    ├── Despacho_Alcalde
    ├── Equipos
    ├── Finanzas
    ├── Grupos
    ├── RRHH
    └── TI
```

La OU **Grupos** existe aparte para mantener separados los contenedores de usuarios de los contenedores de grupos de seguridad, lo cual facilita la administración y la aplicación de permisos.

Para crear una unidad organizativa desde la interfaz gráfica:

1. Abre Usuarios y equipos de Active Directory.
2. Haz clic derecho sobre el dominio o sobre la OU padre donde quieras crearla.
3. Entra a Nuevo y luego a Unidad organizativa.
4. Escribe el nombre y confirma.

También se puede hacer más rápido por PowerShell:

```powershell
New-ADOrganizationalUnit -Name "Alcaldia" -Path "DC=valleescondido,DC=local"
New-ADOrganizationalUnit -Name "Despacho_Alcalde" -Path "OU=Alcaldia,DC=valleescondido,DC=local"
New-ADOrganizationalUnit -Name "Equipos" -Path "OU=Alcaldia,DC=valleescondido,DC=local"
New-ADOrganizationalUnit -Name "Finanzas" -Path "OU=Alcaldia,DC=valleescondido,DC=local"
New-ADOrganizationalUnit -Name "Grupos" -Path "OU=Alcaldia,DC=valleescondido,DC=local"
New-ADOrganizationalUnit -Name "RRHH" -Path "OU=Alcaldia,DC=valleescondido,DC=local"
New-ADOrganizationalUnit -Name "TI" -Path "OU=Alcaldia,DC=valleescondido,DC=local"
```

## Paso 6: Crear los grupos de seguridad

Los grupos de seguridad nos permiten asignar permisos a varios usuarios de una sola vez, en lugar de configurar cada cuenta por separado. Estos grupos se crean dentro de la OU **Grupos**:

```powershell
New-ADGroup -Name "GG_RRHH" -GroupScope Global -GroupCategory Security -Path "OU=Grupos,OU=Alcaldia,DC=valleescondido,DC=local"
New-ADGroup -Name "GG_Finanzas" -GroupScope Global -GroupCategory Security -Path "OU=Grupos,OU=Alcaldia,DC=valleescondido,DC=local"
New-ADGroup -Name "GG_TI" -GroupScope Global -GroupCategory Security -Path "OU=Grupos,OU=Alcaldia,DC=valleescondido,DC=local"
```

## Paso 7: Crear los usuarios de prueba

Ahora creamos cuentas de usuario ficticias para representar a los funcionarios de la alcaldía. Cada usuario queda ubicado dentro de la unidad organizativa de su departamento. Por ejemplo, la primera usuaria creada en el proyecto fue **Ana Rodriguez**, ubicada en `valleescondido.local/Alcaldia/Despacho_Alcalde`.

Por PowerShell:

```powershell
New-ADUser -Name "Ana Rodriguez" -GivenName "Ana" -Surname "Rodriguez" `
  -SamAccountName "arodriguez" -UserPrincipalName "arodriguez@valleescondido.local" `
  -Path "OU=Despacho_Alcalde,OU=Alcaldia,DC=valleescondido,DC=local" `
  -AccountPassword (ConvertTo-SecureString "Temporal#2026" -AsPlainText -Force) `
  -ChangePasswordAtLogon $true -Enabled $true

New-ADUser -Name "Maria Gonzalez" -GivenName "Maria" -Surname "Gonzalez" `
  -SamAccountName "mgonzalez" -UserPrincipalName "mgonzalez@valleescondido.local" `
  -Path "OU=RRHH,OU=Alcaldia,DC=valleescondido,DC=local" `
  -AccountPassword (ConvertTo-SecureString "Temporal#2026" -AsPlainText -Force) `
  -ChangePasswordAtLogon $true -Enabled $true

New-ADUser -Name "Carlos Pinto" -GivenName "Carlos" -Surname "Pinto" `
  -SamAccountName "cpinto" -UserPrincipalName "cpinto@valleescondido.local" `
  -Path "OU=Finanzas,OU=Alcaldia,DC=valleescondido,DC=local" `
  -AccountPassword (ConvertTo-SecureString "Temporal#2026" -AsPlainText -Force) `
  -ChangePasswordAtLogon $true -Enabled $true

New-ADUser -Name "Paulete Plata" -GivenName "Paulete" -Surname "Plata" `
  -SamAccountName "pplata" -UserPrincipalName "pplata@valleescondido.local" `
  -Path "OU=TI,OU=Alcaldia,DC=valleescondido,DC=local" `
  -AccountPassword (ConvertTo-SecureString "Temporal#2026" -AsPlainText -Force) `
  -ChangePasswordAtLogon $true -Enabled $true
```

La opción `-ChangePasswordAtLogon $true` obliga a la persona a cambiar su contraseña temporal la primera vez que inicia sesión, lo cual es una buena práctica de seguridad.

## Paso 8: Asignar cada usuario a su grupo

```powershell
Add-ADGroupMember -Identity "GG_RRHH" -Members "mgonzalez"
Add-ADGroupMember -Identity "GG_Finanzas" -Members "cpinto"
Add-ADGroupMember -Identity "GG_TI" -Members "pplata"
```

## Paso 9: Crear las tres políticas de grupo que pide el reto

Las políticas de grupo, conocidas como GPO, son reglas que se aplican de forma automática a todo el dominio. En este proyecto necesitamos tres, y se crean desde la herramienta Administración de directivas de grupo, dentro del Editor de administración de directivas de grupo.

### Primera GPO: política de contraseñas

Nombre usado en el proyecto: `GPO-Politica-contrasenas`. Esta política obliga a que todas las contraseñas del dominio cumplan ciertos requisitos mínimos de seguridad. Se configura en Configuración del equipo → Directivas → Configuración de Windows → Configuración de seguridad → Directivas de cuenta → Directiva de contraseñas.

Los valores que usamos en el proyecto son:

- La contraseña debe cumplir los requisitos de complejidad: **Habilitada**
- Longitud mínima de la contraseña: **12 caracteres**
- Vigencia máxima de la contraseña: **60 días**
- Vigencia mínima de la contraseña: **1 día**
- Exigir historial de contraseñas: **24 contraseñas recordadas**
- Almacenar contraseñas con cifrado reversible: **Deshabilitada** (esta opción casi siempre debe quedar deshabilitada, porque si se habilita, Windows guarda las contraseñas de forma que se pueden descifrar, lo cual es un riesgo de seguridad)

Usamos 60 días de vigencia y 24 contraseñas en el historial en lugar de valores menos estrictos, siguiendo recomendaciones de buenas prácticas como las de CIS, que piden un historial más largo para evitar que los usuarios reciclen contraseñas antiguas con pequeñas variaciones.

### Segunda GPO: bloqueo de cuentas

Nombre sugerido: `GPO-Bloqueo-cuentas`. Esta política evita que un atacante pueda probar contraseñas de forma indefinida, un ataque conocido como fuerza bruta. Se configura en Directiva de bloqueo de cuenta, dentro de la misma sección de Directivas de cuenta.

- Umbral de bloqueo de cuenta: 5 intentos fallidos
- Duración del bloqueo de cuenta: 30 minutos
- Restablecer el contador de bloqueos de cuenta después de: 30 minutos

### Tercera GPO: auditoría avanzada

Nombre sugerido: `GPO-Auditoria-avanzada`. Esta política le dice a Windows qué eventos de seguridad debe registrar. Sin esta configuración, muchos de los eventos que necesitamos para detectar el incidente simulado simplemente no quedarían registrados. Se configura en Configuración de directiva de auditoría avanzada.

- Validación de credenciales: registrar tanto los intentos correctos como los erróneos
- Inicio de sesión: registrar tanto los correctos como los erróneos
- Inicio de sesión especial, que corresponde al tipo 10 y cubre las conexiones por escritorio remoto: registrar los correctos
- Administración de cuentas de usuario: registrar tanto creaciones como modificaciones
- Administración de grupos de seguridad: registrar los cambios de membresía, como cuando alguien entra a un grupo de privilegios

Estas tres políticas se vinculan a nivel de todo el dominio, para que apliquen a todos los usuarios y equipos.

## Paso 10: Confirmar que las políticas están activas

```powershell
gpupdate /force
gpresult /r
```

El primer comando obliga a que las políticas se apliquen de inmediato, sin esperar al ciclo automático de actualización. El segundo comando te muestra qué políticas están aplicadas sobre el usuario y el equipo actual.

Después de esto, abre el Visor de eventos escribiendo `eventvwr.msc`, entra a Registros de Windows y luego a Seguridad. Ahí deberías empezar a ver los eventos 4624, 4625, 4720 y 4728 o 4732 registrándose conforme ocurren inicios de sesión, intentos fallidos, y cambios en los grupos.

## Qué sigue después de este paso

Con el dominio, las unidades organizativas, los usuarios y las políticas ya funcionando, el siguiente trabajo del proyecto es conectar estos registros de eventos al sistema Wazuh y escribir las reglas de correlación que nos van a avisar cuando algo anormal ocurra.
