# Laboratorio · Implementación de una plataforma SIEM/XDR con Wazuh en cinco nodos

## 1. Portada académica

**Universidad Privada de Tacna**
Facultad de Ingeniería · Escuela Profesional de Ingeniería de Sistemas
Sistemas Operativos II · Estado verificado al 12 de diciembre de 2026

**Integrantes**

Edinson Oscar Luna Peña; Diego Fabrizio Andia Navarro; María José Coaguila Cáceres; Victoria Lavarello Vidaurre; Oscar Salas Cordero; Gustavo Vargas Calizaya.

Docente: Dr. Renzo Taco Coayla.

## 2. Introducción

El laboratorio estudió cómo distinguir eventos de cinco equipos Windows y Linux distribuidos en Azure. Para evaluar cada resultado se separaron tres observaciones distintas: la comunicación TCP, el estado comunicado por el Manager y la existencia de una alerta atribuible a un equipo. El caso del nodo 04 ilustra por qué se necesitan las tres. El equipo había enviado un evento de conexión y después apareció desconectado ([Anexo 49](../../evidencias/pruebas/PR-01/49-desconexion-transitoria-del-nodo-04.png) · [Anexo 50](../../evidencias/agentes/nodo04-windows11/50-sesion-tcp-del-agente-de-windows.png) · [Anexo 51](../../evidencias/pruebas/PR-01/51-verificacion-de-cuatro-agentes.png)).

El corte reconstruye una sesión documentada. Las consultas de la central se presentan en UTC cuando consta esa referencia. Se conserva la hora local de las vistas del Dashboard sin usarla para calcular latencias. Los comandos reproducidos son fragmentos históricos y omiten credenciales.

## 3. Objetivos

**General.** Evaluar la capacidad de la instalación para centralizar y atribuir eventos de seguridad de cinco máquinas virtuales.

**Específicos.** Comprobar los dos canales privados desde cada región, relacionar los nombres con los identificadores de agente, contrastar alertas con cambios de archivos y medir la variación de un control de configuración tras su corrección.

**Requisitos previos.** Laboratorio autorizado, cuota de cómputo y saldo en las tres regiones, acceso administrativo a las VM, consola Azure, cliente SSH y acceso al Dashboard. Para repetir las comprobaciones, registrar el agente y la zona horaria antes de comparar eventos.

## 4. Arquitectura y distribución

El plan de los manuales definía un servidor y cinco endpoints. En el despliegue se distribuyeron en tres regiones. El Agent recoge registros y cambios de archivos. El Manager analiza los eventos y aplica reglas. Filebeat transporta las alertas hacia el Indexer, que las almacena y permite consultarlas. El Dashboard permite filtrar y examinar cada resultado.

WAZUH-CENTRAL reúne los componentes de análisis, indexación y visualización. Los agentes se comunican con el Manager por la dirección privada 10.60.10.4. El identificador local 000 se excluye del total. El diagrama representa la conectividad documentada ([Anexo 1](../../evidencias/infraestructura-azure/01-ficha-de-wazuh-central.png) · [Anexo 44](../../evidencias/configuracion-redes/44-emparejamiento-con-central-us.png) · [Anexo 55](../../evidencias/configuracion-redes/55-emparejamiento-con-mexico-central.png) · [Anexo 53](../../evidencias/infraestructura-azure/53-inventario-de-las-seis-maquinas-del-proyecto.png)).

```text
East US · VNET-WAZUH-UPT
  NODO01 ── WAZUH-CENTRAL
                ├── Emparejamiento con Central US ── NODO02, NODO03, NODO04
                └── Emparejamiento con Mexico Central ── NODO05
```

## 5. Recursos de Azure

1. En Máquinas virtuales se identificaron las seis VM de RG-WAZUH-UPT en Azure for Students. Se contrastaron los inventarios anterior y posterior al alta del quinto nodo ([Anexo 40](../../evidencias/infraestructura-azure/40-inventario-anterior-al-quinto-nodo.png) · [Anexo 53](../../evidencias/infraestructura-azure/53-inventario-de-las-seis-maquinas-del-proyecto.png)).
2. En Propiedades se revisaron el tamaño D4s v4, los cuatro procesadores virtuales y los 16 GiB de la central. El apagado programado aparece habilitado en las propiedades documentadas de la central y del primer nodo ([Anexo 1](../../evidencias/infraestructura-azure/01-ficha-de-wazuh-central.png) · [Anexo 2](../../evidencias/infraestructura-azure/02-capacidad-y-apagado-programado.png) · [Anexo 14](../../evidencias/agentes/nodo01-windows-server/14-edicion-de-windows-server.png)).
3. Se utilizaron interfaces de red, discos de sistema, redes virtuales y la función Ejecutar comando. La evidencia no cuantifica el coste de operación.

El grupo RG-WAZUH-UPT ya figura en las fichas. No se documentó la pantalla de alta del grupo ni su región administrativa. Para controlar el gasto, revisar cuotas antes de aprovisionar, programar el apagado, comprobar la desasignación al terminar y revisar discos, IP y tráfico interregional facturables. El presupuesto académico no acredita el gasto real.

**Figura 1**

*Ficha de WAZUH-CENTRAL*

![Ficha de WAZUH-CENTRAL](../../evidencias/infraestructura-azure/01-ficha-de-wazuh-central.png)

*Nota.* Azure identifica la VM central en East US.
La ficha asocia Ubuntu y el tamaño D4s v4 al recurso.
Identificar el servidor antes de comparar tamaños.
Fuente del equipo · [Anexo 1](../../evidencias/infraestructura-azure/01-ficha-de-wazuh-central.png).

## 6. Creación de máquinas virtuales

La secuencia se reconstruye desde las fichas resultantes. No se conserva cada página del asistente de creación.

1. Se identificó el grupo del proyecto y se comprobó la central Ubuntu en East US. La ficha de Azure muestra el recurso en ejecución ([Anexo 1](../../evidencias/infraestructura-azure/01-ficha-de-wazuh-central.png) · [Anexo 7](../../evidencias/instalacion-wazuh-central/07-recursos-del-servidor-y-respuesta-http.png)).
2. Se incorporó el primer servidor Windows en la misma región. La imagen de origen acredita Windows Server 2022. La advertencia inicial del agente de VM de Azure es independiente del estado de WazuhSvc ([Anexo 13](../../evidencias/agentes/nodo01-windows-server/13-recurso-de-azure-del-nodo-01.png) · [Anexo 14](../../evidencias/agentes/nodo01-windows-server/14-edicion-de-windows-server.png) · [Anexo 21](../../evidencias/agentes/nodo01-windows-server/21-servicio-del-primer-nodo-en-ejecucion.png)).
3. Se incorporaron dos VM Linux y una Windows en Central US. La identificación dentro de los sistemas permitió distinguir Ubuntu de AlmaLinux ([Anexo 40](../../evidencias/infraestructura-azure/40-inventario-anterior-al-quinto-nodo.png) · [Anexo 41](../../evidencias/agentes/nodo02-ubuntu/41-diagnostico-de-ubuntu.png) · [Anexo 42](../../evidencias/agentes/nodo03-almalinux/42-diagnostico-de-almalinux.png) · [Anexo 47](../../evidencias/agentes/nodo04-windows11/47-instalacion-msi-en-windows.png)).
4. El último inventario incluye una VM Linux adicional en Mexico Central. La terminal identifica Debian 12 ([Anexo 53](../../evidencias/infraestructura-azure/53-inventario-de-las-seis-maquinas-del-proyecto.png) · [Anexo 54](../../evidencias/agentes/nodo05-debian/54-diagnostico-de-debian.png)). Se omiten opciones de autenticación, cuotas y parámetros de disco no demostrados.

En el inventario final ([Anexo 53](../../evidencias/infraestructura-azure/53-inventario-de-las-seis-maquinas-del-proyecto.png)) se adoptaron tamaños distintos para la central y los endpoints. La central concentra cuatro servicios. Los tamaños reflejan la selección observada, sin pruebas comparativas de rendimiento.

| VM | Tamaño |
|---|---|
| CENTRAL | Standard_D4s_v4 |
| 01 | Standard_D2as_v4 |
| 02 y 03 | Standard_D2s_v4 |
| 04 | Standard_D2_v4 |
| 05 | Standard_B2ats_v2 |

En la revisión de 004 se eligió un SSD estándar de 128 GiB y subnet-nodos sin NSG propio de NIC ([Anexo 75](../../evidencias/infraestructura-azure/75-disco-y-red-del-nodo-04.png)). En 005 se seleccionó 10.63.20.0/24 con NSG básico y sin puertos públicos entrantes en el formulario ([Anexo 76](../../evidencias/infraestructura-azure/76-subred-de-mexico-central.png)). Verificar las reglas efectivas antes de reproducir estas opciones. No se extrapolan los discos a las demás VM.

**Figura 2**

*Disco y red del nodo 04*

![Disco y red del nodo 04](../../evidencias/infraestructura-azure/75-disco-y-red-del-nodo-04.png)

