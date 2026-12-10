# Paso a paso con evidencias: Active Directory para la Alcaldía de Valle Escondido

Este documento sigue exactamente el mismo orden que la guía técnica de la carpeta anterior, pero cada paso incluye el espacio para la captura de pantalla que demuestra que ese paso realmente se realizó. Esto sirve como evidencia para la entrega del proyecto y también ayuda a cualquier persona del equipo a repasar el proceso visualmente.

Guarda todas tus imágenes dentro de la carpeta `imagenes/`, usando los nombres que se indican en cada sección. Si respetas esos nombres, las imágenes van a aparecer automáticamente cuando alguien abra este archivo en GitHub, sin necesidad de hacer nada más.

```bash
mkdir -p 02-paso-a-paso-con-evidencias/imagenes
```

---

### Paso 1: Configuración de la dirección IP estática

Aquí se muestra la ventana de propiedades de IPv4 con los valores `10.10.10.10`, máscara `255.255.255.0` y puerta de enlace `10.10.10.1` ya configurados.

![Configuración de IP estática](imagenes/01-ip-estatica.png)

---

### Paso 2: Instalación del rol de Servicios de Dominio de Active Directory

Aquí se muestra la pantalla del asistente donde se selecciona el rol dentro del Administrador del servidor.

![Selección del rol AD DS](imagenes/02-instalar-rol-adds.png)

---

### Paso 3: Promoción del servidor a controlador de dominio

Aquí se muestran dos capturas: la primera con el asistente de configuración mostrando el nombre del dominio `valleescondido.local`, y la segunda con el mensaje de instalación completada.

![Asistente de configuración de dominio](imagenes/03-promover-controlador-dominio.png)
![Confirmación de instalación exitosa](imagenes/04-confirmacion-promocion.png)

---

### Paso 4: Verificación de que el dominio quedó activo

Aquí se muestra la salida en PowerShell de los comandos `Get-ADDomain` y `dcdiag`, confirmando que el dominio funciona sin errores.

![Resultado de Get-ADDomain](imagenes/05-get-addomain.png)
![Resultado de dcdiag](imagenes/06-dcdiag.png)

---

### Paso 5: Creación de las unidades organizativas

Aquí se muestra el árbol de unidades organizativas ya creado dentro de la consola de Usuarios y equipos de Active Directory.

![Árbol de unidades organizativas](imagenes/07-ous-creadas.png)

---

### Paso 6: Creación de los grupos de seguridad

Aquí se muestran los tres grupos de seguridad (GG_RRHH, GG_Finanzas, GG_TI) ya creados y ubicados en sus respectivas unidades organizativas.

![Grupos de seguridad creados](imagenes/08-grupos-seguridad.png)

---

### Paso 7: Creación de los usuarios

Aquí se muestra cada usuario ya creado dentro de su unidad organizativa correspondiente.

![Usuario creado en RRHH](imagenes/09-usuario-rrhh.png)
![Usuario creado en Finanzas](imagenes/10-usuario-finanzas.png)
![Usuario creado en TI](imagenes/11-usuario-ti.png)

---

### Paso 8: Asignación de usuarios a sus grupos

Aquí se muestra la salida del comando `Get-ADGroupMember`, confirmando que cada usuario quedó dentro del grupo que le corresponde.

![Confirmación de membresía de grupo](imagenes/12-asignacion-grupos.png)

---

### Paso 9: Las tres políticas de grupo configuradas

Aquí se muestra cada una de las tres GPO con su configuración ya aplicada.

![Configuración de la política de contraseñas](imagenes/13-gpo-contrasenas.png)
![Configuración de la política de bloqueo de cuentas](imagenes/14-gpo-bloqueo.png)
![Configuración de la política de auditoría avanzada](imagenes/15-gpo-auditoria.png)

---

### Paso 10: Verificación final de las políticas

Aquí se muestra el resultado del comando `gpupdate /force`, y luego los eventos de seguridad ya apareciendo en el Visor de eventos.

![Ejecución de gpupdate /force](imagenes/16-gpupdate.png)
![Eventos de seguridad registrados en el Visor de eventos](imagenes/17-visor-eventos.png)

---

## Tabla resumen de todas las evidencias

| Paso | Descripción | Archivo |
|---|---|---|
| 1 | Configuración de IP estática | `01-ip-estatica.png` |
| 2 | Instalación del rol de AD DS | `02-instalar-rol-adds.png` |
| 3 | Promoción a controlador de dominio | `03-promover-controlador-dominio.png`, `04-confirmacion-promocion.png` |
| 4 | Verificación del dominio | `05-get-addomain.png`, `06-dcdiag.png` |
| 5 | Unidades organizativas | `07-ous-creadas.png` |
| 6 | Grupos de seguridad | `08-grupos-seguridad.png` |
| 7 | Creación de usuarios | `09-usuario-rrhh.png`, `10-usuario-finanzas.png`, `11-usuario-ti.png` |
| 8 | Asignación a grupos | `12-asignacion-grupos.png` |
| 9 | Las tres GPO | `13-gpo-contrasenas.png`, `14-gpo-bloqueo.png`, `15-gpo-auditoria.png` |
| 10 | Verificación final | `16-gpupdate.png`, `17-visor-eventos.png` |
