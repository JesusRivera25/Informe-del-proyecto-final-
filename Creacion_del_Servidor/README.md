# 1. Creación del Servidor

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

## Siguiente paso

Con el rol instalado, el siguiente trabajo es promover este servidor a controlador de dominio. Ver carpeta `02_Active_Directory`.