*Nota.* El resumen especifica SSD estándar administrado de 128 GiB. La NIC figura sin NSG propio. La vista previa exige contrastar las reglas de subred.
Comparar el asistente con el inventario final de Azure.
Fuente del equipo · [Anexo 75](../../evidencias/infraestructura-azure/75-disco-y-red-del-nodo-04.png).

**Figura 3**

*Subred de Mexico Central*

![Subred de Mexico Central](../../evidencias/infraestructura-azure/76-subred-de-mexico-central.png)

*Nota.* El asistente muestra subnet-nodos y 10.63.20.0/24. Se eligió NSG básico sin puertos públicos de entrada. Esta selección precede al alta.
Comparar el asistente con el inventario final de Azure.
Fuente del equipo · [Anexo 76](../../evidencias/infraestructura-azure/76-subred-de-mexico-central.png).

**Figura 4**

*Inventario de las seis máquinas del proyecto*

![Inventario de las seis máquinas del proyecto](../../evidencias/infraestructura-azure/53-inventario-de-las-seis-maquinas-del-proyecto.png)

*Nota.* Azure muestra la central y los cinco nodos en ejecución.
El nodo 05 se identifica en Mexico Central.
Comparar el asistente con el inventario final de Azure.
Fuente del equipo · [Anexo 53](../../evidencias/infraestructura-azure/53-inventario-de-las-seis-maquinas-del-proyecto.png).

## 7. Redes, subredes y grupos de seguridad

1. Se contrastaron la red VNET-WAZUH-UPT (10.60.0.0/16), la subred de la central y subnet-nodos. El primer nodo usó 10.60.20.4. La prueba de PowerShell mostró comunicación con 10.60.10.4 ([Anexo 1](../../evidencias/infraestructura-azure/01-ficha-de-wazuh-central.png) · [Anexo 13](../../evidencias/agentes/nodo01-windows-server/13-recurso-de-azure-del-nodo-01.png) · [Anexo 16](../../evidencias/agentes/nodo01-windows-server/16-comprobacion-privada-desde-powershell.png)).
2. En VNET-WAZUH-CENTRALUS (10.62.0.0/16), los nodos 02 a 04 usaron 10.62.20.4, .5 y .6. En vnet-mexicocentral-3 (10.63.0.0/16), el nodo 05 usó 10.63.20.4. Se comprobaron los extremos desde cada máquina ([Anexo 41](../../evidencias/agentes/nodo02-ubuntu/41-diagnostico-de-ubuntu.png) · [Anexo 42](../../evidencias/agentes/nodo03-almalinux/42-diagnostico-de-almalinux.png) · [Anexo 43](../../evidencias/agentes/nodo04-windows11/43-diagnostico-tcp-del-nodo-04.png) · [Anexo 54](../../evidencias/agentes/nodo05-debian/54-diagnostico-de-debian.png)).
3. Para valorar los grupos de seguridad de red (NSG) se distinguió la prueba de alcance de la auditoría de reglas. Los resultados TCP no revelan la prioridad, origen ni asociación de cada regla. No existe exportación suficiente para certificar las reglas efectivas o el aislamiento público.

## 8. Conectividad interregional

1. Se registraron los fallos en ambos puertos antes de intervenir. La respuesta HTTP del repositorio en Ubuntu y Debian permitió separar la descarga del acceso al Manager ([Anexo 41](../../evidencias/agentes/nodo02-ubuntu/41-diagnostico-de-ubuntu.png) · [Anexo 54](../../evidencias/agentes/nodo05-debian/54-diagnostico-de-debian.png)).
2. En Azure → Redes virtuales → Emparejamientos se eligió la red de la central como destino de cada enlace regional. Se autorizó acceso bidireccional. Central US muestra Connected. La vista de México aún está vacía. Su conectividad posterior se comprueba en el anexo 56 ([Anexo 44](../../evidencias/configuracion-redes/44-emparejamiento-con-central-us.png) · [Anexo 55](../../evidencias/configuracion-redes/55-emparejamiento-con-mexico-central.png)).
3. Se repitió la prueba desde los cuatro equipos. El puerto 1515 correspondió al registro y el 1514 a la comunicación. Ambos respondieron en las salidas posteriores ([Anexo 45](../../evidencias/agentes/nodo02-ubuntu/45-instalacion-deb-en-ubuntu.png) · [Anexo 46](../../evidencias/agentes/nodo03-almalinux/46-instalacion-rpm-en-almalinux.png) · [Anexo 47](../../evidencias/agentes/nodo04-windows11/47-instalacion-msi-en-windows.png) · [Anexo 56](../../evidencias/agentes/nodo05-debian/56-instalacion-verificada-en-debian.png)).

**Figura 5**

*Emparejamiento con Central US*

![Emparejamiento con Central US](../../evidencias/configuracion-redes/44-emparejamiento-con-central-us.png)

*Nota.* Azure presenta CENTRALUS-a-UPT sincronizado y Connected.
Las pruebas posteriores comprueban el tráfico de aplicación.
Contrastar el enlace regional con las pruebas desde los endpoints.
Fuente del equipo · [Anexo 44](../../evidencias/configuracion-redes/44-emparejamiento-con-central-us.png).

## 9. Instalación central

1. Se comprobó el acceso SSH y se abrió una sesión de Ubuntu tras el fallo TCP y el cierre inicial. No se dispone de evidencia que identifique la causa exacta ([Anexo 3](../../evidencias/configuracion-redes/03-fallo-inicial-de-tcp-22.png) · [Anexo 4](../../evidencias/configuracion-redes/04-verificacion-de-confianza-ssh.png) · [Anexo 5](../../evidencias/configuracion-redes/05-cierre-de-la-conexion-ssh.png) · [Anexo 6](../../evidencias/instalacion-wazuh-central/06-bienvenida-de-ubuntu.png)).
2. Se revisaron recursos y dependencias. Frente a la respuesta 403 inicial se consultó la ruta específica del asistente con `curl -IL --connect-timeout 10 https://packages.wazuh.com/4.14/wazuh-install.sh`. Se obtuvo HTTP 200 ([Anexo 7](../../evidencias/instalacion-wazuh-central/07-recursos-del-servidor-y-respuesta-http.png) · [Anexo 8](../../evidencias/instalacion-wazuh-central/08-dependencias-y-disponibilidad-del-asistente.png)).
3. El registro del asistente muestra la generación de certificados, la preparación del indexador y después la instalación del Manager, Filebeat y Dashboard. Se excluyeron las credenciales emitidas. No se reconstruyen opciones de invocación que no aparecen en el registro ([Anexo 9](../../evidencias/instalacion-wazuh-central/09-instalacion-de-los-componentes-centrales.png)).
4. Se contrastaron las cuatro respuestas de servicio con los nombres de procesos y la redirección de acceso web ([Anexo 10](../../evidencias/instalacion-wazuh-central/10-consulta-inicial-de-cuatro-servicios.png) · [Anexo 11](../../evidencias/instalacion-wazuh-central/11-servicios-identificados-y-escucha-tcp.png)).

**Figura 6**

*Instalación de los componentes centrales*

![Instalación de los componentes centrales](../../evidencias/instalacion-wazuh-central/09-instalacion-de-los-componentes-centrales.png)

*Nota.* El asistente registra certificados y arranque del indexador, Manager, Filebeat y Dashboard.
Se excluyó la sección de credenciales del instalador.
Comprobar la instalación central y la escucha de servicios.
Fuente del equipo · [Anexo 9](../../evidencias/instalacion-wazuh-central/09-instalacion-de-los-componentes-centrales.png).

**Figura 7**

*Servicios identificados y escucha TCP*

![Servicios identificados y escucha TCP](../../evidencias/instalacion-wazuh-central/11-servicios-identificados-y-escucha-tcp.png)

*Nota.* Manager, Indexer, Dashboard y Filebeat aparecen activos.
Se distinguen 1514 y 1515 y la redirección HTTP 302 a la pantalla de acceso.
Comprobar la instalación central y la escucha de servicios.
Fuente del equipo · [Anexo 11](../../evidencias/instalacion-wazuh-central/11-servicios-identificados-y-escucha-tcp.png).

## 10. Instalación y registro de agentes

