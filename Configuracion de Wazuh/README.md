# Configuración de Wazuh (SIEM/XDR)

Documentación del despliegue de Wazuh 4.14 en Ubuntu 24.04, la creación de reglas personalizadas para eventos de Windows y la línea base de comportamiento (UEBA básico).

## 1. Requisitos

| Recurso | Mínimo |
|---|---|
| Sistema operativo | Ubuntu 22.04 o 24.04 (64 bits) |
| RAM | 4 GB (recomendado 8 GB) |
| CPU | 2 núcleos |
| Disco libre | 20 GB |
| Red | Acceso a internet y a la red del equipo Windows |

## 2. Preparación del sistema

```bash
sudo apt update
sudo apt install curl -y
free -h
nproc
df -h /
```

Los tres últimos comandos verifican RAM, CPU y espacio en disco.

## 3. Instalación de Wazuh (todo en uno)

Se instalan el indexer, el manager y el dashboard en un solo equipo.

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
head -n 1 wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

- `head -n 1` debe mostrar `#!/bin/bash`. Si muestra `<?xml`, la URL es incorrecta.
- Al terminar, el instalador muestra el usuario `admin` y su contraseña.

### Contraseña del dashboard

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

### Problemas encontrados y soluciones

| Problema | Causa | Solución |
|---|---|---|
| `Fallo temporal al resolver archive.ubuntu.com` | La VM no resolvía DNS | Configurar DNS manual (`8.8.8.8`, `1.1.1.1`) en `systemd-resolved` |
| `Esperando el bloqueo de caché ... unattended-upgr` | Actualizaciones automáticas usando dpkg | Esperar a que termine el proceso |
| `<?xml ... error sintáctico` al ejecutar el instalador | URL antigua `/4.x/` devolvía un XML de error | Usar la URL con versión: `/4.14/` |
| `Wazuh indexer installation failed` (`Caducó la conexión`) | Conexión lenta, apt agotó el tiempo | Descargar el `.deb` con `wget -c` y relanzar el instalador |

```bash
sudo wget -c --tries=0 --timeout=60 --waitretry=10 https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-indexer/wazuh-indexer_4.14.11-1_amd64.deb
```

## 4. Verificación de los servicios

```bash
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard --no-pager
sudo systemctl enable wazuh-indexer wazuh-manager wazuh-dashboard
curl -k -I https://localhost
```

Los tres servicios deben estar `active (running)`. Una respuesta `302` hacia `/app/login` indica que el dashboard funciona.

Acceso: `https://localhost` (o `https://IP_DEL_SERVIDOR`) con usuario `admin`. El certificado es autofirmado, por lo que el navegador mostrará una advertencia: **Avanzado → Continuar**.

Para evitar que `apt upgrade` actualice Wazuh por accidente:

```bash
sudo sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list
```

> <img width="1277" height="322" alt="image" src="https://github.com/user-attachments/assets/7a545c0c-e6f8-4a5a-bf28-f5c6dcb76ff4" />


## 5. Reglas personalizadas

Archivo: `/var/ossec/etc/rules/local_rules.xml` (IDs de 100000 en adelante).

```bash
sudo nano /var/ossec/etc/rules/local_rules.xml
```

| ID | Evento | Nivel | Descripción |
|---|---|---|---|
| 100001 | 4625 | 5 | Inicio de sesión fallido |
| 100002 | 4625 | 10 | 5 fallos en 2 minutos para el mismo usuario (fuerza bruta) |
| 100003 | 4624 tipo 10 | 3 | Inicio de sesión remoto (RDP) |
| 100004 | 4624 tipo 10 | 10 | RDP fuera de horario laboral |
| 100005 | 4720 | 8 | Cuenta de usuario creada |
| 100006 | 4728 / 4732 | 8 | Miembro agregado a un grupo |
| 100007 | 4728 / 4732 | 12 | Miembro agregado a un grupo privilegiado |
| 100008 | 4672 | 6 | Privilegios especiales asignados |
| 100009 | 4673 / 4674 | 7 | Uso de privilegios sensibles |
| 100010 | 4624 | 9 | UEBA: inicio de sesión desde un equipo no habitual |

```xml
<group name="windows,custom,">

<rule id="100001" level="5">
<if_group>windows</if_group>
<field name="win.system.eventID">^4625$</field>
<description>Windows: login fallido 4625 $(win.eventdata.targetUserName)</description>
</rule>

<rule id="100002" level="10" frequency="5" timeframe="120">
<if_matched_sid>100001</if_matched_sid>
<same_field>win.eventdata.targetUserName</same_field>
<description>Windows: 5 fallos en 2 min para $(win.eventdata.targetUserName)</description>
</rule>

<rule id="100003" level="3">
<if_group>windows</if_group>
<field name="win.system.eventID">^4624$</field>
<field name="win.eventdata.logonType">^10$</field>
<description>Windows: RDP 4624 tipo 10</description>
</rule>

<rule id="100004" level="10">
<if_sid>100003</if_sid>
<time>7 pm - 6:59 am</time>
<description>Windows: RDP fuera de horario $(win.eventdata.targetUserName)</description>
</rule>

<rule id="100005" level="8">
<if_group>windows</if_group>
<field name="win.system.eventID">^4720$</field>
<description>Windows: cuenta creada 4720 $(win.eventdata.targetUserName)</description>
</rule>

<rule id="100006" level="8">
<if_group>windows</if_group>
<field name="win.system.eventID">^4728$|^4732$</field>
<description>Windows: miembro agregado a grupo 4728/4732 $(win.eventdata.targetUserName)</description>
</rule>

<rule id="100007" level="12">
<if_sid>100006</if_sid>
<field name="win.eventdata.targetUserName" type="pcre2">(?i)^(administrators|administradores|domain admins|admins\. del dominio)$</field>
<description>Windows: miembro agregado a grupo PRIVILEGIADO $(win.eventdata.targetUserName)</description>
</rule>

<rule id="100008" level="6">
<if_group>windows</if_group>
<field name="win.system.eventID">^4672$</field>
<description>Windows: privilegios especiales 4672 $(win.eventdata.subjectUserName)</description>
</rule>

<rule id="100009" level="7">
<if_group>windows</if_group>
<field name="win.system.eventID">^4673$|^4674$</field>
<description>Windows: uso de privilegio sensible 4673/4674 $(win.eventdata.subjectUserName)</description>
</rule>

<rule id="100010" level="9">
<if_group>windows</if_group>
<field name="win.system.eventID">^4624$</field>
<field name="win.eventdata.logonType">^2$|^3$|^10$</field>
<list field="win.eventdata.workstationName" lookup="not_match_key">etc/lists/equipos_habituales</list>
<description>UEBA: login desde equipo no habitual $(win.eventdata.workstationName) usuario $(win.eventdata.targetUserName)</description>
</rule>

</group>
```

