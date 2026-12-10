# Paso a paso con evidencias: Active Directory para la Alcaldía de Valle Escondido

Este documento sigue el mismo orden que la guía técnica, con la captura de pantalla real de cada paso realizado en el proyecto.

```bash
mkdir -p 02-paso-a-paso-con-evidencias/imagenes
```

---

### Paso 1: Configuración de la dirección IP estática

![Configuración de IP estática](imagenes/01-ip-estatica.png)
*(pendiente: agrega tu captura de la configuración de IPv4 con este nombre)*

---

### Paso 2: Instalación del rol de Servicios de Dominio de Active Directory

Tipo de instalación seleccionada: instalación basada en características o en roles.

![Tipo de instalación](imagenes/02a-tipo-instalacion.png)

Selección del servidor de destino, WIN-SRV22 con IP 192.168.80.129:

![Selección del servidor](imagenes/02b-seleccion-servidor.png)

Selección del rol Servicios de dominio de Active Directory:

![Selección del rol AD DS](imagenes/02c-seleccion-rol-adds.png)

Características adicionales requeridas, incluyendo Administración de directivas de grupo:

![Características adicionales](imagenes/02d-caracteristicas.png)

Progreso de la instalación del rol:

![Progreso de la instalación](imagenes/02e-progreso-instalacion.png)

---

### Paso 3: Promoción del servidor a controlador de dominio

Opciones del controlador de dominio: nivel funcional Windows Server 2016 para bosque y dominio, con Servidor DNS y Catálogo global habilitados, y contraseña DSRM establecida.

![Opciones del controlador de dominio](imagenes/03-opciones-controlador-dominio.png)

---

### Paso 4: Verificación de que el dominio quedó activo

![Resultado de Get-ADDomain](imagenes/04a-get-addomain.png)
![Resultado de dcdiag](imagenes/04b-dcdiag.png)
*(pendiente: agrega tus capturas de estos dos comandos con estos nombres)*

---

### Paso 5: Creación de las unidades organizativas

Menú para crear un nuevo objeto (Unidad organizativa) dentro del dominio `valleescondido.local`:

![Crear nuevo objeto](imagenes/05a-crear-nuevo-objeto.png)

Estructura final de unidades organizativas, con la OU principal **Alcaldia** y, dentro de ella, Despacho_Alcalde, Equipos, Finanzas, Grupos, RRHH y TI:

![Unidades organizativas creadas](imagenes/05b-ous-creadas.png)

---

### Paso 6: Creación de los grupos de seguridad

![Grupos de seguridad creados](imagenes/06-grupos-seguridad.png)
*(pendiente: agrega tu captura de los grupos GG_RRHH, GG_Finanzas y GG_TI dentro de la OU Grupos)*

---

### Paso 7: Creación de los usuarios

Creación de la usuaria Ana Rodriguez dentro de `valleescondido.local/Alcaldia/Despacho_Alcalde`:

![Usuario Ana Rodriguez](imagenes/07-usuario-ana-rodriguez.png)

---

### Paso 8: Asignación de usuarios a sus grupos

![Confirmación de membresía de grupo](imagenes/08-asignacion-grupos.png)
*(pendiente: agrega tu captura de la salida de Get-ADGroupMember)*

---

### Paso 9: Las tres políticas de grupo configuradas

**Política de contraseñas (`GPO-Politica-contrasenas`).** Vista general de la directiva antes de configurar cada valor:

![Vista general de la GPO de contraseñas](imagenes/09a-gpo-contrasenas-vista.png)

Configuración de "La contraseña debe cumplir los requisitos de complejidad", habilitada:

![Requisito de complejidad habilitado](imagenes/09b-gpo-complejidad.png)

Configuración de "Almacenar contraseñas con cifrado reversible", deshabilitada:

![Cifrado reversible deshabilitado](imagenes/09c-gpo-cifrado-reversible.png)

**Política de bloqueo de cuentas y política de auditoría avanzada:**

![GPO de bloqueo de cuentas](imagenes/09d-gpo-bloqueo.png)
![GPO de auditoría avanzada](imagenes/09e-gpo-auditoria.png)
*(pendiente: agrega tus capturas de estas dos políticas con estos nombres)*

---

### Paso 10: Verificación final de las políticas

![Ejecución de gpupdate /force](imagenes/10a-gpupdate.png)
![Eventos de seguridad registrados en el Visor de eventos](imagenes/10b-visor-eventos.png)
*(pendiente: agrega tus capturas de la verificación final con estos nombres)*

---

## Tabla resumen de todas las evidencias

| Paso | Descripción | Archivo | Estado |
|---|---|---|---|
| 1 | IP estática | `01-ip-estatica.png` | Pendiente |
| 2 | Instalación del rol de AD DS | `02a` a `02e` | ✅ Completo |
| 3 | Promoción a controlador de dominio | `03-opciones-controlador-dominio.png` | ✅ Completo |
| 4 | Verificación del dominio | `04a-get-addomain.png`, `04b-dcdiag.png` | Pendiente |
| 5 | Unidades organizativas | `05a-crear-nuevo-objeto.png`, `05b-ous-creadas.png` | ✅ Completo |
| 6 | Grupos de seguridad | `06-grupos-seguridad.png` | Pendiente |
| 7 | Creación de usuarios | `07-usuario-ana-rodriguez.png` | ✅ Completo (1 de varios) |
| 8 | Asignación a grupos | `08-asignacion-grupos.png` | Pendiente |
| 9 | Las tres GPO | `09a` a `09e` | Parcial (contraseñas completa, faltan bloqueo y auditoría) |
| 10 | Verificación final | `10a-gpupdate.png`, `10b-visor-eventos.png` | Pendiente |