1. En Endpoints se revisó la lista inicial, se corrigieron las entradas rechazadas por el formulario y se obtuvieron instrucciones de PowerShell para el nodo 01 ([Anexo 17](../../evidencias/dashboard/17-lista-inicial-de-endpoints.png) · [Anexo 18](../../evidencias/agentes/nodo01-windows-server/18-validacion-del-formulario-de-despliegue.png) · [Anexo 19](../../evidencias/agentes/nodo01-windows-server/19-instrucciones-de-instalacion-para-windows.png)).
2. Se ajustó la lista de argumentos del MSI y se verificó `Get-Service WazuhSvc`. En la central se consultó `/var/ossec/bin/agent_control -l`. El agente 001 también apareció en el Dashboard ([Anexo 20](../../evidencias/agentes/nodo01-windows-server/20-error-de-argumentos-del-instalador.png) · [Anexo 21](../../evidencias/agentes/nodo01-windows-server/21-servicio-del-primer-nodo-en-ejecucion.png) · [Anexo 22](../../evidencias/agentes/nodo01-windows-server/22-consulta-del-manager-en-el-entorno-incorrecto.png) · [Anexo 23](../../evidencias/pruebas/PR-01/23-registro-del-agente-001.png) · [Anexo 24](../../evidencias/dashboard/24-primer-agente-visible-en-el-dashboard.png)).
3. En Azure → Ejecutar comando → RunShellScript se utilizaron paquetes del fabricante. En Ubuntu y Debian se empleó `dpkg -i ./agent.deb` y en AlmaLinux `rpm -i ./agent.rpm`, con la dirección privada en WAZUH_MANAGER y el nombre único en WAZUH_AGENT_NAME. Se inició el servicio con `systemctl enable --now wazuh-agent` ([Anexo 45](../../evidencias/agentes/nodo02-ubuntu/45-instalacion-deb-en-ubuntu.png) · [Anexo 46](../../evidencias/agentes/nodo03-almalinux/46-instalacion-rpm-en-almalinux.png) · [Anexo 56](../../evidencias/agentes/nodo05-debian/56-instalacion-verificada-en-debian.png)).
4. La advertencia NOKEY del RPM motivó comparar su SHA-512 con la suma publicada. Debian validó el archivo antes de instalarlo. En Windows 04 se verificó la firma del MSI, se ejecutó msiexec y se obtuvo el código 0 ([Anexo 48](../../evidencias/agentes/nodo03-almalinux/48-comprobacion-sha-512-del-rpm.png) · [Anexo 56](../../evidencias/agentes/nodo05-debian/56-instalacion-verificada-en-debian.png) · [Anexo 47](../../evidencias/agentes/nodo04-windows11/47-instalacion-msi-en-windows.png)).

**Figura 8**

*Servicio del primer nodo en ejecución*

![Servicio del primer nodo en ejecución](../../evidencias/agentes/nodo01-windows-server/21-servicio-del-primer-nodo-en-ejecucion.png)

*Nota.* Azure devuelve Running para WazuhSvc tras corregir la instalación.
La respuesta corresponde al servicio local.
Relacionar el servicio o instalador con el alta posterior en PR-01.
Fuente del equipo · [Anexo 21](../../evidencias/agentes/nodo01-windows-server/21-servicio-del-primer-nodo-en-ejecucion.png).

**Figura 9**

*Instalación DEB en Ubuntu*

![Instalación DEB en Ubuntu](../../evidencias/agentes/nodo02-ubuntu/45-instalacion-deb-en-ubuntu.png)

*Nota.* Ambas conexiones TCP responden y dpkg configura el agente 4.14.11.
El servicio figura activo en el nodo 02.
Relacionar el servicio o instalador con el alta posterior en PR-01.
Fuente del equipo · [Anexo 45](../../evidencias/agentes/nodo02-ubuntu/45-instalacion-deb-en-ubuntu.png).

**Figura 10**

*Instalación RPM en AlmaLinux*

![Instalación RPM en AlmaLinux](../../evidencias/agentes/nodo03-almalinux/46-instalacion-rpm-en-almalinux.png)

*Nota.* El servicio queda activo y la salida conserva el aviso NOKEY.
El aviso motivó una verificación posterior del archivo.
Relacionar el servicio o instalador con el alta posterior en PR-01.
Fuente del equipo · [Anexo 46](../../evidencias/agentes/nodo03-almalinux/46-instalacion-rpm-en-almalinux.png).

**Figura 11**

*Instalación MSI en Windows*

![Instalación MSI en Windows](../../evidencias/agentes/nodo04-windows11/47-instalacion-msi-en-windows.png)

*Nota.* El instalador devuelve código 0 y WazuhSvc aparece en ejecución.
Los dos puertos privados responden desde el nodo 04.
Relacionar el servicio o instalador con el alta posterior en PR-01.
Fuente del equipo · [Anexo 47](../../evidencias/agentes/nodo04-windows11/47-instalacion-msi-en-windows.png).

**Figura 12**

*Instalación verificada en Debian*

![Instalación verificada en Debian](../../evidencias/agentes/nodo05-debian/56-instalacion-verificada-en-debian.png)

*Nota.* La suma del paquete DEB coincide y los dos puertos responden.
La salida confirma la instalación y el servicio activo.
Relacionar el servicio o instalador con el alta posterior en PR-01.
Fuente del equipo · [Anexo 56](../../evidencias/agentes/nodo05-debian/56-instalacion-verificada-en-debian.png).

## 11. Servicios y conectividad

1. En Windows se usaron `Test-NetConnection 10.60.10.4 -Port 1514` y la comprobación equivalente para 1515. La ejecución previa en Bash produjo un error de intérprete ([Anexo 15](../../evidencias/configuracion-redes/15-incompatibilidad-del-interprete-bash.png) · [Anexo 16](../../evidencias/agentes/nodo01-windows-server/16-comprobacion-privada-desde-powershell.png)).
2. Se contrastaron el servicio local, la conexión establecida y el recuento central después de la desconexión de 004 ([Anexo 49](../../evidencias/pruebas/PR-01/49-desconexion-transitoria-del-nodo-04.png) · [Anexo 50](../../evidencias/agentes/nodo04-windows11/50-sesion-tcp-del-agente-de-windows.png) · [Anexo 51](../../evidencias/pruebas/PR-01/51-verificacion-de-cuatro-agentes.png)).
3. Se repitió la lectura cuando 005 figuraba Pending. La consulta final distinguió cinco agentes Active, con cinco registros 501 en `/var/ossec/logs/alerts/alerts.json`. Se cumplió el criterio numérico de PR-01 desde el Manager. Falta la captura simultánea del panel de agentes ([Anexo 57](../../evidencias/pruebas/PR-01/57-registro-pendiente-del-quinto-agente.png) · [Anexo 58](../../evidencias/pruebas/PR-01/58-cinco-agentes-activos-en-el-manager.png)).

## 12. Acceso al Dashboard

Un túnel SSH permite reenviar un puerto local a la interfaz web remota a través de una sesión autenticada. Ante el rechazo en 8443 ([Anexo 77](../../evidencias/acceso-seguro-dashboard/77-rechazo-local-del-dashboard.png)), comprobar la sesión y el puerto local. No se recuperó la línea de apertura del túnel ni la correspondencia exacta de extremos.

1. Se comprobó la respuesta 302 de la aplicación y se consultó el Dashboard por el extremo local `https://127.0.0.1:8443` de la sesión del laboratorio ([Anexo 11](../../evidencias/instalacion-wazuh-central/11-servicios-identificados-y-escucha-tcp.png) · [Anexo 12](../../evidencias/dashboard/12-vista-general-del-dashboard.png)).
2. En Endpoints se identificó el equipo 001 y en Threat Hunting se filtraron sus eventos. Overview muestra un agente en el corte individual ([Anexo 24](../../evidencias/dashboard/24-primer-agente-visible-en-el-dashboard.png) · [Anexo 25](../../evidencias/dashboard/25-consulta-de-eventos-del-agente-001.png) · [Anexo 52](../../evidencias/dashboard/52-resumen-con-un-agente-activo.png)).
3. El navegador mostraba una advertencia de confianza. Queda por verificar la cadena TLS y la identidad del destino. La ruta local por sí sola no acredita cómo se estableció el túnel. Se recomienda documentar el mecanismo de acceso y validar el certificado antes de una nueva sesión.

**Figura 13**

*Rechazo local del Dashboard*

![Rechazo local del Dashboard](../../evidencias/acceso-seguro-dashboard/77-rechazo-local-del-dashboard.png)

*Nota.* El navegador recibe un rechazo en el puerto local 8443. El fallo afecta a esta sesión. Revisar primero el extremo local antes de atribuirlo al Manager.
Distinguir las sesiones de acceso según la respuesta del navegador.
Fuente del equipo · [Anexo 77](../../evidencias/acceso-seguro-dashboard/77-rechazo-local-del-dashboard.png).

**Figura 14**

*Vista general del Dashboard*

![Vista general del Dashboard](../../evidencias/dashboard/12-vista-general-del-dashboard.png)

*Nota.* Overview presenta el resumen de agentes y módulos de seguridad.
Esta vista inicial precede al registro del primer equipo.
Distinguir las sesiones de acceso según la respuesta del navegador.
Fuente del equipo · [Anexo 12](../../evidencias/dashboard/12-vista-general-del-dashboard.png).

## 13. Matriz final y prácticas guiadas

[Protocolo inicial](../pdf/05_Matriz_Pruebas_y_Evidencias.pdf) · [Bitácora](../../evidencias/bitacora.csv)

