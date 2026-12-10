# Infraestructura Azure (planificada)

No se han desplegado aquí recursos mediante automatización. Este directorio registra decisiones y recomendaciones antes de iniciar las seis VMs.

1. Verificar suscripción, cuota y saldo.
2. Definir grupo de recursos, red virtual, subred de gestión y subred de endpoints.
3. Instalar Wazuh central en una VM Linux y validar acceso HTTPS privado.
4. Crear cinco nodos, instalar agentes y registrar evidencias.
5. Desasignar VMs y revisar recursos facturables al terminar.

**Seguridad:** no subir archivos `.pem`, `.env`, credenciales, direcciones internas sensibles ni capturas de sesiones autenticadas.

**Fuentes:** https://learn.microsoft.com/azure/virtual-machines/ y https://documentation.wazuh.com/current/quickstart.html
