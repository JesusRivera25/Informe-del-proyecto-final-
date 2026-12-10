# Introducción al Proyecto Final — Reto 6

## 1. ¿De qué trata este proyecto?

Este proyecto es el trabajo final de la asignatura **Técnicas de Seguridad Informática I (EID1067)** del ITSE. Nuestro equipo defiende, como si fuera un SOC contratado, a una alcaldía panameña ficticia: la **Alcaldía de Valle Escondido**.

El proyecto sigue la metodología de **Aprendizaje Basado en Retos (ABR)**, con tres fases: Involucrar, Investigar y Actuar. No es un ejercicio solo teórico: construimos un homelab funcional ("Istmo SOC"), simulamos un ataque real y documentamos toda la respuesta, desde la detección hasta el informe ejecutivo.

## 2. El caso: "Credenciales en venta"

> Un periodista local avisa a la alcaldía que en un foro se venden "accesos al sistema municipal". Dos días antes, varios funcionarios recibieron un SMS que suplantaba a Recursos Humanos con un enlace para "actualizar su planilla". El alcalde teme por los datos personales de los contribuyentes y por la obligación de reportar el incidente. Nadie sabe qué cuentas están comprometidas.

**Pregunta esencial:** ¿Cómo detectar que un atacante usa credenciales legítimas, cuando para el sistema "parece un empleado"?

Este es el núcleo del reto: un atacante con credenciales robadas no activa alarmas tradicionales, porque el sistema lo reconoce como un usuario válido. La defensa no puede basarse solo en bloquear accesos no autorizados; tiene que **observar comportamientos** — horarios inusuales, equipos no habituales, escaladas de privilegio repentinas — para distinguir a un empleado real de un impostor con llaves robadas.

## 3. ¿Por qué importa esto?

Las alcaldías y entidades públicas manejan datos personales de miles de ciudadanos: cédulas, direcciones, información tributaria. Un robo de credenciales no es solo un problema técnico, es:

- Una **obligación legal**: la Ley 81 de 2019 de Protección de Datos Personales de Panamá exige notificar incidentes que comprometan datos de los contribuyentes.
- Un **riesgo reputacional**: la confianza pública se pierde rápido y se recupera muy lento.
- Una **puerta de entrada**: una cuenta comprometida de un funcionario de bajo perfil puede escalar hasta Administrador de Dominio si no hay monitoreo de comportamiento.

## 4. Lo que vamos a construir

| Componente | Propósito |
|---|---|
| Active Directory (AD DS) en WIN-SRV22 | Gestionar identidades, unidades organizativas y políticas |
| 3 Políticas de Grupo (GPO) | Contraseñas robustas, bloqueo de cuentas, auditoría avanzada |
| Reglas en Wazuh | Detectar eventos 4625, 4624 (RDP fuera de horario), 4720, 4728/4732 |
| Línea base de comportamiento (UEBA básico) | Distinguir actividad normal de actividad anómala |
| Plan de concienciación | Reducir el riesgo humano, no solo el técnico |

## 5. Objetivo general del reto

Implementar controles técnicos y administrativos sobre la identidad en un dominio Active Directory, con monitoreo de comportamiento de usuarios y un programa de concienciación, para prevenir y detectar el abuso de credenciales.

---

# Módulo de Concienciación: "No todo el que entra con tu llave es de fiar"

*Material dirigido al personal de la Alcaldía de Valle Escondido — duración estimada: 5 minutos*

## ¿Por qué te hablamos de esto?

Porque el eslabón más débil de la seguridad informática casi nunca es la tecnología: eres tú. Un atacante con tu usuario y contraseña se ve, para el sistema, exactamente igual que tú.

## El caso real que inspira esta charla

Varios funcionarios de la alcaldía recibieron un SMS que parecía venir de Recursos Humanos, pidiendo "actualizar su planilla" con un enlace. Esto se llama **smishing** (phishing por SMS). Poco después, alguien ofrecía "accesos al sistema municipal" en un foro clandestino.

## Las 4 señales de alerta que debes conocer

1. **Urgencia falsa.** "Actualice ya o perderá acceso" es una táctica de presión, no un procedimiento normal de TI.
2. **Enlaces que no coinciden.** Antes de hacer clic, revisa si el enlace realmente apunta al dominio oficial de la alcaldía.
3. **Solicitudes de contraseña por SMS, correo o llamada.** Ningún departamento de TI legítimo te pedirá tu contraseña por estos medios.
4. **Mensajes fuera de horario o de remitentes inusuales.** Si RRHH nunca te escribe un sábado a las 11 p.m., sospecha.

## 3 hábitos que te protegen

- **Verifica antes de hacer clic.** Llama o escribe por un canal oficial distinto (no respondas al mismo mensaje) para confirmar si la solicitud es real.
- **Usa contraseñas únicas y largas.** No reutilices la misma contraseña del sistema municipal en otros servicios.
- **Reporta de inmediato.** Si ya diste clic o compartiste datos, avisa a TI al instante; minutos importan para contener un acceso indebido.

## Lo que el equipo de TI está haciendo por ti

- Monitoreamos inicios de sesión fuera de tu horario habitual.
- Alertamos si tu cuenta intenta acceder desde un equipo que no usas normalmente.
- Revisamos cualquier cambio de privilegios en el sistema, incluso los que parecen autorizados.

## Mensaje final

La tecnología detecta patrones extraños. Tú eres quien puede evitar que el patrón extraño empiece. **Si algo no se siente bien, repórtalo — no lo ignores.**

---

## Indicadores de éxito de esta capacidad

- % de funcionarios que completan la capacitación
- Resultado de un simulacro de phishing controlado (solo en laboratorio): tasa de clics antes y después de la charla
- Tiempo promedio de reporte de un correo o SMS sospechoso