| Prueba | Equipo | Estado | Resultado | Evidencia |
|---|---|---|---|---|
| PR-01 | 001–005 | Ejecutada y validada | Cinco activos, cero desconectados y cinco eventos 501. Agentes v4.14.11. | [Anexo 58](../../evidencias/pruebas/PR-01/58-cinco-agentes-activos-en-el-manager.png) · [Anexo 78](../../evidencias/pruebas/PR-01/78-resumen-de-agentes-activos.png) · [Anexo 79](../../evidencias/pruebas/PR-01/79-identidades-y-versiones-del-grupo.png) |
| PR-02 | 002 | Ejecutada con observaciones | Usuario inexistente desde 127.0.0.1 y regla 5710, nivel 5. | [Anexo 80](../../evidencias/pruebas/PR-02/80-rechazo-ssh-en-ubuntu.png) · [Anexo 81](../../evidencias/pruebas/PR-02/81-clasificacion-ssh-en-threat-hunting.png) |
| PR-03 | 001 | Ejecutada y validada | Dos filas 4625, regla 60122 de nivel 5 y tipo 3. | [Anexo 82](../../evidencias/pruebas/PR-03/82-credenciales-ficticias-rechazadas.png) · [Anexo 83](../../evidencias/pruebas/PR-03/83-eventos-de-red-en-windows.png) · [Anexo 84](../../evidencias/pruebas/PR-03/84-tipo-de-inicio-de-sesion-y-canal.png) |
| PR-04 | 002 | Ejecutada y validada | Evento modified sobre /opt/wazuh-pr04/control-pr04.txt, regla 550 de nivel 7. | [Anexo 85](../../evidencias/pruebas/PR-04/85-configuracion-de-syscheck-en-ubuntu.png) · [Anexo 86](../../evidencias/pruebas/PR-04/86-cambio-del-archivo-de-control.png) · [Anexo 87](../../evidencias/pruebas/PR-04/87-cambio-de-integridad-en-tiempo-real.png) |
| PR-05 | 002 | Ejecutada y validada | 279 controles, 114 aprobados, 123 fallidos y 42 no aplicables. Panel del 48 %. De 4824 registros, 30 críticos, 895 altos, 1332 medios, 300 bajos y 2267 pendientes de evaluación. | [Anexo 88](../../evidencias/pruebas/PR-05/88-evaluacion-cis-de-ubuntu.png) · [Anexo 89](../../evidencias/pruebas/PR-05/89-distribucion-por-severidad.png) · [Anexo 90](../../evidencias/pruebas/PR-05/90-inventario-de-ubuntu.png) · [Anexo 91](../../evidencias/pruebas/PR-05/91-identificador-y-paquete-del-kernel.png) · [Anexo 92](../../evidencias/pruebas/PR-05/92-puntuacion-del-registro-seleccionado.png) |

### PR-01 · Registro de agentes

**Objetivo.** Vincular cada alta con su identidad central.
**Equipo.** 001–005 del inventario 5+1.
**Requisitos.** Servicios iniciados y conexión privada.

1. Consultar `/var/ossec/bin/agent_control -l` en la central.
2. Abrir Overview y contrastar los ID en Endpoints.

**Resultado esperado.** Cinco agentes activos.
**Resultado real.** Cinco activos, cero desconectados y cinco eventos 501. Agentes v4.14.11.
**Evidencia.** [Anexo 58](../../evidencias/pruebas/PR-01/58-cinco-agentes-activos-en-el-manager.png) · [Anexo 78](../../evidencias/pruebas/PR-01/78-resumen-de-agentes-activos.png) · [Anexo 79](../../evidencias/pruebas/PR-01/79-identidades-y-versiones-del-grupo.png)

**Interpretación y conclusión.** El servidor 000 queda fuera del total. El corte valida el registro de los cinco equipos.


**Figura 15**

*Cinco agentes activos en el Manager*

![Cinco agentes activos en el Manager](../../evidencias/pruebas/PR-01/58-cinco-agentes-activos-en-el-manager.png)

*Nota.* La consulta enumera 001 a 005 en Active y separa al servidor local.
Se observan cinco eventos 501 con nombres y horas de conexión.
PR-01 · Vincular cada alta con su identidad central.
Fuente del equipo · [Anexo 58](../../evidencias/pruebas/PR-01/58-cinco-agentes-activos-en-el-manager.png).

**Figura 16**

*Resumen de agentes activos*

![Resumen de agentes activos](../../evidencias/pruebas/PR-01/78-resumen-de-agentes-activos.png)

*Nota.* Overview separa activos y desconectados. El recuento es cinco y cero. Las alertas agregadas abarcan una ventana distinta del instante de conexión.
PR-01 · Vincular cada alta con su identidad central.
Fuente del equipo · [Anexo 78](../../evidencias/pruebas/PR-01/78-resumen-de-agentes-activos.png).

**Figura 17**

*Identidades y versiones del grupo*

![Identidades y versiones del grupo](../../evidencias/pruebas/PR-01/79-identidades-y-versiones-del-grupo.png)

*Nota.* Cada fila vincula nombre, IP privada y sistema con un identificador. Los cinco agentes muestran v4.14.11. La fila 004 precisa la edición Pro de Windows 11.
PR-01 · Vincular cada alta con su identidad central.
Fuente del equipo · [Anexo 79](../../evidencias/pruebas/PR-01/79-identidades-y-versiones-del-grupo.png).

### PR-02 · Detección SSH

**Objetivo.** Identificar el rechazo de una cuenta inexistente.
**Equipo.** 002 del inventario 5+1.
**Requisitos.** Socket SSH activo y agente conectado.

1. Verificar el registro de la prueba local con pr02_usuario_inexistente en Ubuntu.
2. Contrastar la salida de `journalctl` con la fila de sshd en Threat Hunting.

**Resultado esperado.** Alerta SSH en menos de 5 s.
**Resultado real.** Usuario inexistente desde 127.0.0.1 y regla 5710, nivel 5.
**Evidencia.** [Anexo 80](../../evidencias/pruebas/PR-02/80-rechazo-ssh-en-ubuntu.png) · [Anexo 81](../../evidencias/pruebas/PR-02/81-clasificacion-ssh-en-threat-hunting.png)

**Interpretación y conclusión.** El registro del sistema distingue el intento real de la simulación con logger. La detección queda documentada. Faltan marcas sincronizadas para validar el umbral de cinco segundos.


**Figura 18**

*Rechazo SSH en Ubuntu*

![Rechazo SSH en Ubuntu](../../evidencias/pruebas/PR-02/80-rechazo-ssh-en-ubuntu.png)

*Nota.* El socket está activo y sshd registra Invalid user desde loopback. La cuenta es ficticia. El servicio del agente sigue activo tras el rechazo.
PR-02 · Identificar el rechazo de una cuenta inexistente.
Fuente del equipo · [Anexo 80](../../evidencias/pruebas/PR-02/80-rechazo-ssh-en-ubuntu.png).

**Figura 19**

*Clasificación SSH en Threat Hunting*

![Clasificación SSH en Threat Hunting](../../evidencias/pruebas/PR-02/81-clasificacion-ssh-en-threat-hunting.png)

*Nota.* La fila identifica al nodo 02 como origen. La descripción corresponde a una cuenta inexistente. La regla 5710 tiene nivel 5.
PR-02 · Identificar el rechazo de una cuenta inexistente.
Fuente del equipo · [Anexo 81](../../evidencias/pruebas/PR-02/81-clasificacion-ssh-en-threat-hunting.png).

### PR-03 · Rechazo RDP

**Objetivo.** Correlacionar el rechazo del cliente con Security.
**Equipo.** 001 del inventario 5+1.
**Requisitos.** Cliente de Escritorio remoto y registro de seguridad de Windows.

1. Observar el intento autorizado de la cuenta ficticia pr03_usuario_inexistente en el cliente RDP.
2. En Threat Hunting → Events seleccionar agente 001 y evento 4625. Abrir el documento y revisar usuario y logonType.

**Resultado esperado.** Evento RDP visible.
**Resultado real.** Dos filas 4625, regla 60122 de nivel 5 y tipo 3.
**Evidencia.** [Anexo 82](../../evidencias/pruebas/PR-03/82-credenciales-ficticias-rechazadas.png) · [Anexo 83](../../evidencias/pruebas/PR-03/83-eventos-de-red-en-windows.png) · [Anexo 84](../../evidencias/pruebas/PR-03/84-tipo-de-inicio-de-sesion-y-canal.png)

**Interpretación y conclusión.** El tipo 3 indica autenticación de red compatible con la fase previa a la sesión RDP. La atribución se apoya en el cliente y la cuenta de ensayo. El tipo por sí solo no identifica el protocolo. Se verificó el rechazo sin acreditar una sesión interactiva.


**Figura 20**

*Credenciales ficticias rechazadas*

![Credenciales ficticias rechazadas](../../evidencias/pruebas/PR-03/82-credenciales-ficticias-rechazadas.png)

