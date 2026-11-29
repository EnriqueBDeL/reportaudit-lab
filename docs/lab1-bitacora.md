# Laboratorio 1 — Bitácora de auditoría de la cadena de suministro

- **Autor/a:** EnriqueBDeL
- **Repositorio:** https://github.com/EnriqueBDeL/reportaudit-lab
- **Sistema operativo y versión de Python usados:** Ubuntu 24.04 (WSL2) / Python 3.12

> Completa cada sección en el momento en que la guía te lo pide, no al final.
> Una bitácora escrita "de memoria" al terminar no sirve como evidencia.

---

## Parte B — Auditoría manual (antes de usar ninguna herramienta)

| # | Función | Línea | Qué sospechas | Dato de entrada (*source*) | Destino peligroso (*sink*) |
|---|---|---|---|---|---|
| 1 |  |  |  |  |  |
| 2 |  |  |  |  |  |
| 3 |  |  |  |  |  |
| 4 |  |  |  |  |  |
| 5 |  |  |  |  |  |

**Impacto en el negocio:** para cada sospecha, explica en una frase qué
consecuencia tendría para ReportAudit y sus clientes si fuera real (qué datos,
qué sistema o qué credencial quedarían expuestos).

---

## Matriz de detección (se completa a lo largo del laboratorio)

Marca ✓ (lo detectó, anota la regla) o ✗ (no lo detectó) en cada columna cuando
llegues a la parte correspondiente.

| Hallazgo | Manual (B) | SonarQube for IDE sin conexión (D) | SonarQube for IDE en Connected Mode (E) | SonarQube Cloud (F) | CodeQL (F) | Semgrep (G) | Trivy (L) |
|---|---|---|---|---|---|---|---|
| H1 Inyección SQL en `buscar_reportes_cliente` |  |  |  |  |  |  | n/a |
| H2 Inyección de comandos en `convertir_a_pdf` |  |  |  |  |  |  | n/a |
| H3 Deserialización YAML insegura en `cargar_configuracion` |  |  |  |  |  |  | n/a |
| H4 Hash MD5 en `hash_password_legacy` |  |  |  |  |  |  | n/a |
| H5 Clave de API escrita en el código |  |  |  |  |  |  |  |
| H6 Contraseña SMTP escrita en el código |  |  |  |  |  |  |  |

**Conclusión de la matriz** (Parte L): ¿alguna herramienta lo detectó todo? ¿Qué
te dice eso sobre depender de una sola herramienta?

---

## Parte K — SBOM: el iceberg medido

| Dato | Valor |
|---|---|
| Dependencias directas (`requirements.in`) |  |
| Componentes Python en el SBOM |  |
| Otros componentes que aparezcan en el SBOM (si los hay) y de dónde salen |  |
| Formato y versión de especificación del SBOM (`bomFormat`, `specVersion`) |  |

---

## Parte K — Triage de vulnerabilidades de dependencias (Grype)

