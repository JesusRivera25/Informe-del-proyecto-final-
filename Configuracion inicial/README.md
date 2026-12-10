## Creación del Servidor

En esta etapa dejamos WIN-SRV22 listo para convertirse en controlador de dominio: configuramos su dirección IP fija e instalamos el rol de Active Directory.

## Requisitos previos

WIN-SRV22 ya está levantado, con 2 procesadores virtuales, 4 GB de RAM y 60 GB de disco. Se recomienda tomar un snapshot de la máquina virtual antes de empezar.

## Paso 1: Configurar una dirección IP fija

Un controlador de dominio necesita una dirección de red que no cambie. En Configuración → Red e Internet → Cambiar opciones del adaptador, entra a las propiedades de IPv4 y coloca:

- Dirección IP: `10.10.10.10`
- Máscara de subred: `255.255.255.0`
- Puerta de enlace: `10.10.10.1`
- DNS preferido: `127.0.0.1` (este mismo servidor será el DNS del dominio)



## Paso 2: Instalar el rol de Servicios de Dominio de Active Directory

1. Abre el Administrador del servidor → Administrar → Agregar roles y características.

<img width="1034" height="727" alt="{7C9D10C3-DF3F-4E85-8F69-E0D562971F7F}" src="https://github.com/user-attachments/assets/b65c38c5-039d-48e5-aea0-d288cdbd1de9" />

2. Elige instalación basada en roles o características.

<img width="982" height="703" alt="image" src="https://github.com/user-attachments/assets/8281f8e2-9afd-4bb0-99ba-d8c80ba7fcf9" />

3. Selecciona el servidor WIN-SRV22.

<img width="985" height="697" alt="image" src="https://github.com/user-attachments/assets/1b37fd08-9720-4922-b510-fc7633ff4969" />

4. Marca el rol **Servicios de dominio de Active Directory**.

<img width="981" height="697" alt="image" src="https://github.com/user-attachments/assets/89d5b6ea-c7f2-4bc9-a042-813546c0c74f" />

5. Acepta las características adicionales que pide el asistente (incluye Administración de directivas de grupo).

<img width="985" height="700" alt="image" src="https://github.com/user-attachments/assets/ec720fec-e06c-47a1-b3c7-48940d91f330" />

6. Haz clic en Instalar y espera a que termine.

<img width="987" height="707" alt="image" src="https://github.com/user-attachments/assets/290a4bbf-2f7f-4f4d-82a5-59fcd4a830e8" />

# 2. Active Directory

Aquí promovemos WIN-SRV22 a controlador de dominio y verificamos que el dominio quedó funcionando.

## Paso 1: Promover el servidor a controlador de dominio

1. Cuando termina la instalación del rol, aparece una bandera amarilla en el Administrador del servidor. Haz clic ahí y elige **Promover este servidor a controlador de dominio**.
2. Selecciona **Agregar un nuevo bosque**.
3. Nombre del dominio raíz: `valleescondido.local`
4. Nivel funcional del bosque y del dominio: **Windows Server 2016**.
5. Deja marcadas las opciones de **Servidor de Sistema de nombres de dominio (DNS)** y **Catálogo global (GC)**.
6. Establece una contraseña para el modo DSRM y guárdala en un lugar seguro.

<img width="941" height="696" alt="image" src="https://github.com/user-attachments/assets/d3dc7232-065b-44cf-b6c5-c989b82b6cce" />


7. Las advertencias de delegación DNS son normales en un laboratorio, se pueden ignorar.
8. Deja las rutas predeterminadas y haz clic en Instalar. El servidor se reinicia solo.

<img width="1102" height="925" alt="image" src="https://github.com/user-attachments/assets/6ae25acd-fd4b-4938-a17b-eaddcedcf4ec" />


## Paso 2: Verificar que el dominio quedó funcionando

Inicia sesión como `VALLEESCONDIDO\Administrador` y corre en PowerShell:

```powershell
Get-ADDomain
dcdiag
```
Si ambos comandos responden sin errores graves, el dominio está funcionando.

## Siguiente paso

Con el dominio activo, toca organizar a los usuarios de la alcaldía en unidades organizativas.  arregalo ponlo mas profesional y el titulo no le pongas numero