*Nota.* El cliente muestra la cuenta de ensayo del nodo 01. El destino local corresponde a la vista del cliente. El rechazo impide completar la sesión.
PR-03 · Correlacionar el rechazo del cliente con Security.
Fuente del equipo · [Anexo 82](../../evidencias/pruebas/PR-03/82-credenciales-ficticias-rechazadas.png).

**Figura 21**

*Eventos de red en Windows*

![Eventos de red en Windows](../../evidencias/pruebas/PR-03/83-eventos-de-red-en-windows.png)

*Nota.* Los filtros limitan la consulta al agente 001 y al evento 4625. Ambas filas muestran 60122 de nivel 5. Dos filas no permiten deducir dos acciones manuales.
PR-03 · Correlacionar el rechazo del cliente con Security.
Fuente del equipo · [Anexo 83](../../evidencias/pruebas/PR-03/83-eventos-de-red-en-windows.png).

**Figura 22**

*Tipo de inicio de sesión y canal*

![Tipo de inicio de sesión y canal](../../evidencias/pruebas/PR-03/84-tipo-de-inicio-de-sesion-y-canal.png)

*Nota.* El documento identifica Security y el evento 4625. El tipo 3 describe autenticación de red. Se ocultó la estación personal de origen.
PR-03 · Correlacionar el rechazo del cliente con Security.
Fuente del equipo · [Anexo 84](../../evidencias/pruebas/PR-03/84-tipo-de-inicio-de-sesion-y-canal.png).

### PR-04 · Integridad de archivos

**Objetivo.** Atribuir un cambio de contenido al archivo vigilado.
**Equipo.** 002 del inventario 5+1.
**Requisitos.** Agente activo y directorio de control.

1. Revisar la configuración de syscheck en tiempo real para `/opt/wazuh-pr04` y el estado del agente tras reiniciarlo.
2. Añadir contenido a `control-pr04.txt` y contrastar la ruta en File Integrity Monitoring → Events.

**Resultado esperado.** Cambio FIM con ruta y fecha.
**Resultado real.** Evento modified sobre /opt/wazuh-pr04/control-pr04.txt, regla 550 de nivel 7.
**Evidencia.** [Anexo 85](../../evidencias/pruebas/PR-04/85-configuracion-de-syscheck-en-ubuntu.png) · [Anexo 86](../../evidencias/pruebas/PR-04/86-cambio-del-archivo-de-control.png) · [Anexo 87](../../evidencias/pruebas/PR-04/87-cambio-de-integridad-en-tiempo-real.png)

**Interpretación y conclusión.** La coincidencia de ruta y acción valida la detección del cambio. No identifica por sí sola al autor ni su intención.


**Figura 23**

*Configuración de syscheck en Ubuntu*

![Configuración de syscheck en Ubuntu](../../evidencias/pruebas/PR-04/85-configuracion-de-syscheck-en-ubuntu.png)

*Nota.* El panel asocia el procedimiento con el segundo nodo. Se revisa el agente tras ajustar la vigilancia. La confirmación requiere observar un cambio posterior.
PR-04 · Atribuir un cambio de contenido al archivo vigilado.
Fuente del equipo · [Anexo 85](../../evidencias/pruebas/PR-04/85-configuracion-de-syscheck-en-ubuntu.png).

**Figura 24**

*Cambio del archivo de control*

![Cambio del archivo de control](../../evidencias/pruebas/PR-04/86-cambio-del-archivo-de-control.png)

*Nota.* La ejecución modifica el archivo de la prueba PR-04. El panel permite cotejar su ruta con el evento. El resultado local debe verificarse en la consola central.
PR-04 · Atribuir un cambio de contenido al archivo vigilado.
Fuente del equipo · [Anexo 86](../../evidencias/pruebas/PR-04/86-cambio-del-archivo-de-control.png).

**Figura 25**

*Cambio de integridad en tiempo real*

![Cambio de integridad en tiempo real](../../evidencias/pruebas/PR-04/87-cambio-de-integridad-en-tiempo-real.png)

*Nota.* La ruta termina en control-pr04.txt. El campo syscheck.event indica modified. La clasificación es 550 de nivel 7.
PR-04 · Atribuir un cambio de contenido al archivo vigilado.
Fuente del equipo · [Anexo 87](../../evidencias/pruebas/PR-04/87-cambio-de-integridad-en-tiempo-real.png).

### PR-05 · SCA e inventario de vulnerabilidades

**Objetivo.** Distinguir configuración y exposición potencial.
**Equipo.** 002 del inventario 5+1.
**Requisitos.** Política CIS de Ubuntu 24.04 e inventario del agente.

1. En Configuration Assessment seleccionar 002 y leer controles por resultado.
2. En Vulnerability Detection consultar el mismo agente y abrir Inventory, paquete y puntuación.

**Resultado esperado.** Hallazgos SCA y vulnerabilidades visibles.
**Resultado real.** 279 controles, 114 aprobados, 123 fallidos y 42 no aplicables. Panel del 48 %. De 4824 registros, 30 críticos, 895 altos, 1332 medios, 300 bajos y 2267 pendientes de evaluación.
**Evidencia.** [Anexo 88](../../evidencias/pruebas/PR-05/88-evaluacion-cis-de-ubuntu.png) · [Anexo 89](../../evidencias/pruebas/PR-05/89-distribucion-por-severidad.png) · [Anexo 90](../../evidencias/pruebas/PR-05/90-inventario-de-ubuntu.png) · [Anexo 91](../../evidencias/pruebas/PR-05/91-identificador-y-paquete-del-kernel.png) · [Anexo 92](../../evidencias/pruebas/PR-05/92-puntuacion-del-registro-seleccionado.png)

**Interpretación y conclusión.** 114 de 237 controles aplicables explican el 48 %. El índice asocia CVE-2026-99990 con linux-image-7.0.0-1020-azure, severidad alta y CVSS 7.8. Se verificó la visibilidad del hallazgo. La identificación requiere contraste con el proveedor. Los registros pueden repetir CVE y no prueban explotación ni corrección.

**Figura 26**

*Evaluación CIS de Ubuntu*

![Evaluación CIS de Ubuntu](../../evidencias/pruebas/PR-05/88-evaluacion-cis-de-ubuntu.png)

*Nota.* La evaluación separa 114 controles aprobados y 123 fallidos. Otros 42 quedan fuera de aplicación. La consola muestra 48 %.
PR-05 · Distinguir configuración y exposición potencial.
Fuente del equipo · [Anexo 88](../../evidencias/pruebas/PR-05/88-evaluacion-cis-de-ubuntu.png).

**Figura 27**

*Distribución por severidad*

![Distribución por severidad](../../evidencias/pruebas/PR-05/89-distribucion-por-severidad.png)

*Nota.* La consulta del nodo 02 agrupa registros por gravedad. Hay 30 críticos y 895 altos. Los 2267 pendientes requieren evaluación independiente.
PR-05 · Distinguir configuración y exposición potencial.
Fuente del equipo · [Anexo 89](../../evidencias/pruebas/PR-05/89-distribucion-por-severidad.png).

**Figura 28**

*Inventario de Ubuntu*

![Inventario de Ubuntu](../../evidencias/pruebas/PR-05/90-inventario-de-ubuntu.png)

*Nota.* La tabla desglosa los registros del agente 002. El total de 4824 concuerda con la suma por severidad. Un identificador puede asociarse a varios paquetes.
PR-05 · Distinguir configuración y exposición potencial.
Fuente del equipo · [Anexo 90](../../evidencias/pruebas/PR-05/90-inventario-de-ubuntu.png).

**Figura 29**

*Identificador y paquete del kernel*

![Identificador y paquete del kernel](../../evidencias/pruebas/PR-05/91-identificador-y-paquete-del-kernel.png)

*Nota.* El detalle asocia CVE-2026-99990 a linux-image-7.0.0-1020-azure. Ubuntu figura como 24.04.5 LTS. La asociación procede del índice del laboratorio.
PR-05 · Distinguir configuración y exposición potencial.
Fuente del equipo · [Anexo 91](../../evidencias/pruebas/PR-05/91-identificador-y-paquete-del-kernel.png).

**Figura 30**

*Puntuación del registro seleccionado*

![Puntuación del registro seleccionado](../../evidencias/pruebas/PR-05/92-puntuacion-del-registro-seleccionado.png)

*Nota.* La vista de detalle muestra CVSS 3.1 y 7.8. La gravedad indicada es alta. La puntuación orienta la revisión del paquete.
PR-05 · Distinguir configuración y exposición potencial.
Fuente del equipo · [Anexo 92](../../evidencias/pruebas/PR-05/92-puntuacion-del-registro-seleccionado.png).

### Controles complementarios de SSH

1. En la central se usó `/var/ossec/bin/wazuh-logtest` para comprobar la clasificación de un mensaje SSH ([Anexo 59](../../evidencias/pruebas/PR-02/59-clasificacion-simulada-de-ssh.png)).
2. En el nodo 02 se emitieron con `logger` dos mensajes de laboratorio identificados por upt_sim_1220. Se localizaron las reglas 5710 (nivel 5) y 5902 (nivel 8) a las 12:20:49 UTC. No se crearon cuentas ni se ensayaron contraseñas ([Anexo 60](../../evidencias/pruebas/PR-02/60-emision-de-registros-sinteticos-en-ubuntu.png) · [Anexo 61](../../evidencias/pruebas/PR-02/61-alertas-recibidas-en-la-central.png)).
### Integridad de archivos

