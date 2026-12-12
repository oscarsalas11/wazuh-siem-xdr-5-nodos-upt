# Evidencias del laboratorio · 12 de diciembre de 2026

[Avance con 92 figuras](../docs/avances/avance-implementacion-wazuh.md) · [Inventario y SHA-256](inventario.csv) · [Bitácora](bitacora.csv) · [Matriz original](../docs/pdf/05_Matriz_Pruebas_y_Evidencias.pdf)

Las rutas de la bitácora parten de esta carpeta y se separan por una barra vertical. La fecha identifica el día del ensayo. El responsable individual queda vacío por falta de atribución verificable. No se deduce la hora UTC de la hora local del navegador. Los números de figura corresponden al anexo, no al nombre de origen.

| Prueba | Equipo | Estado | Resultado | Evidencia |
|---|---|---|---|---|
| PR-01 | 001–005 | Ejecutada y validada | Cinco activos, cero desconectados y cinco eventos 501. Agentes v4.14.11. | [Figura 58](pruebas/PR-01/58-cinco-agentes-activos-en-el-manager.png) · [Figura 78](pruebas/PR-01/78-resumen-de-agentes-activos.png) · [Figura 79](pruebas/PR-01/79-identidades-y-versiones-del-grupo.png) |
| PR-02 | 002 | Ejecutada con observaciones | Usuario inexistente desde 127.0.0.1 y regla 5710, nivel 5. | [Figura 80](pruebas/PR-02/80-rechazo-ssh-en-ubuntu.png) · [Figura 81](pruebas/PR-02/81-clasificacion-ssh-en-threat-hunting.png) |
| PR-03 | 001 | Ejecutada y validada | Dos filas 4625, regla 60122 de nivel 5 y tipo 3. | [Figura 82](pruebas/PR-03/82-credenciales-ficticias-rechazadas.png) · [Figura 83](pruebas/PR-03/83-eventos-de-red-en-windows.png) · [Figura 84](pruebas/PR-03/84-tipo-de-inicio-de-sesion-y-canal.png) |
| PR-04 | 002 | Ejecutada y validada | Evento modified sobre /opt/wazuh-pr04/control-pr04.txt, regla 550 de nivel 7. | [Figura 85](pruebas/PR-04/85-configuracion-de-syscheck-en-ubuntu.png) · [Figura 86](pruebas/PR-04/86-cambio-del-archivo-de-control.png) · [Figura 87](pruebas/PR-04/87-cambio-de-integridad-en-tiempo-real.png) |
| PR-05 | 002 | Ejecutada y validada | 279 controles, 114 aprobados, 123 fallidos y 42 no aplicables. Panel del 48 %. De 4824 registros, 30 críticos, 895 altos, 1332 medios, 300 bajos y 2267 pendientes de evaluación. | [Figura 88](pruebas/PR-05/88-evaluacion-cis-de-ubuntu.png) · [Figura 89](pruebas/PR-05/89-distribucion-por-severidad.png) · [Figura 90](pruebas/PR-05/90-inventario-de-ubuntu.png) · [Figura 91](pruebas/PR-05/91-identificador-y-paquete-del-kernel.png) · [Figura 92](pruebas/PR-05/92-puntuacion-del-registro-seleccionado.png) |

## Criterios de archivo

- Infraestructura, instalación central, redes, agentes y Dashboard documentan etapas. Las carpetas PR agrupan los resultados. Una figura compartida se enlaza sin duplicarla.
- Defender se conserva como ensayo complementario. El inventario distingue material local y recibido.
- Las copias públicas conservan los resultados y omiten datos de sesión, identificadores y direcciones públicas mediante bandas opacas o recortes. Las direcciones privadas explican el encaminamiento. Los nombres de origen solo sirven para trazabilidad.
- El recorte 57 y la copia del portal con la misma salida se representan mediante la vista completa 58. Los intentos fallidos explican el diagnóstico. Los registros sintéticos están identificados como tales.
