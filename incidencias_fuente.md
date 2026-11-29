# Incidencias de fuente

**Autora:** Yuliana Orihuela Lazo · **Matrícula:** 2024200514G · **Tema 70 (Unidad II):** VaR de un portafolio de acciones peruanas

## 1. Fuente BVL: cómo se accede a los datos

- **Portal:** Bolsa de Valores de Lima (BVL), cotizaciones históricas por emisor. El portal es una aplicación web dinámica (Angular): el HTML inicial no contiene las cotizaciones, que se cargan después desde un servicio de datos.
- **Endpoint usado:** `https://dataondemand.bvl.com.pe/v1/issuers/stock?name={NEMONICO}&startDate=AAAA-MM-DD&endDate=AAAA-MM-DD` (respuesta JSON). Es el mismo servicio que consume el propio portal.
- **Botón "Descargar" del portal:** arma el CSV en el navegador (no existe un archivo en el servidor para pedir con `requests`). Por eso la descarga programática se hace contra el endpoint JSON y no contra un archivo.
- **Solicitudes:** una por emisor y año (8 emisores × 11 años = 88). Los JSON originales se guardan intactos en `datos_crudos/bvl_json_por_anio/`.
- **Resultado:** 88 de 88 solicitudes correctas, sin bloqueos (401, 403 ni 429). Los códigos HTTP y la fecha y hora de cada extracción están en `log_ejecucion.txt`.

## 2. robots.txt

- En `www.bvl.com.pe`, la ruta `/robots.txt` devuelve una página HTML con código 200 (es la respuesta por defecto de la aplicación, no un archivo robots.txt real).
- En `dataondemand.bvl.com.pe`, `/robots.txt` devuelve 404.
- No se encontró un `robots.txt` que prohíba la ruta consultada. El script lo consulta y lo registra en el log en cada ejecución.

## 3. Términos de uso de la BVL y cómo se resolvió

- **Qué dicen.** Los términos y condiciones de la BVL (`www.bvl.com.pe/regulacion/terminos-y-condiciones`) prohíben redistribuir la información de cotización. No prohíben expresamente la consulta de la ruta usada, y el servicio de datos respondió sin bloqueos.
- **Cómo se resolvió.** Los datos se usan **solo con fines académicos y no comerciales**, dentro de este trabajo universitario (Finanzas I, UNCP). No se venden, no se publican en otro sitio ni se ofrecen como producto de datos.
- **Por qué los datos crudos están en el repositorio.** La consigna exige entregarlos sin editar para que el docente pueda verificarlos. Se incluyen únicamente con ese fin y con la fuente citada en APA 7 (BVL, 2026).
- **Medidas de scraping ético.** Solo información pública, sin datos personales (Ley 29733), pausa de 1 segundo entre solicitudes, User-Agent que declara uso académico y contacto de la autora, y sin eludir ningún bloqueo.
- **Si el portal bloqueara.** El script se detiene ante un 403 o 429 y el hecho se documenta aquí. En esta extracción no ocurrió.

## 4. Diferencias de calendario y precios entre fuentes (no son bloqueos; se declaran en el artículo)

- Yahoo Finance incluye filas en feriados peruanos (con precio arrastrado y sin volumen) y no tiene algunos días de negociación de la BVL que coinciden con feriados de EE. UU.
- La BVL entrega cierre igual a 0 en algunos días con negociación; esos cierres se reconstruyen con el cierre anterior corregido de la sesión siguiente y quedan marcados en `cierre_bvl_reconstruido`.