1. En el nodo 01 se preparó `C:\PruebaWazuh`, se respaldó ossec.conf y se configuraron realtime y check_all. El log confirmó la ruta ([Anexo 26](../../evidencias/pruebas/PR-04/26-preparacion-de-la-carpeta-de-windows.png) · [Anexo 27](../../evidencias/pruebas/PR-04/27-supervision-en-tiempo-real-de-windows.png)).
2. Se creó prueba_UPT.txt y se consultó `Get-FileHash`. En File Integrity Monitoring → Events se observaron 554, 550 y 553 a las 06:10:23, 06:18:38 y 06:21:39 del Dashboard ([Anexo 28](../../evidencias/pruebas/PR-04/28-creacion-del-archivo-de-windows.png) · [Anexo 29](../../evidencias/pruebas/PR-04/29-distribucion-de-la-alerta-de-creacion.png) · [Anexo 30](../../evidencias/pruebas/PR-04/30-alta-de-archivo-en-el-agente-001.png) · [Anexo 31](../../evidencias/pruebas/PR-04/31-variacion-de-integridad-en-windows.png) · [Anexo 32](../../evidencias/pruebas/PR-04/32-eliminacion-de-archivo-en-windows.png) · [Anexo 33](../../evidencias/pruebas/PR-04/33-secuencia-de-tres-eventos-en-windows.png)).
3. En el nodo 02 se comprobó que /etc estaba supervisado y se creó /etc/upt-fim-1230.txt. Se solicitó el análisis con `/var/ossec/bin/agent_control -r -u 002` desde la central ([Anexo 67](../../evidencias/pruebas/PR-04/67-politica-de-integridad-en-ubuntu.png) · [Anexo 68](../../evidencias/pruebas/PR-04/68-huella-inicial-del-archivo-de-linux.png) · [Anexo 69](../../evidencias/pruebas/PR-04/69-registro-de-creacion-en-linux.png)).
4. Se validó la huella previa, se añadió una línea y se compararon ambas salidas de `sha256sum`. La regla 550 apareció a las 12:32:35 UTC ([Anexo 70](../../evidencias/pruebas/PR-04/70-comparacion-de-huellas-en-linux.png) · [Anexo 71](../../evidencias/pruebas/PR-04/71-alerta-de-modificacion-en-linux.png)).
5. Se trasladó el archivo fuera de /etc conservando una copia recuperable. Las alertas 554 y 553 delimitan la presencia en esa ruta entre las 12:31:19 y las 12:33:40 UTC. La prueba Linux usó análisis solicitados, por lo que no se infiere detección instantánea ([Anexo 72](../../evidencias/pruebas/PR-04/72-traslado-recuperable-del-archivo.png) · [Anexo 73](../../evidencias/pruebas/PR-04/73-correlacion-de-integridad-en-ubuntu.png)).

### Evaluación SCA e inventario

1. En Configuration Assessment se seleccionó CIS Microsoft Windows Server 2022 Benchmark v2.0.0. Se cotejó el control 27003 con `net accounts` en 001 ([Anexo 34](../../evidencias/pruebas/PR-05/34-evaluacion-inicial-de-windows-server.png) · [Anexo 35](../../evidencias/pruebas/PR-05/35-consulta-de-directivas-locales.png) · [Anexo 36](../../evidencias/pruebas/PR-05/36-criterio-del-control-27003.png)).
2. Se ejecutó `net accounts /minpwlen:14` y se reinició el agente con `Restart-Service WazuhSvc`. El control pasó a Passed. El total pasó de 110 a 111 aprobados sobre 359, con 248 pendientes de corrección y 30 % mostrado ([Anexo 37](../../evidencias/pruebas/PR-05/37-aplicacion-de-la-longitud-minima.png) · [Anexo 38](../../evidencias/pruebas/PR-05/38-reinicio-del-servicio-del-agente.png) · [Anexo 39](../../evidencias/pruebas/PR-05/39-reevaluacion-del-control-27003.png)).
3. Se revisó el módulo y se agruparon los documentos del índice de vulnerabilidades por agente y gravedad. La búsqueda del día y el inventario tienen alcances distintos. El nodo 01 aportó dos paquetes a la consulta de software pero no tuvo fila en la agregación de vulnerabilidades ([Anexo 62](../../evidencias/pruebas/PR-05/62-estado-de-vulnerability-detection.png) · [Anexo 63](../../evidencias/pruebas/PR-05/63-inventario-por-gravedad-y-nodo.png) · [Anexo 74](../../evidencias/pruebas/PR-05/74-cobertura-del-inventario-de-software.png)).

### Ensayo complementario con Defender

Se verificó la protección local en 004. Se descargó la muestra de prueba EICAR sin ejecutarla y se solicitó un análisis manual. La primera consulta aún la mostraba activa. Los eventos 1116 y 1117 y la lectura final acreditan la detección y la acción local. El archivo dejó de estar presente. No se confirmó recepción en Wazuh ([Anexo 64](../../evidencias/pruebas/defender/64-estado-previo-de-microsoft-defender.png) · [Anexo 65](../../evidencias/pruebas/defender/65-deteccion-de-la-muestra-eicar.png) · [Anexo 66](../../evidencias/pruebas/defender/66-resultado-final-de-defender.png)).

**Figura 31**

*Secuencia de tres eventos en Windows*

![Secuencia de tres eventos en Windows](../../evidencias/pruebas/PR-04/33-secuencia-de-tres-eventos-en-windows.png)

*Nota.* La vista conjunta contiene tres registros para una misma ruta.
Ordenados por hora describen creación, modificación y eliminación.
Comparar la evidencia complementaria de Windows con las pruebas del nodo 02.
Fuente del equipo · [Anexo 33](../../evidencias/pruebas/PR-04/33-secuencia-de-tres-eventos-en-windows.png).

**Figura 32**

*Reevaluación del control 27003*

![Reevaluación del control 27003](../../evidencias/pruebas/PR-05/39-reevaluacion-del-control-27003.png)

*Nota.* El control aparece aprobado y el total asciende a 111 de 359.
Persisten 248 incumplimientos y el panel muestra 30 %.
Comparar la evidencia complementaria de Windows con las pruebas del nodo 02.
Fuente del equipo · [Anexo 39](../../evidencias/pruebas/PR-05/39-reevaluacion-del-control-27003.png).

## 14. Problemas y soluciones

| Incidencia | Respuesta y límite |
|---|---|
| Acceso SSH y HTTP inicial | Se documentó la sesión posterior y la respuesta de la ruta de instalación. Se desconoce la causa exacta del cierre SSH. |
| Bash, PowerShell y argumentos del MSI | Se usó el intérprete del sistema y se separó la consulta de Linux del arranque de Windows. |
| Puertos privados inaccesibles | Se gestionaron dos enlaces privados y se repitieron las pruebas TCP. |
| NOKEY y estados transitorios | Se contrastó el resumen SHA-512 y se volvió a consultar el estado central. |
| Falta de syscheck_control | Se solicitó el análisis desde agent_control. La secuencia final registra las tres reglas. |
| Lectura temporalmente bloqueada del inventario | La repetición con mayor espera devolvió los cinco recuentos de software. |

## 15. Estado por equipo

| Máquina | Sistema operativo | Región de Azure | Función | Despliegue | Agente | Última evidencia disponible por alcance | Observación |
|---|---|---|---|---|---|---|---|
| WAZUH-CENTRAL | Ubuntu 24.04 LTS | East US | Manager, Indexer, Dashboard y Filebeat | VM observada | Local 000 | [Anexo 11](../../evidencias/instalacion-wazuh-central/11-servicios-identificados-y-escucha-tcp.png) · [Anexo 74](../../evidencias/pruebas/PR-05/74-cobertura-del-inventario-de-software.png) | Consulta central de inventario |
| WAZUH-NODO01 | Windows Server 2022 | East US | Endpoint 001 | VM observada | Instalado | [Anexo 39](../../evidencias/pruebas/PR-05/39-reevaluacion-del-control-27003.png) · [Anexo 74](../../evidencias/pruebas/PR-05/74-cobertura-del-inventario-de-software.png) | Active en consulta individual. Dos paquetes inventariados |
| WAZUH-NODO02 | Ubuntu 24.04 | Central US | Endpoint 002 | VM observada | Instalado | [Anexo 73](../../evidencias/pruebas/PR-04/73-correlacion-de-integridad-en-ubuntu.png) · [Anexo 74](../../evidencias/pruebas/PR-05/74-cobertura-del-inventario-de-software.png) | SSH, FIM y evaluación CIS |
| WAZUH-NODO03 | AlmaLinux 9.9 | Central US | Endpoint 003 | VM observada | Instalado | [Anexo 48](../../evidencias/agentes/nodo03-almalinux/48-comprobacion-sha-512-del-rpm.png) · [Anexo 74](../../evidencias/pruebas/PR-05/74-cobertura-del-inventario-de-software.png) | Suma del RPM comprobada después de instalar |
| WAZUH-NODO04 | Windows 11 Pro | Central US | Endpoint 004 | VM observada | Instalado | [Anexo 66](../../evidencias/pruebas/defender/66-resultado-final-de-defender.png) · [Anexo 74](../../evidencias/pruebas/PR-05/74-cobertura-del-inventario-de-software.png) | Defender verificado localmente |
| WAZUH-NODO05 | Debian 12 | Mexico Central | Endpoint 005 | VM observada | Instalado | [Anexo 58](../../evidencias/pruebas/PR-01/58-cinco-agentes-activos-en-el-manager.png) · [Anexo 74](../../evidencias/pruebas/PR-05/74-cobertura-del-inventario-de-software.png) | Pasó de Pending a Active en el corte central |