> **Nota:** Wazuh usa por defecto su propio motor de expresiones regulares, que no admite paréntesis de agrupación. Por eso la regla 100010 usa `^2$|^3$|^10$` en lugar de `^(2|3|10)$`. En la regla 100007 sí se pueden usar paréntesis porque declara `type="pcre2"`.

> <img width="1107" height="777" alt="image" src="https://github.com/user-attachments/assets/d0475da0-1471-47a2-9b6a-14ee87048e23" />


## 6. Línea base de comportamiento (UEBA básico)

Wazuh no incluye UEBA nativo. Se aproxima con dos mecanismos:

- **Horario habitual:** la opción `<time>` de la regla 100004.
- **Equipos habituales:** una lista CDB consultada por la regla 100010.

Lista de equipos (`/var/ossec/etc/lists/equipos_habituales`), una entrada por línea con `:` al final:

```
NOMBRE-EQUIPO-1:
NOMBRE-EQUIPO-2:
```

Registro de la lista en `ossec.conf` (dentro de `<ruleset>`):

```bash
sudo sed -i '/<ruleset>/a\    <list>etc/lists/equipos_habituales</list>' /var/ossec/etc/ossec.conf
sudo grep -n "equipos_habituales" /var/ossec/etc/ossec.conf
```

## 7. Validación y aplicación

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
```

La validación no debe mostrar líneas `ERROR` ni `CRITICAL`. Para probar una regla sin esperar eventos reales:

```bash
sudo /var/ossec/bin/wazuh-logtest
```

> <img width="713" height="155" alt="image" src="https://github.com/user-attachments/assets/ad3b5336-7286-4eaf-af6f-fce248d7e4bd" />


## 8. Conexión del agente Windows

### Requisitos en Windows

- Agente de Wazuh instalado (Agents → Deploy new agent → Windows).
- Auditoría avanzada activa (`secpol.msc`) con éxito y error en: *Logon*, *User Account Management*, *Security Group Management*, *Special Logon* y *Sensitive Privilege Use*.

### Requisitos de red

- Ambos equipos en la **misma subred**. Si la VM de Ubuntu usa un segundo adaptador en modo puente, la IP que debe usar el agente es la de ese adaptador.
- Puertos del manager: `1514/TCP` (eventos) y `1515/TCP` (registro).

```bash
ip -4 a show ens37
sudo ss -tlnp | grep -E "1514|1515"
```

Prueba desde Windows (PowerShell):

```powershell
Test-NetConnection IP_DEL_SERVIDOR -Port 1514
Restart-Service WazuhSvc
```

Comprobación en el servidor:

```bash
sudo /var/ossec/bin/agent_control -l
```

El agente debe aparecer con estado `Active`.

> <img width="675" height="86" alt="image" src="https://github.com/user-attachments/assets/4bda8868-2692-4ff7-8fdf-3733e0c73260" />


## 9. Pruebas de las reglas

En Windows (consola como administrador):

```
net user prueba Abc12345! /add
net localgroup administrators prueba /add
net user prueba /delete
```

Además, 5 intentos de inicio de sesión fallidos con el mismo usuario.

| Acción | Reglas esperadas |
|---|---|
| 5 logins fallidos seguidos | 100001, 100002 |
| Crear usuario `prueba` | 100005 |
| Agregarlo a Administradores | 100006, 100007 |
| Login desde un equipo fuera de la lista | 100010 |
| RDP fuera del horario definido | 100003, 100004 |

Alertas en vivo desde el servidor:

```bash
sudo tail -f /var/ossec/logs/alerts/alerts.json | grep 1000
```

En el dashboard: **Threat Hunting → Events**, rango *Last 15 minutes* y filtro `rule.id: 1000*`.

> <img width="1830" height="652" alt="image" src="https://github.com/user-attachments/assets/0d76d405-e6c3-49fb-947b-573cfe3f7623" />


## 10. Comandos de operación

| Comando | Propósito |
|---|---|
| `sudo systemctl status wazuh-manager` | Estado del manager |
| `sudo /var/ossec/bin/wazuh-analysisd -t` | Validar reglas y configuración |
| `sudo systemctl restart wazuh-manager` | Aplicar cambios |
| `sudo /var/ossec/bin/agent_control -l` | Listar agentes conectados |
| `sudo /var/ossec/bin/wazuh-logtest` | Probar reglas con eventos de ejemplo |
| `sudo tail -f /var/log/wazuh-install.log` | Revisar el log de instalación |
