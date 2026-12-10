# Active Directory

En esta etapa se promueve WIN-SRV22 a controlador de dominio y se valida que el dominio haya quedado correctamente operativo.

---

## Promoción del servidor a controlador de dominio

**1. Inicio del asistente.** Al finalizar la instalación del rol, aparece una notificación en el Administrador del servidor. Seleccionar **Promover este servidor a controlador de dominio**.

**2. Configuración del despliegue.**

| Opción | Valor |
|---|---|
| Tipo de despliegue | Agregar un nuevo bosque |
| Nombre del dominio raíz | `valleescondido.local` |
| Nivel funcional del bosque | Windows Server 2016 |
| Nivel funcional del dominio | Windows Server 2016 |
| Servidor DNS | Habilitado |
| Catálogo global (GC) | Habilitado |
| Contraseña DSRM | Definida y resguardada en un lugar seguro |

<img width="941" height="696" alt="Opciones del controlador de dominio" src="https://github.com/user-attachments/assets/d3dc7232-065b-44cf-b6c5-c989b82b6cce" />

> **Nota:** las advertencias relacionadas con la delegación de DNS son habituales en entornos de laboratorio y no representan un impedimento para continuar.

**3. Finalización.** Se mantienen las rutas predeterminadas para la base de datos, los registros y la carpeta SYSVOL. Al confirmar la instalación, el servidor se reinicia automáticamente.

<img width="1102" height="925" alt="Confirmación de instalación" src="https://github.com/user-attachments/assets/6ae25acd-fd4b-4938-a17b-eaddcedcf4ec" />

---

## Verificación del dominio

Una vez reiniciado el servidor, iniciar sesión con la cuenta `VALLEESCONDIDO\Administrador` y ejecutar en PowerShell:

```powershell
Get-ADDomain
dcdiag
```

Ambos comandos deben devolver información sin errores graves, lo que confirma que el dominio quedó correctamente establecido.

---

## Siguiente etapa

Con el dominio activo, el siguiente paso es organizar a los usuarios de la alcaldía mediante unidades organizativas. Continuar en la carpeta **`03_Unidades_Organizativas`**.
