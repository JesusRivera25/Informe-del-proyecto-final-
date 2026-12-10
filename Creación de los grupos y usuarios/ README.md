# Usuarios, Grupos y Unidades Organizativas
## Alcaldía de Valle Escondido

Antes de poder detectar a alguien usando credenciales robadas, primero hay que construir el terreno donde ese atacante se va a mover. Sin usuarios, sin departamentos y sin una estructura clara, ninguna regla de Wazuh ni ninguna política de seguridad tiene sobre qué actuar. Así que esta parte, aunque parezca "lo básico", es la base de todo lo demás.

---

## Las Unidades Organizativas

Una Unidad Organizativa (OU) es, en pocas palabras, una carpeta dentro de Active Directory. Nos sirve para agrupar a los usuarios según su departamento, y así poder aplicarles reglas distintas sin tener que tocar a todo el mundo cada vez. Si un día queremos que Finanzas tenga una política de contraseñas más estricta, la OU es justo lo que nos permite hacerlo sin afectar al resto.

Para la alcaldía armamos esta estructura:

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

Todo cuelga de una OU principal llamada **Alcaldia**, para mantener separados nuestros objetos de los que Windows crea por defecto. Y la OU **Grupos** está aparte de las de personas, porque los grupos de seguridad no deberían mezclarse con los usuarios.

### Cómo se crea una OU

1. Abre **Usuarios y equipos de Active Directory**.
2. Clic derecho sobre el dominio o la OU padre.
3. Ve a **Nuevo → Unidad organizativa**.

<img width="905" height="631" alt="image" src="https://github.com/user-attachments/assets/fc9ba2f8-f24c-4a15-a3d8-b8afee0eb30d" />


4. Escribe el nombre y confirma. Windows te va a preguntar si quieres proteger el contenedor contra borrado accidental, déjalo marcado.
5. Repite esto para las seis unidades.

Si no quieres hacerlo clic por clic, con PowerShell sale en segundos:

```powershell
New-ADOrganizationalUnit -Name "Alcaldia" -Path "DC=valleescondido,DC=local"
New-ADOrganizationalUnit -Name "Despacho_Alcalde" -Path "OU=Alcaldia,DC=valleescondido,DC=local"
New-ADOrganizationalUnit -Name "Equipos" -Path "OU=Alcaldia,DC=valleescondido,DC=local"
New-ADOrganizationalUnit -Name "Finanzas" -Path "OU=Alcaldia,DC=valleescondido,DC=local"
New-ADOrganizationalUnit -Name "Grupos" -Path "OU=Alcaldia,DC=valleescondido,DC=local"
New-ADOrganizationalUnit -Name "RRHH" -Path "OU=Alcaldia,DC=valleescondido,DC=local"
New-ADOrganizationalUnit -Name "TI" -Path "OU=Alcaldia,DC=valleescondido,DC=local"
```


## Los Grupos de Seguridad

Con las "oficinas" ya hechas, toca decidir los permisos de cada departamento. En lugar de dárselos a cada persona una por una, se los damos al grupo completo, y quien entre a ese grupo hereda esos permisos automáticamente. Menos trabajo y menos errores.

1. Dentro de la OU **Grupos**, clic derecho → **Nuevo → Grupo**.
2. Ponle nombre (por ejemplo, "GG_RRHH"), ámbito **Global**, categoría **Seguridad**, y confirma.

Por PowerShell:

```powershell
New-ADGroup -Name "GG_RRHH" -GroupScope Global -GroupCategory Security -Path "OU=Grupos,OU=Alcaldia,DC=valleescondido,DC=local"
New-ADGroup -Name "GG_Finanzas" -GroupScope Global -GroupCategory Security -Path "OU=Grupos,OU=Alcaldia,DC=valleescondido,DC=local"
New-ADGroup -Name "GG_TI" -GroupScope Global -GroupCategory Security -Path "OU=Grupos,OU=Alcaldia,DC=valleescondido,DC=local"
```

<img width="830" height="587" alt="image" src="https://github.com/user-attachments/assets/3cbadb88-df89-450d-9a93-ab18196b633b" />


---

## Los Usuarios

Aquí le damos identidad a cada funcionario ficticio de la alcaldía. Son justo estas cuentas las que, más adelante, el atacante simulado va a tratar de robar, así que vale la pena hacerlo bien.

Cada usuario se crea dentro de la OU de su propio departamento, nunca suelto en el contenedor genérico de Windows. Si por descuido metes a alguien de Finanzas en la OU de TI, cualquier política que apliques después a TI también le va a caer encima sin que lo hayas planeado.

1. Clic derecho sobre la OU del departamento (por ejemplo, Despacho_Alcalde) → **Nuevo → Usuario**.
2. Llena nombre, apellidos, nombre completo, y el nombre de inicio de sesión (por ejemplo, "arodriguez" para Ana Rodríguez).

<img width="546" height="467" alt="image" src="https://github.com/user-attachments/assets/57fc71a9-c30b-4da2-b6f1-ddaab14721d0" />


3. En la siguiente pantalla, pon una contraseña temporal y marca "El usuario debe cambiar la contraseña en el siguiente inicio de sesión". Esto no es un detalle menor, evita que una contraseña puesta por el administrador se quede como la contraseña permanente de esa cuenta.
4. Confirma y listo.

Para crear varios de una vez, mejor PowerShell:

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


## Asignar cada usuario a su grupo

Ya tenemos las oficinas, los carnets, y las personas. Solo falta entregarle a cada quien el suyo.

```powershell
Add-ADGroupMember -Identity "GG_RRHH" -Members "mgonzalez"
Add-ADGroupMember -Identity "GG_Finanzas" -Members "cpinto"
Add-ADGroupMember -Identity "GG_TI" -Members "pplata"
```

Para confirmar que quedó bien:

```powershell
Get-ADGroupMember -Identity "GG_RRHH"
Get-ADGroupMember -Identity "GG_Finanzas"
Get-ADGroupMember -Identity "GG_TI"
```
<img width="602" height="440" alt="image" src="https://github.com/user-attachments/assets/9ca29241-67fb-41cb-9960-1312c50c3383" />

<img width="745" height="526" alt="image" src="https://github.com/user-attachments/assets/d0ba3fe4-5029-4cdd-9e72-1fcda64e81ea" />

---

## Por qué esto importa

Gracias a esta estructura, más adelante el equipo va a poder escribir reglas de Wazuh del tipo "avísame si alguien de Finanzas entra a las 2 a.m." o "avísame si una cuenta que nunca estuvo en TI aparece de repente en Domain Admins". Sin esto ya organizado, esas reglas no tendrían ningún dato real sobre el cual trabajar.

## Siguiente paso

Con la identidad de la alcaldía ya armada, toca protegerla con las políticas de contraseñas, bloqueo de cuentas y auditoría avanzada. 