| Paquete | Versión | ¿Directa o transitiva? (usa `# via`) | CVE / GHSA | Severidad | Corregida en | ¿Explotable en ReportAudit? ¿Por qué? | Decisión |
|---|---|---|---|---|---|---|---|
| werkzeug | 3.0.1 | Transitiva (`# via flask`) | CVE-2024-34069 ([GHSA-2g68-c3qc-8985](https://github.com/advisories/GHSA-2g68-c3qc-8985)) | High | 3.0.3 | No con la configuración actual: requiere que el debugger esté activo; `app.run(..., debug=False)` lo desactiva en `app/servicio.py`. | Actualizar mediante PR de Dependabot; si no hay PR, subir el pin y regenerar el lockfile. |
| werkzeug | 3.0.1 | Transitiva (`# via flask`) | CVE-2024-49767 ([GHSA-q34m-jh98-gwm2](https://github.com/advisories/GHSA-q34m-jh98-gwm2)) | Medium | 3.0.6 | No en las rutas actuales: solo se lee `request.args`; no se accede a `request.form` ni a `request.files`, que activarían el análisis multipart afectado. | Actualizar mediante PR de Dependabot; si no hay PR, subir el pin y regenerar el lockfile. |
| werkzeug | 3.0.1 | Transitiva (`# via flask`) | CVE-2024-49766 ([GHSA-f9vj-2wh5-fj8j](https://github.com/advisories/GHSA-f9vj-2wh5-fj8j)) | Medium | 3.0.6 | No por el uso actual: la aplicación no llama a `safe_join` ni sirve archivos con `send_from_directory`; el aviso además afecta a Windows con Python < 3.11. | Actualizar mediante PR de Dependabot; si no hay PR, subir el pin y regenerar el lockfile. |
| werkzeug | 3.0.1 | Transitiva (`# via flask`) | CVE-2025-66221 ([GHSA-hgf8-39gv-g3f2](https://github.com/advisories/GHSA-hgf8-39gv-g3f2)) | Medium | 3.1.4 | No por el uso actual: `app/` no usa `safe_join` ni `send_from_directory`; el fallo descrito requiere servir rutas de usuario en Windows. | Actualizar mediante PR de Dependabot; si no hay PR, subir el pin y regenerar el lockfile. |
| werkzeug | 3.0.1 | Transitiva (`# via flask`) | CVE-2026-21860 ([GHSA-87hc-h4r5-73f7](https://github.com/advisories/GHSA-87hc-h4r5-73f7)) | Medium | 3.1.5 | No por el uso actual: `app/` no usa `safe_join` ni `send_from_directory`; el fallo descrito requiere servir rutas de usuario en Windows. | Actualizar mediante PR de Dependabot; si no hay PR, subir el pin y regenerar el lockfile. |
| werkzeug | 3.0.1 | Transitiva (`# via flask`) | CVE-2026-27199 ([GHSA-29vq-49wr-vm6x](https://github.com/advisories/GHSA-29vq-49wr-vm6x)) | Medium | 3.1.6 | No por el uso actual: `app/` no usa `safe_join` ni `send_from_directory`; el fallo descrito requiere servir rutas de usuario en Windows. | Actualizar mediante PR de Dependabot; si no hay PR, subir el pin y regenerar el lockfile. |
| werkzeug | 3.0.1 | Transitiva (`# via flask`) | CVE-2026-102598 ([GHSA-g6x2-hccm-hh4m](https://github.com/advisories/GHSA-g6x2-hccm-hh4m)) | Medium | 3.1.9 | No por el uso actual: `app/` no usa `safe_join` ni `send_from_directory`; el fallo descrito requiere servir rutas de usuario en Windows/NTFS. | Actualizar mediante PR de Dependabot; si no hay PR, subir el pin y regenerar el lockfile. |
| jinja2 | 3.1.2 | Transitiva (`# via flask`) | CVE-2024-22195 ([GHSA-h5c8-rqwp-cp95](https://github.com/advisories/GHSA-h5c8-rqwp-cp95)) | Medium | 3.1.3 | No en el código actual: la aplicación no renderiza plantillas ni usa el filtro `xmlattr` con claves controladas por usuarios; responde con `jsonify`. | Actualizar mediante PR de Dependabot; si no hay PR, subir el pin y regenerar el lockfile. |
| jinja2 | 3.1.2 | Transitiva (`# via flask`) | CVE-2024-34064 ([GHSA-h75v-3vvj-5mfj](https://github.com/advisories/GHSA-h75v-3vvj-5mfj)) | Medium | 3.1.4 | No en el código actual: la aplicación no renderiza plantillas ni usa el filtro `xmlattr` con claves controladas por usuarios; responde con `jsonify`. | Actualizar mediante PR de Dependabot; si no hay PR, subir el pin y regenerar el lockfile. |
| jinja2 | 3.1.2 | Transitiva (`# via flask`) | CVE-2024-56326 ([GHSA-q2x7-8rv6-6q7h](https://github.com/advisories/GHSA-q2x7-8rv6-6q7h)) | Medium | 3.1.5 | No en el código actual: no se crean ni ejecutan plantillas no confiables ni se configura un entorno sandbox de Jinja. | Actualizar mediante PR de Dependabot; si no hay PR, subir el pin y regenerar el lockfile. |
| jinja2 | 3.1.2 | Transitiva (`# via flask`) | CVE-2024-56201 ([GHSA-gmj6-6f8f-6699](https://github.com/advisories/GHSA-gmj6-6f8f-6699)) | Medium | 3.1.5 | No en el código actual: no se aceptan nombres ni contenidos de plantillas de usuarios y la aplicación no renderiza plantillas. | Actualizar mediante PR de Dependabot; si no hay PR, subir el pin y regenerar el lockfile. |
| jinja2 | 3.1.2 | Transitiva (`# via flask`) | CVE-2025-27516 ([GHSA-cpwx-vrp4-4pq7](https://github.com/advisories/GHSA-cpwx-vrp4-4pq7)) | Medium | 3.1.6 | No en el código actual: no se crean ni ejecutan plantillas no confiables ni se usa el filtro `attr` en una plantilla. | Actualizar mediante PR de Dependabot; si no hay PR, subir el pin y regenerar el lockfile. |
| flask | 3.0.0 | Directa (`# via -r requirements.in`) | CVE-2026-27205 ([GHSA-68rp-wp8r-4726](https://github.com/advisories/GHSA-68rp-wp8r-4726)) | Low | 3.1.3 | No en el código actual: `app/` no accede a `flask.session`; no se observa la condición necesaria de respuesta personalizada cacheada por proxy. | Actualizar mediante PR de Dependabot; si no hay PR, subir el pin y regenerar el lockfile. |

**Comparación con Dependabot** (Parte H): no se puede confirmar solo con los archivos locales. Compara estas 13 filas con las alertas de GitHub en Security → Dependabot y anota cualquier diferencia.

**Documento VEX:** [reportaudit.openvex.json](./evidencias/reportaudit.openvex.json).
GHSA-2g68-c3qc-8985 no afecta a la configuración auditada porque `debug=False`
impide que se active el debugger vulnerable de Werkzeug.

---

## Parte L y M — Antes y después

| Medida | Antes | Después |
|---|---|---|
| Hallazgos de Semgrep en `app/` | Pendiente: no hay resultado guardado en esta copia | Pendiente: falta ejecutar/guardar el análisis posterior |
| Alertas abiertas de CodeQL (Security → Code scanning) | Pendiente: falta el recuento del panel. En el PR #21 se notificó 1 alerta High nueva; eso no equivale al total de `main`. | Pendiente: comprobar `main` en Code scanning y anotar las alertas Closed con motivo Fixed |
| Vulnerabilidades en SonarQube Cloud (rama main) | Pendiente: falta el recuento del panel | Pendiente: falta el recuento del panel |
| Security Hotspots por revisar en SonarQube Cloud | Pendiente: falta el recuento del panel | Pendiente: falta el recuento y la revisión individual de cada hotspot |
| Vulnerabilidades de Grype sobre el SBOM | 13 (según `docs/evidencias/grype-antes.txt`) | Pendiente: no hay SBOM ni informe Grype posterior en esta copia |
| Alertas abiertas de Dependabot | Pendiente: falta el recuento de Security → Dependabot; consta que el PR #20 de actualizaciones se fusionó | Pendiente: comprobar el recuento actual en Security → Dependabot |

El PR #21 se fusionó y el pipeline de `main` terminó correctamente, pero eso por sí solo no demuestra que los recuentos de CodeQL o SonarQube sean cero. La carpeta de evidencias disponible contiene los informes anteriores, no los posteriores. El `requirements.txt` actualizado de `main` fija Werkzeug 3.1.9 y Jinja2 3.1.6; aun así, el valor de Grype posterior debe salir de un escaneo del SBOM actualizado.

---

## Preguntas de comprobación (Sección 7 de la guía)

1. **¿Qué vive en Windows, qué vive en Ubuntu (WSL2) y qué vive en GitHub en este laboratorio? ¿Por qué el proyecto se trabaja en Ubuntu?**  
   Windows aloja el equipo y VS Code; Ubuntu bajo WSL2 aloja el clon de trabajo, Python, el entorno virtual y las herramientas Linux; GitHub aloja el repositorio remoto, los PR y los análisis de Actions/Security. Trabajar en Ubuntu mantiene el entorno de ejecución y las herramientas coherentes con el pipeline Linux y evita confundir rutas o instalar paquetes en el Python del sistema Windows.

2. **Explica la diferencia entre una dependencia directa y una transitiva, con un ejemplo tomado de tu `sbom.cyclonedx.json` y del `# via` de `requirements.txt`.**  
   Una dependencia directa se declara porque el proyecto la usa explícitamente: Flask y PyYAML aparecen en `requirements.in` y en `requirements.txt` con `# via -r requirements.in`. Una transitiva llega como dependencia de otra; por ejemplo, Werkzeug y Jinja2 aparecen con `# via flask`. El SBOM anterior contiene 8 componentes Python: esos dos directos y sus transitivos.

3. **¿Qué son un source y un sink? Señala un ejemplo real que atraviese `servicio.py` y `reporte_auditoria.py`.**  
   El *source* es el origen de datos no confiables y el *sink* es la operación sensible que los consume. En el endpoint `/reportes`, `request.args.get("cliente")` en `app/servicio.py` recibe el valor del usuario y lo pasa a `buscar_reportes_cliente` en `app/reporte_auditoria.py`, donde llega a `cursor.execute`. La consulta actual usa `?` y pasa el valor separado, evitando concatenarlo como SQL.

4. **¿Por qué el cliente `o'brien_ltd` hacía fallar la consulta original, y por qué eso demuestra que existía una inyección SQL?**  
   La consulta original insertaba el nombre dentro de una cadena SQL entre comillas; el apóstrofo cerraba esa cadena y alteraba la sintaxis de la consulta. Eso permitía que la entrada modificara la orden SQL, no solo el dato. Con la consulta parametrizada, el apóstrofo se trata como parte del valor del cliente.

5. **¿Qué aporta el hook de Semgrep que no aportan SonarQube Cloud y CodeQL? ¿Y por qué el hook solo no basta?**  
   El hook ejecuta reglas configuradas localmente antes de aceptar un commit y da feedback rápido, incluso antes de subir el cambio. No sustituye a SonarQube Cloud ni a CodeQL: solo cubre las reglas configuradas y los archivos que analiza, puede dar falsos positivos o no detectar un flujo contextual, y puede no ejecutarse si se omite el hook. Se complementa con análisis centralizados y revisión manual.

6. **SonarQube Cloud, CodeQL, Semgrep y Trivy no detectaron exactamente lo mismo. ¿Es un error de alguna herramienta? Justifica con tu matriz de detección.**  
   No necesariamente: usan reglas, fuentes de datos y alcances distintos. SonarQube, CodeQL y Semgrep buscan patrones o flujos en el código; Trivy también puede analizar dependencias y secretos. Por eso sus resultados se complementan. La matriz de detección de esta copia aún está vacía: debo completar sus ✓/✗ con los resultados reales de cada ejecución para justificar qué hallazgo detectó cada herramienta.

7. **¿Por qué tu Pull Request de código no cerró las alertas de Dependabot, ni el PR de Dependabot cerró las de CodeQL?**  
   Porque corresponden a problemas diferentes: el PR de código #21 corrigió patrones en la aplicación, mientras que Dependabot informa vulnerabilidades en versiones de dependencias y su PR #20 actualizó paquetes. Cada alerta se cierra cuando su análisis correspondiente confirma que el problema se resolvió; un PR de otro tipo no la cierra automáticamente.

8. **¿Qué diferencia hay entre borrar un secreto del código y corregir de verdad el problema?**  
   Borrarlo evita que siga apareciendo en el código actual, pero no elimina copias de commits, logs o clones. Si una credencial real se expuso, hay que revocarla o rotarla y sustituirla por una variable de entorno o un gestor de secretos. Reescribir el historial puede reducir exposición futura, pero no sustituye la rotación.

9. **¿Qué problema resuelve un documento VEX que «ignorar la alerta» no resuelve? Explica el VEX que redactaste.**  
   El VEX comunica de forma trazable si una vulnerabilidad afecta al producto y por qué, en vez de ocultar o descartar la alerta sin explicación. El VEX de esta evidencia declara `GHSA-2g68-c3qc-8985` de Werkzeug 3.0.1 como `not_affected`: `app/servicio.py` ejecuta Flask con `debug=False`, así que no activa el debugger vulnerable.

10. **¿Qué comprueba el instalador de herramientas antes de ejecutar un binario, y qué no puede garantizar, a la luz del caso Trivy de 2026?**  
    Descarga versiones fijadas de Syft, Grype y Trivy, obtiene el archivo de checksums publicado, calcula el SHA-256 del binario y solo lo instala si coincide. Esto detecta corrupción o cambios respecto a ese checksum; no demuestra por sí solo que el publicador o el canal de publicación sean auténticos ni que el binario esté libre de comportamiento malicioso. Si el binario y su checksum se comprometen juntos, ambos podrían coincidir.

11. **¿Por qué el código actual de ReportAudit está limpio para Gitleaks y su historial no? ¿Qué medida cierra realmente el riesgo?**  
    Gitleaks puede encontrar secretos en el historial aunque ya se hayan quitado del último archivo. Si una credencial real se comprometió, la medida principal es revocarla o rotarla; después se retira del código y se limita su exposición en el historial y los registros. Borrar la cadena del archivo actual no invalida una credencial filtrada.

12. **¿Por qué no se exigió `pip-audit` desde la Parte G? Explica la idea de ratchet con tu propio repositorio.**  
    Un control que exigiera cero vulnerabilidades desde el inicio podría bloquear el trabajo por el estado heredado del proyecto. Un *ratchet* establece primero una línea base y evita introducir hallazgos nuevos; luego se corrigen los existentes y se endurece gradualmente la puerta. En esta bitácora, el informe Grype anterior registró 13 vulnerabilidades, por lo que la comparación posterior debe demostrar la reducción en lugar de ocultar el punto de partida.

13. **¿Qué diferencia hay entre una alerta de Dependabot y el check obligatorio `SCA - pip-audit`?**  
    Dependabot analiza el grafo de dependencias de GitHub, avisa de versiones vulnerables y puede proponer actualizaciones. `SCA - pip-audit` es un control de CI que analiza las dependencias instaladas/resueltas en el cambio y puede hacer fallar el pipeline según la política del repositorio. Uno no sustituye al otro: difieren en fuente, momento y efecto sobre la integración.

14. **¿Qué demuestra `gh attestation verify` sobre `reportaudit-1.0.0.tar.gz`, y qué no demuestra? ¿Por qué no basta con `SHA256SUMS`?**  
    Verifica que la atestación firmada corresponde al digest del archivo y a la identidad/procedencia declarada por el flujo de publicación. No demuestra que el contenido sea seguro o esté libre de vulnerabilidades. `SHA256SUMS` permite comprobar que los bytes coinciden con una huella, pero por sí sola no autentica quién produjo esa huella ni de qué workflow procede el artefacto.

15. **¿Por qué un investigador debe usar el canal privado y no un Issue? ¿Qué papel cumple `SECURITY.md`?**  
    Un Issue público puede revelar el fallo y los detalles para explotarlo antes de que exista una corrección. El canal privado permite coordinar la divulgación y preparar una solución con menor exposición. `SECURITY.md` debe explicar las versiones soportadas y cómo reportar vulnerabilidades de forma responsable.

16. **Scorecard da un 0 en Maintained a ReportAudit. ¿Es un problema de seguridad? ¿Qué te enseña sobre leer métricas?**  
    No es por sí mismo una vulnerabilidad: es una señal de mantenimiento basada en la actividad y prácticas observables del repositorio. Las métricas son indicadores que requieren contexto; un valor bajo señala algo que investigar, no prueba que exista una explotación.

17. **Compara tu expediente de evidencias (Parte T) con tu respuesta B5 de la Práctica 2: ¿qué evidencia imaginaste que ahora existe de verdad, y cuál sigue sin existir?**  
    La respuesta B5 de la Práctica 2 no está incluida en esta bitácora, así que debo personalizar la comparación con lo que escribí allí. En esta copia sí existen `sbom.cyclonedx.json`, `grype-antes.txt`, `trivy-antes.txt` y el VEX. Aún no constan los informes SBOM/Grype/Trivy posteriores ni los recuentos o capturas de SonarQube Cloud, CodeQL y Dependabot; debo añadirlos cuando los obtenga.
---
## Bloque final — Publicar y demostrar (Partes O–T)
### O. Secretos en el historial (Gitleaks)
| Escaneo | Comando | N.º de hallazgos | Commit(s) donde aparecen |
|---|---|---|---|
| Código actual, reglas por defecto | `gitleaks dir app` | | |
| Historial, reglas por defecto | `gitleaks git .` | | |
| Historial, con regla propia | `gitleaks git . -c .gitleaks.toml` | | |
| Historial, tras .gitleaksignore | `gitleaks git . -c .gitleaks.toml` | | |
¿Por qué el código actual está limpio y el historial no? ¿Qué medida de la Parte M cierra el riesgo
y cuál no lo cierra?
### P. Puertas obligatorias en main
| Check | ¿Exigido en main? | Resultado en el PR de prueba (test/puerta-sca) |
|---|---|---|
| SAST - SonarQube Cloud | | |
| SAST - CodeQL | | |
| SCA - pip-audit | | |
| Secretos - Gitleaks | | |
### Q. Divulgación coordinada (simulacro)
- Informe recibido de (usuario de GitHub):
- Identificador del borrador de aviso (GHSA-…):
- Severidad y vector CVSS:
- CWE:
- Versiones afectadas / versión corregida:
### R. Versión 1.0.0 verificable| Comprobación | Comando | Resultado |
|---|---|---|
| Huellas SHA-256 | `sha256sum -c SHA256SUMS` | |
| Procedencia (SLSA) | `gh attestation verify reportaudit-1.0.0.tar.gz --repo …` | |
| SBOM atestado | `gh attestation verify … --predicate-type https://cyclonedx.org/bom` | |
| Archivo alterado | `gh attestation verify alterado.tar.gz --repo …` | |
### S. Madurez (OpenSSF Scorecard)
| Check | Puntuación (0–10) | Qué la explica |
|---|---|---|
| Puntuación global | | |
| | | |
| | | |
| | | |
| | | |
| | | |
### T. Expediente de evidencias
Ver `docs/cra/expediente-evidencias.md`.
Compara el expediente con tu respuesta B5 de la Práctica 2: ¿qué evidencia imaginaste que ahora
existe de verdad, y cuál sigue sin existir?
---
## Bloque final — Publicar y demostrar (Partes O–T)
### O. Secretos en el historial (Gitleaks)
| Escaneo | Comando | N.º de hallazgos | Commit(s) donde aparecen |
|---|---|---|---|
| Código actual, reglas por defecto | `gitleaks dir app` | | |
| Historial, reglas por defecto | `gitleaks git .` | | |
| Historial, con regla propia | `gitleaks git . -c .gitleaks.toml` | | |
| Historial, tras .gitleaksignore | `gitleaks git . -c .gitleaks.toml` | | |
¿Por qué el código actual está limpio y el historial no? ¿Qué medida de la Parte M cierra el riesgo
y cuál no lo cierra?
### P. Puertas obligatorias en main
| Check | ¿Exigido en main? | Resultado en el PR de prueba (test/puerta-sca) |
|---|---|---|
| SAST - SonarQube Cloud | | |
| SAST - CodeQL | | |
| SCA - pip-audit | | |
| Secretos - Gitleaks | | |
### Q. Divulgación coordinada (simulacro)
- Informe recibido de (usuario de GitHub):
- Identificador del borrador de aviso (GHSA-…):
- Severidad y vector CVSS:
- CWE:
- Versiones afectadas / versión corregida:
### R. Versión 1.0.0 verificable
| Comprobación | Comando | Resultado |
|---|---|---|
| Huellas SHA-256 | `sha256sum -c SHA256SUMS` | |
| Procedencia (SLSA) | `gh attestation verify reportaudit-1.0.0.tar.gz --repo …` | |
| SBOM atestado | `gh attestation verify … --predicate-type https://cyclonedx.org/bom` | |
| Archivo alterado | `gh attestation verify alterado.tar.gz --repo …` | |
### S. Madurez (OpenSSF Scorecard)
| Check | Puntuación (0–10) | Qué la explica |
|---|---|---|
| Puntuación global | | |
| | | |
| | | |
| | | |
| | | |
| | | |
### T. Expediente de evidencias
Ver `docs/cra/expediente-evidencias.md`.
Compara el expediente con tu respuesta B5 de la Práctica 2: ¿qué evidencia imaginaste que ahora
existe de verdad, y cuál sigue sin existir?