## 16. Resultados cuantitativos

La [Anexo 63](../../evidencias/pruebas/PR-05/63-inventario-por-gravedad-y-nodo.png) permite reconstruir la distribución. Los totales son registros indexados, no CVE únicos ni incidentes confirmados. Se mantiene separada la categoría sin gravedad informada.

| Nodo | Crítica | Alta | Media | Baja | Sin clasificar | Total |
|---|---:|---:|---:|---:|---:|---:|
| 02 | 30 | 895 | 1332 | 300 | 2267 | 4824 |
| 03 | 6 | 200 | 65 | 0 | 0 | 271 |
| 04 | 0 | 0 | 1 | 0 | 0 | 1 |
| 05 | 25 | 185 | 30 | 8 | 533 | 781 |
| **Total** | **61** | **1280** | **1428** | **308** | **2800** | **5877** |

## 17. Conclusiones

El Manager distinguió los cinco equipos en una misma consulta. La prueba FIM vinculó cambios de contenido con rutas y marcas temporales de dos sistemas operativos. La reevaluación de una directiva confirmó una mejora puntual. Estos resultados no acreditan disponibilidad continua, una respuesta automática ante ataques ni cobertura completa de vulnerabilidades.

## 18. Recomendaciones

1. Documentar las reglas efectivas de red y el certificado del servicio.
2. Contrastar la cobertura del nodo 01, revisar primero los 61 registros críticos y documentar ejemplos verificables antes de declarar resuelto un hallazgo.
3. Revisar la actualización de firmas de Defender y la recepción central de su canal. Completar las mediciones autorizadas de latencia de PR-02.
4. Actualizar el informe final, los manuales, el artículo IMRD y las diapositivas tras la revisión. La aplicación de TAM y las mediciones de usabilidad siguen pendientes.

## 19. Referencias técnicas

Microsoft. (s. f.). [Evento 4625 y tipos de inicio de sesión](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625).

Microsoft. (s. f.). *Emparejamiento de redes virtuales*. Microsoft Learn. <https://learn.microsoft.com/es-es/azure/virtual-network/virtual-network-peering-overview>

Wazuh. (s. f.-a). *Architecture*. <https://documentation.wazuh.com/current/getting-started/architecture.html>

Wazuh. (s. f.-b). *File integrity monitoring*. <https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html>

Wazuh. (s. f.-c). *Quickstart*. <https://documentation.wazuh.com/current/quickstart.html>

Wazuh. (s. f.-d). *Security configuration assessment*. <https://documentation.wazuh.com/current/user-manual/capabilities/sec-config-assessment/index.html>

Wazuh. (s. f.-e). *Vulnerability detection*. <https://documentation.wazuh.com/current/user-manual/capabilities/vulnerability-detection/index.html>

## 20. Anexos

La numeración de figuras es propia de este laboratorio. Los enlaces de anexo corresponden al [avance técnico](../avances/avance-implementacion-wazuh.md) y al [inventario](../../evidencias/inventario.csv).

