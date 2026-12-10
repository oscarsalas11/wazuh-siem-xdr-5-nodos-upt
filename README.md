# Implementación de una Plataforma SIEM/XDR con Wazuh en 5 Nodos

Proyecto académico - Universidad Privada de Tacna · Facultad de Ingeniería · Escuela Profesional de Ingeniería de Sistemas · Sistemas Operativos II · 2026.

## Portal del proyecto

Publicar este repositorio con **GitHub Pages: `main` / `/(root)`**. El sitio está en [`index.html`](index.html), y los PDF descargables en [`docs/pdf/`](docs/pdf/).

## Estado real (10 de diciembre de 2026)

- [x] Diseño de la arquitectura 5+1 documentado.
- [x] Presentación académica y guion disponibles.
- [x] Artículo IMRD preliminar, manuales de planificación, matriz de pruebas y modelo de flujo de caja redactados.
- [ ] Seis VMs desplegadas y comunicadas.
- [ ] Wazuh instalado en el servidor central.
- [ ] Cinco agentes en línea y sus estados verificados.
- [ ] Pruebas PR-01 a PR-05 ejecutadas con evidencia genuina.
- [ ] Evaluación TAM aplicada y analizada.
- [ ] Informe final con resultados observados.

**Los materiales actuales documentan el diseño; no afirmamos que las VMs, los ataques simulados, las mediciones o la encuesta ya se hayan realizado.**

## Autores

Edinson Oscar Luna Peña; Diego Fabrizio Andia Navarro; María José Coaguila Cáceres; Victoria Lavarello Vidaurre; Oscar Salas Cordero; Gustavo Vargas Calizaya.

Docente: Dr. Renzo Taco Coayla.

## Contenido

- `docs/pdf/00_Caratula_Institucional_UPT.pdf`
- `docs/pdf/10_Expediente_Documental_Consolidado.pdf` (54 páginas; compilación de los PDF disponibles)
- `docs/pdf/01_Proyecto_Wazuh_SIEM_XDR.pdf`
- `docs/pdf/02_Articulo_Cientifico_IMRD.pdf`
- `docs/pdf/03_Manual_Despliegue_Azure_Wazuh.pdf`
- `docs/pdf/04_Manual_Usuario_Dashboard_Wazuh.pdf`
- `docs/pdf/05_Matriz_Pruebas_y_Evidencias.pdf`
- `docs/pdf/06_Factibilidad_Flujo_Caja.pdf`
- `docs/pdf/07_Presentacion_Wazuh_18_Diapositivas.pdf`
- `docs/pdf/08_Guion_Exposicion_Wazuh.pdf`
- `docs/pdf/09_Informe_Avance_Anterior.pdf`
- `evidencias/bitacora.csv`: pendiente de completar con resultados reales.
- `scripts/`: utilidades de diagnóstico de solo lectura o estado local.
- `infra/azure/`: consideraciones de diseño y despliegue.

## Referencias oficiales

- [Arquitectura de Wazuh](https://documentation.wazuh.com/current/getting-started/architecture.html)
- [Instalación rápida de Wazuh](https://documentation.wazuh.com/current/quickstart.html)
- [GitHub Pages: publicar desde una rama](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Integridad académica

No subir datos personales sensibles, credenciales de Azure, contraseñas de Wazuh o llaves privadas. Las capturas de implementación deben proceder del laboratorio del grupo; nunca de un entorno recreado presentado como un resultado experimental.