- [Anexo 1](../../evidencias/infraestructura-azure/01-ficha-de-wazuh-central.png) · Ficha de WAZUH-CENTRAL
- [Anexo 2](../../evidencias/infraestructura-azure/02-capacidad-y-apagado-programado.png) · Capacidad y apagado programado
- [Anexo 3](../../evidencias/configuracion-redes/03-fallo-inicial-de-tcp-22.png) · Fallo inicial de TCP 22
- [Anexo 4](../../evidencias/configuracion-redes/04-verificacion-de-confianza-ssh.png) · Verificación de confianza SSH
- [Anexo 5](../../evidencias/configuracion-redes/05-cierre-de-la-conexion-ssh.png) · Cierre de la conexión SSH
- [Anexo 6](../../evidencias/instalacion-wazuh-central/06-bienvenida-de-ubuntu.png) · Bienvenida de Ubuntu
- [Anexo 7](../../evidencias/instalacion-wazuh-central/07-recursos-del-servidor-y-respuesta-http.png) · Recursos del servidor y respuesta HTTP
- [Anexo 8](../../evidencias/instalacion-wazuh-central/08-dependencias-y-disponibilidad-del-asistente.png) · Dependencias y disponibilidad del asistente
- [Anexo 9](../../evidencias/instalacion-wazuh-central/09-instalacion-de-los-componentes-centrales.png) · Instalación de los componentes centrales
- [Anexo 10](../../evidencias/instalacion-wazuh-central/10-consulta-inicial-de-cuatro-servicios.png) · Consulta inicial de cuatro servicios
- [Anexo 11](../../evidencias/instalacion-wazuh-central/11-servicios-identificados-y-escucha-tcp.png) · Servicios identificados y escucha TCP
- [Anexo 12](../../evidencias/dashboard/12-vista-general-del-dashboard.png) · Vista general del Dashboard
- [Anexo 13](../../evidencias/agentes/nodo01-windows-server/13-recurso-de-azure-del-nodo-01.png) · Recurso de Azure del nodo 01
- [Anexo 14](../../evidencias/agentes/nodo01-windows-server/14-edicion-de-windows-server.png) · Edición de Windows Server
- [Anexo 15](../../evidencias/configuracion-redes/15-incompatibilidad-del-interprete-bash.png) · Incompatibilidad del intérprete Bash
- [Anexo 16](../../evidencias/agentes/nodo01-windows-server/16-comprobacion-privada-desde-powershell.png) · Comprobación privada desde PowerShell
- [Anexo 17](../../evidencias/dashboard/17-lista-inicial-de-endpoints.png) · Lista inicial de endpoints
- [Anexo 18](../../evidencias/agentes/nodo01-windows-server/18-validacion-del-formulario-de-despliegue.png) · Validación del formulario de despliegue
- [Anexo 19](../../evidencias/agentes/nodo01-windows-server/19-instrucciones-de-instalacion-para-windows.png) · Instrucciones de instalación para Windows
- [Anexo 20](../../evidencias/agentes/nodo01-windows-server/20-error-de-argumentos-del-instalador.png) · Error de argumentos del instalador
- [Anexo 21](../../evidencias/agentes/nodo01-windows-server/21-servicio-del-primer-nodo-en-ejecucion.png) · Servicio del primer nodo en ejecución
- [Anexo 22](../../evidencias/agentes/nodo01-windows-server/22-consulta-del-manager-en-el-entorno-incorrecto.png) · Consulta del Manager en el entorno incorrecto
- [Anexo 23](../../evidencias/pruebas/PR-01/23-registro-del-agente-001.png) · Registro del agente 001
- [Anexo 24](../../evidencias/dashboard/24-primer-agente-visible-en-el-dashboard.png) · Primer agente visible en el Dashboard
- [Anexo 25](../../evidencias/dashboard/25-consulta-de-eventos-del-agente-001.png) · Consulta de eventos del agente 001
- [Anexo 26](../../evidencias/pruebas/PR-04/26-preparacion-de-la-carpeta-de-windows.png) · Preparación de la carpeta de Windows
- [Anexo 27](../../evidencias/pruebas/PR-04/27-supervision-en-tiempo-real-de-windows.png) · Supervisión en tiempo real de Windows
- [Anexo 28](../../evidencias/pruebas/PR-04/28-creacion-del-archivo-de-windows.png) · Creación del archivo de Windows
- [Anexo 29](../../evidencias/pruebas/PR-04/29-distribucion-de-la-alerta-de-creacion.png) · Distribución de la alerta de creación
- [Anexo 30](../../evidencias/pruebas/PR-04/30-alta-de-archivo-en-el-agente-001.png) · Alta de archivo en el agente 001
- [Anexo 31](../../evidencias/pruebas/PR-04/31-variacion-de-integridad-en-windows.png) · Variación de integridad en Windows
- [Anexo 32](../../evidencias/pruebas/PR-04/32-eliminacion-de-archivo-en-windows.png) · Eliminación de archivo en Windows
- [Anexo 33](../../evidencias/pruebas/PR-04/33-secuencia-de-tres-eventos-en-windows.png) · Secuencia de tres eventos en Windows
- [Anexo 34](../../evidencias/pruebas/PR-05/34-evaluacion-inicial-de-windows-server.png) · Evaluación inicial de Windows Server
- [Anexo 35](../../evidencias/pruebas/PR-05/35-consulta-de-directivas-locales.png) · Consulta de directivas locales
- [Anexo 36](../../evidencias/pruebas/PR-05/36-criterio-del-control-27003.png) · Criterio del control 27003
- [Anexo 37](../../evidencias/pruebas/PR-05/37-aplicacion-de-la-longitud-minima.png) · Aplicación de la longitud mínima
- [Anexo 38](../../evidencias/pruebas/PR-05/38-reinicio-del-servicio-del-agente.png) · Reinicio del servicio del agente
- [Anexo 39](../../evidencias/pruebas/PR-05/39-reevaluacion-del-control-27003.png) · Reevaluación del control 27003
- [Anexo 40](../../evidencias/infraestructura-azure/40-inventario-anterior-al-quinto-nodo.png) · Inventario anterior al quinto nodo
- [Anexo 41](../../evidencias/agentes/nodo02-ubuntu/41-diagnostico-de-ubuntu.png) · Diagnóstico de Ubuntu
- [Anexo 42](../../evidencias/agentes/nodo03-almalinux/42-diagnostico-de-almalinux.png) · Diagnóstico de AlmaLinux
- [Anexo 43](../../evidencias/agentes/nodo04-windows11/43-diagnostico-tcp-del-nodo-04.png) · Diagnóstico TCP del nodo 04
- [Anexo 44](../../evidencias/configuracion-redes/44-emparejamiento-con-central-us.png) · Emparejamiento con Central US
- [Anexo 45](../../evidencias/agentes/nodo02-ubuntu/45-instalacion-deb-en-ubuntu.png) · Instalación DEB en Ubuntu
- [Anexo 46](../../evidencias/agentes/nodo03-almalinux/46-instalacion-rpm-en-almalinux.png) · Instalación RPM en AlmaLinux
- [Anexo 47](../../evidencias/agentes/nodo04-windows11/47-instalacion-msi-en-windows.png) · Instalación MSI en Windows
- [Anexo 48](../../evidencias/agentes/nodo03-almalinux/48-comprobacion-sha-512-del-rpm.png) · Comprobación SHA-512 del RPM
- [Anexo 49](../../evidencias/pruebas/PR-01/49-desconexion-transitoria-del-nodo-04.png) · Desconexión transitoria del nodo 04
- [Anexo 50](../../evidencias/agentes/nodo04-windows11/50-sesion-tcp-del-agente-de-windows.png) · Sesión TCP del agente de Windows
- [Anexo 51](../../evidencias/pruebas/PR-01/51-verificacion-de-cuatro-agentes.png) · Verificación de cuatro agentes
- [Anexo 52](../../evidencias/dashboard/52-resumen-con-un-agente-activo.png) · Resumen con un agente activo
- [Anexo 53](../../evidencias/infraestructura-azure/53-inventario-de-las-seis-maquinas-del-proyecto.png) · Inventario de las seis máquinas del proyecto
- [Anexo 54](../../evidencias/agentes/nodo05-debian/54-diagnostico-de-debian.png) · Diagnóstico de Debian
- [Anexo 55](../../evidencias/configuracion-redes/55-emparejamiento-con-mexico-central.png) · Emparejamiento con Mexico Central
- [Anexo 56](../../evidencias/agentes/nodo05-debian/56-instalacion-verificada-en-debian.png) · Instalación verificada en Debian
- [Anexo 57](../../evidencias/pruebas/PR-01/57-registro-pendiente-del-quinto-agente.png) · Registro pendiente del quinto agente
- [Anexo 58](../../evidencias/pruebas/PR-01/58-cinco-agentes-activos-en-el-manager.png) · Cinco agentes activos en el Manager
- [Anexo 59](../../evidencias/pruebas/PR-02/59-clasificacion-simulada-de-ssh.png) · Clasificación simulada de SSH
- [Anexo 60](../../evidencias/pruebas/PR-02/60-emision-de-registros-sinteticos-en-ubuntu.png) · Emisión de registros sintéticos en Ubuntu
- [Anexo 61](../../evidencias/pruebas/PR-02/61-alertas-recibidas-en-la-central.png) · Alertas recibidas en la central
- [Anexo 62](../../evidencias/pruebas/PR-05/62-estado-de-vulnerability-detection.png) · Estado de Vulnerability Detection
- [Anexo 63](../../evidencias/pruebas/PR-05/63-inventario-por-gravedad-y-nodo.png) · Inventario por gravedad y nodo
- [Anexo 64](../../evidencias/pruebas/defender/64-estado-previo-de-microsoft-defender.png) · Estado previo de Microsoft Defender
- [Anexo 65](../../evidencias/pruebas/defender/65-deteccion-de-la-muestra-eicar.png) · Detección de la muestra EICAR
- [Anexo 66](../../evidencias/pruebas/defender/66-resultado-final-de-defender.png) · Resultado final de Defender
- [Anexo 67](../../evidencias/pruebas/PR-04/67-politica-de-integridad-en-ubuntu.png) · Política de integridad en Ubuntu
- [Anexo 68](../../evidencias/pruebas/PR-04/68-huella-inicial-del-archivo-de-linux.png) · Huella inicial del archivo de Linux
- [Anexo 69](../../evidencias/pruebas/PR-04/69-registro-de-creacion-en-linux.png) · Registro de creación en Linux
- [Anexo 70](../../evidencias/pruebas/PR-04/70-comparacion-de-huellas-en-linux.png) · Comparación de huellas en Linux
- [Anexo 71](../../evidencias/pruebas/PR-04/71-alerta-de-modificacion-en-linux.png) · Alerta de modificación en Linux
- [Anexo 72](../../evidencias/pruebas/PR-04/72-traslado-recuperable-del-archivo.png) · Traslado recuperable del archivo
- [Anexo 73](../../evidencias/pruebas/PR-04/73-correlacion-de-integridad-en-ubuntu.png) · Correlación de integridad en Ubuntu
- [Anexo 74](../../evidencias/pruebas/PR-05/74-cobertura-del-inventario-de-software.png) · Cobertura del inventario de software
- [Anexo 75](../../evidencias/infraestructura-azure/75-disco-y-red-del-nodo-04.png) · Disco y red del nodo 04
- [Anexo 76](../../evidencias/infraestructura-azure/76-subred-de-mexico-central.png) · Subred de Mexico Central
- [Anexo 77](../../evidencias/acceso-seguro-dashboard/77-rechazo-local-del-dashboard.png) · Rechazo local del Dashboard
- [Anexo 78](../../evidencias/pruebas/PR-01/78-resumen-de-agentes-activos.png) · Resumen de agentes activos
- [Anexo 79](../../evidencias/pruebas/PR-01/79-identidades-y-versiones-del-grupo.png) · Identidades y versiones del grupo
- [Anexo 80](../../evidencias/pruebas/PR-02/80-rechazo-ssh-en-ubuntu.png) · Rechazo SSH en Ubuntu
- [Anexo 81](../../evidencias/pruebas/PR-02/81-clasificacion-ssh-en-threat-hunting.png) · Clasificación SSH en Threat Hunting
- [Anexo 82](../../evidencias/pruebas/PR-03/82-credenciales-ficticias-rechazadas.png) · Credenciales ficticias rechazadas
- [Anexo 83](../../evidencias/pruebas/PR-03/83-eventos-de-red-en-windows.png) · Eventos de red en Windows
- [Anexo 84](../../evidencias/pruebas/PR-03/84-tipo-de-inicio-de-sesion-y-canal.png) · Tipo de inicio de sesión y canal
- [Anexo 85](../../evidencias/pruebas/PR-04/85-configuracion-de-syscheck-en-ubuntu.png) · Configuración de syscheck en Ubuntu
- [Anexo 86](../../evidencias/pruebas/PR-04/86-cambio-del-archivo-de-control.png) · Cambio del archivo de control
- [Anexo 87](../../evidencias/pruebas/PR-04/87-cambio-de-integridad-en-tiempo-real.png) · Cambio de integridad en tiempo real
- [Anexo 88](../../evidencias/pruebas/PR-05/88-evaluacion-cis-de-ubuntu.png) · Evaluación CIS de Ubuntu
- [Anexo 89](../../evidencias/pruebas/PR-05/89-distribucion-por-severidad.png) · Distribución por severidad
- [Anexo 90](../../evidencias/pruebas/PR-05/90-inventario-de-ubuntu.png) · Inventario de Ubuntu
- [Anexo 91](../../evidencias/pruebas/PR-05/91-identificador-y-paquete-del-kernel.png) · Identificador y paquete del kernel
- [Anexo 92](../../evidencias/pruebas/PR-05/92-puntuacion-del-registro-seleccionado.png) · Puntuación del registro seleccionado
