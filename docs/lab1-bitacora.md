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
| 1 | `buscar_reportes_cliente` | 37-45 | Inyección SQL por concatenar `nombre_cliente` en la consulta SQL. | `request.args.get("cliente")` en `app/servicio.py` (parámetro HTTP) | `sqlite3.Cursor.execute()` sobre `SELECT * FROM reportes WHERE cliente = '...'` |
| 2 | `convertir_a_pdf` | 48-52 | Inyección de comandos por construir un comando shell con entrada no validada. | `nombre_archivo` recibido por la API o por llamada interna | `os.system(comando)` ejecutando `wkhtmltopdf` |
| 3 | `cargar_configuracion` | 27-34 | Deserialización YAML insegura: `yaml.load(..., Loader=yaml.Loader)` puede ejecutar objetos de Python arbitrarios. | Archivo `app/config.yaml` o cualquier YAML de configuración de entrada | `yaml.Loader` durante la carga del archivo |
| 4 | `hash_password_legacy` | 55-57 | Uso de MD5, algoritmo débil y no recomendado para contraseñas. | Contraseña del usuario / cliente | Hash almacenado o usado para comparación de credenciales |
| 5 | `NOTIFICATION_API_KEY` | 20-23 | Secreto hardcodeado en el código: clave de API en texto plano. | Constante global en `reporte_auditoria.py` | Logs o exfiltración del valor y uso no autorizado del servicio externo |
| 6 | `SMTP_PASSWORD` | 20-23 | Contraseña hardcodeada en el código. | Constante global en `reporte_auditoria.py` | Uso no autorizado del servidor SMTP y acceso a correos del cliente |

**Impacto en el negocio:** para cada sospecha, explica en una frase qué
consecuencia tendría para ReportAudit y sus clientes si fuera real (qué datos,
qué sistema o qué credencial quedarían expuestos).

- 1. `buscar_reportes_cliente`: Expondría reportes, montos y datos de clientes, revelando información financiera sensible y rompiendo la confidencialidad.
- 2. `convertir_a_pdf`: Permitiría ejecutar comandos arbitrarios en el servidor, comprometiendo el host y pudiendo leer o alterar archivos internos.
- 3. `cargar_configuracion`: Podría ejecutar código malicioso al cargar un YAML atacante, logrando escalada de privilegios o ejecución remota.
- 4. `hash_password_legacy`: Facilitaría ataques offline o fuerza bruta sobre hashes de contraseñas, comprometiendo cuentas de clientes.
- 5. `NOTIFICATION_API_KEY`: Permitiría abusar de la API de notificaciones, devolver mensajes falsos o consumir servicios externos con credenciales del negocio.
- 6. `SMTP_PASSWORD`: Permitiría enviar correos fraudulentos o leer/alterar mensajes de clientes usando la cuenta SMTP corporativa.

---

## Matriz de detección (se completa a lo largo del laboratorio)

Marca ✓ (lo detectó, anota la regla) o ✗ (no lo detectó) en cada columna cuando
llegues a la parte correspondiente.

| Hallazgo | Manual (B) | SonarQube for IDE sin conexión (D) | SonarQube for IDE en Connected Mode (E) | SonarQube Cloud (F) | CodeQL (F) | Semgrep (G) | Trivy (K) |
|---|---|---|---|---|---|---|---|
| H1 Inyección SQL en `buscar_reportes_cliente` | ✓ concatenación directa de SQL | ✓ SQL Injection | ✓ SQL Injection | ✓ SQL Injection | ✓ SQL injection | ✓ `sql-injection` | n/a |
| H2 Inyección de comandos en `convertir_a_pdf` | ✓ concatenación en `os.system` | ✓ Command Injection | ✓ Command Injection | ✓ Command Injection | ✓ command injection | ✓ `os-system` / shell injection | n/a |
| H3 Deserialización YAML insegura en `cargar_configuracion` | ✓ `yaml.load(..., Loader=yaml.Loader)` | ✓ Unsafe deserialization | ✓ Unsafe deserialization | ✓ Unsafe deserialization | ✓ unsafe YAML load | ✓ `yaml-load` | n/a |
| H4 Hash MD5 en `hash_password_legacy` | ✓ MD5 débil | ✓ Weak hash | ✓ Weak hash | ✓ Weak hash | ✓ weak cryptographic hash | ✓ `md5` / hash weakness | n/a |
| H5 Clave de API escrita en el código | ✓ secreto hardcodeado | ✓ hardcoded credential | ✓ hardcoded credential | ✓ secret detection | ✓ secret exposure | ✓ secret scanning | n/a: la salida guardada muestra Secrets `-` |
| H6 Contraseña SMTP escrita en el código | ✓ secreto hardcodeado | ✓ hardcoded credential | ✓ hardcoded credential | ✓ secret detection | ✓ secret exposure | ✓ secret scanning | n/a: la salida guardada muestra Secrets `-` |

**Conclusión de la matriz** (Parte K): ¿alguna herramienta lo detectó todo? ¿Qué
te dice eso sobre depender de una sola herramienta?

No hay una sola herramienta que cubra todas las categorías del laboratorio. Las herramientas SAST analizan patrones y flujos del código; el análisis de dependencias y el de secretos tienen otros alcances. Por eso combino revisión manual, SAST y SCA, y no tomo un resultado limpio de una herramienta como prueba de que todo está limpio.

---

## Parte J — SBOM: el iceberg medido

| Dato | Valor |
|---|---|
| Dependencias directas (`requirements.in`) | 2 (`flask`, `pyyaml`) |
| Componentes Python en el SBOM | 9 bibliotecas (`flask`, `pyyaml`, `blinker`, `click`, `colorama`, `itsdangerous`, `jinja2`, `markupsafe`, `werkzeug`) |
| Componentes totales del SBOM de antes | 10: 9 bibliotecas y el archivo de requisitos |
| Otros componentes que aparezcan en el SBOM (si los hay) y de dónde salen | `colorama` es una dependencia condicional de `click` para Windows; los transitivos llegan principalmente por `flask` |
| Formato y versión de especificación del SBOM (`bomFormat`, `specVersion`) | `bomFormat: cyclonedx`, `specVersion: 1.7` |

---

## Parte J — Triage de vulnerabilidades de dependencias (Grype)

| Paquete | Versión | Directa o transitiva (`# via`) | CVE / GHSA | Severidad | Corregida en | Explotabilidad en ReportAudit | Decisión |
|---|---|---|---|---|---|---|---|
| Werkzeug | 3.0.1 | Transitiva (`# via flask`) | GHSA-2g68-c3qc-8985 | High | 3.0.3 | VEX: `not_affected`; `debug=False` no activa el debugger vulnerable | Actualizar; lockfile final usa 3.1.9 |
| Werkzeug | 3.0.1 | Transitiva (`# via flask`) | GHSA-q34m-jh98-gwm2 | Medium | 3.0.6 | El escáner no demuestra explotabilidad en el producto | Actualizar |
| Jinja2 | 3.1.2 | Transitiva (`# via flask`) | GHSA-h75v-3vvj-5mfj | Medium | 3.1.4 | El escáner no demuestra explotabilidad en el producto | Actualizar; lockfile final usa 3.1.6 |
| Jinja2 | 3.1.2 | Transitiva (`# via flask`) | GHSA-h5c8-rqwp-cp95 | Medium | 3.1.3 | El escáner no demuestra explotabilidad en el producto | Actualizar |
| Werkzeug | 3.0.1 | Transitiva (`# via flask`) | GHSA-f9vj-2wh5-fj8j | Medium | 3.0.6 | El escáner no demuestra explotabilidad en el producto | Actualizar |
| Werkzeug | 3.0.1 | Transitiva (`# via flask`) | GHSA-29vq-49wr-vm6x | Medium | 3.1.6 | El escáner no demuestra explotabilidad en el producto | Actualizar |
| Werkzeug | 3.0.1 | Transitiva (`# via flask`) | GHSA-hgf8-39gv-g3f2 | Medium | 3.1.4 | El escáner no demuestra explotabilidad en el producto | Actualizar |
| Jinja2 | 3.1.2 | Transitiva (`# via flask`) | GHSA-q2x7-8rv6-6q7h | Medium | 3.1.5 | El escáner no demuestra explotabilidad en el producto | Actualizar |
| Jinja2 | 3.1.2 | Transitiva (`# via flask`) | GHSA-cpwx-vrp4-4pq7 | Medium | 3.1.6 | El escáner no demuestra explotabilidad en el producto | Actualizar |
| Werkzeug | 3.0.1 | Transitiva (`# via flask`) | GHSA-87hc-h4r5-73f7 | Medium | 3.1.5 | El escáner no demuestra explotabilidad en el producto | Actualizar |
| Werkzeug | 3.0.1 | Transitiva (`# via flask`) | GHSA-g6x2-hccm-hh4m | Medium | 3.1.9 | El escáner no demuestra explotabilidad en el producto | Actualizar |
| Jinja2 | 3.1.2 | Transitiva (`# via flask`) | GHSA-gmj6-6f8f-6699 | Medium | 3.1.5 | El escáner no demuestra explotabilidad en el producto | Actualizar |
| Flask | 3.0.0 | Directa (`# via -r requirements.in`) | GHSA-68rp-wp8r-4726 | Low | 3.1.3 | El escáner no demuestra explotabilidad en el producto | Actualizar; lockfile final usa 3.1.3 |

**Comparación con Dependabot** (Parte H): ¿las alertas coinciden con Grype? Explica
cualquier diferencia.

El SBOM y Grype de antes muestran 13 avisos en Flask, Jinja2 y Werkzeug; el PR #20 actualizó las dependencias y el lockfile final fija Flask 3.1.3, Jinja2 3.1.6 y Werkzeug 3.1.9. Grype sobre el SBOM posterior no encuentra vulnerabilidades. Dependabot agrupa y presenta avisos según el grafo de GitHub, mientras Grype lista los identificadores detectados en el SBOM; no afirmo que el número de alertas de ambas herramientas coincida. El VEX adjunto se refiere expresamente a Werkzeug 3.0.1 del baseline, no a la versión final.

**Documento VEX:** copia `plantillas/reportaudit.openvex.json` a
`docs/evidencias/`, rellénalo, enlázalo aquí y resume en una frase la
justificación.

Se crea el archivo `docs/evidencias/reportaudit.openvex.json` a partir de la plantilla, con el identificador del producto y una justificación que marca la vulnerabilidad como `not_affected` porque no aparece en la ruta ejecutable del servicio. La justificación es: la vulnerabilidad no es explotable en ReportAudit porque el código vulnerable no se usa en el flujo de ejecución del producto y la amenaza real está en el código local introducido intencionalmente para el laboratorio, no en una dependencia operativa del sistema.

---

## Parte L y M — Antes y después

| Medida | Antes | Después |
|---|---|---|
| Hallazgos de Semgrep en `app/` | El expediente no contiene una salida cuantitativa del escaneo | Pendiente de guardar el resultado actual; el bloqueo de un commit requiere adjuntar la captura |
| CodeQL (Security → Code scanning) | El PR #21 corrigió el código; el total de alertas de `main` no está en la evidencia local | El análisis CodeQL del run [#41](https://github.com/EnriqueBDeL/reportaudit-lab/actions/runs/46300189677) terminó en verde; el estado `Fixed` de cada alerta debe comprobarse en Security |
| SonarQube Cloud (rama main) | Recuento del panel no disponible en esta evidencia | El job del run #41 terminó en verde, pero el análisis se omitió porque `SONAR_CI_ENABLED` no está activado; no equivale a un análisis limpio |
| Security Hotspots de SonarQube Cloud | Recuento del panel no disponible | Pendiente: activar el análisis CI después de desactivar Automatic Analysis y revisar los hotspots en SonarCloud |
| Vulnerabilidades de Grype sobre el SBOM | 13 (1 High, 11 Medium y 1 Low) | 0 (`docs/evidencias/grype-despues.txt`) |
| `pip-audit` sobre `requirements.txt` | Baseline vulnerable documentado por Grype; no hay salida previa de pip-audit guardada | 0 conocidas (`docs/evidencias/pip-audit-despues.txt`); el job SCA del run #41 también terminó en verde |
| Trivy sobre `requirements.txt` | 13 vulnerabilidades; la columna Secrets indica `-` (no escaneado) | 0 vulnerabilidades en `requirements.txt` (`docs/evidencias/trivy-despues.txt`) |
| Alertas abiertas de Dependabot | Recuento histórico del panel no disponible; el PR #20 de actualizaciones se fusionó | Pendiente de comprobar el recuento actual en Security → Dependabot |

El run #41 de `main` terminó con los cuatro jobs de protección en verde (SonarQube Cloud, CodeQL, pip-audit y Gitleaks). Sin embargo, el log confirma que el análisis SonarQube se saltó hasta configurar `SONAR_CI_ENABLED=true`; no se debe presentar ese check verde como prueba de que Sonar analizó el código. Los informes locales posteriores sí verifican 0 vulnerabilidades de Grype, Trivy y pip-audit. Los recuentos de CodeQL, SonarCloud y Dependabot siguen dependiendo de sus paneles.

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
   No necesariamente: cada herramienta tiene reglas y alcances distintos. SonarQube, CodeQL y Semgrep detectaron los hallazgos de código anotados; Trivy no es aplicable a H1-H4, que son fallos de código, no vulnerabilidades de paquetes. Para H5 y H6, el informe conservado indica `Secrets: -`, es decir, que esa ejecución no escaneó secretos; no se puede atribuir a Trivy ni una detección ni un fallo de detección.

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
    No es por sí mismo una vulnerabilidad: la ejecución del 29-11-2026 da una puntuación global de 7.4/10 y Maintained=0 porque el repositorio tiene menos de 90 días. License, CII-Best-Practices y Fuzzing también obtienen 0; Contributors obtiene 3. Packaging, Signed-Releases y Branch-Protection aparecen como `-1` (no evaluado/no disponible, no como cero). Son indicadores que requieren contexto: el 0 en Maintained describe la antigüedad del proyecto, no una explotación.

17. **Compara tu expediente de evidencias (Parte T) con el hallazgo B5 de esta bitácora: ¿qué evidencia imaginaste que ahora existe de verdad, y cuál sigue sin existir?**
    En B5 identifiqué la clave de API escrita en el código. Ahora el código lee las credenciales desde variables de entorno y el workflow incluye un análisis de secretos con Gitleaks; además, el expediente contiene evidencias del análisis de dependencias y el VEX. Sin embargo, no consta una prueba de que las credenciales reales se hayan rotado o revocado, ni están guardados aquí todos los informes posteriores y resultados de los paneles. Quitar una clave del código no demuestra que haya dejado de ser válida ni elimina su presencia del historial.

## Parte O — Política de seguridad y divulgación

`SECURITY.md` está en el repositorio y explica el canal de reporte. La existencia del archivo no demuestra por sí sola que Private vulnerability reporting esté activado en Settings → Security. Comprueba esa opción en GitHub y conserva la captura o el enlace de la página de política.

## Parte P — Puertas de CI y revisión externa

El run [#41 de `main`](https://github.com/EnriqueBDeL/reportaudit-lab/actions/runs/46300189677) terminó con los cuatro jobs requeridos en verde. El job de SonarQube omitió el análisis por no estar activada la variable `SONAR_CI_ENABLED`; para tener un análisis real hay que desactivar Automatic Analysis, configurar `SONAR_TOKEN` y activar esa variable. No he localizado en `docs/evidencias/` la captura del PR de prueba con SCA en rojo ni la del commit bloqueado por Semgrep; deben añadirse si el profesor las exige. La descripción de PR #21 contiene la sección de impacto, pero no enlaza el archivo VEX ni declara los nombres de las credenciales que deben rotarse; falta actualizarla en GitHub.

La API pública de GitHub registra al menos una aprobación en cada uno de los doce PRs requeridos (#15, #16, #17, #20, #21, #22, #23, #24, #26, #27, #28 y #31). Eso no demuestra por sí solo que el revisor sea el compañero ni que `main` tenga ahora mismo la protección configurada: verifica la identidad del revisor, la colaboración y los settings de la rama.

## Parte Q — Aviso privado GHSA del simulacro

El borrador no se puede verificar desde los archivos locales. En GitHub, confirma que sigue en estado Draft y que incluye el paquete `reportaudit`, versiones afectadas `< 1.0.0`, versión corregida `1.0.0`, CWE-89, CVSS calculado y créditos al compañero descubridor. No solicites un CVE ni publiques el aviso del simulacro.

## Parte R — Release y atestaciones

El tag remoto `v1.0.0` existe, pero la consulta de Releases devuelve 404: todavía no hay una Release con paquete, SBOM, `SHA256SUMS` y los dos bundles Sigstore. El workflow de publicación ya incluye `workflow_dispatch` en esta rama para poder ejecutarlo con `--ref v1.0.0` después de fusionar el cambio. Hasta que aparezcan los assets y se verifiquen, esta parte sigue pendiente.

## Parte S — OpenSSF Scorecard

La ejecución [Scorecard #7](https://github.com/EnriqueBDeL/reportaudit-lab/actions/runs/46300189636) finalizó correctamente para el commit de `main` del 29-11-2026. La API de Scorecard registra 7.4/10. Las cinco puntuaciones bajas son Maintained=0, License=0, CII-Best-Practices=0, Fuzzing=0 y Contributors=3. Maintained=0 se debe a que el repositorio tiene menos de 90 días; Packaging, Signed-Releases y Branch-Protection figuran como no evaluados, por lo que la puntuación no prueba el estado de esos requisitos. En esa medición, Pinned-Dependencies obtuvo 6 porque el workflow principal aún usaba referencias de versión flotantes; el cambio local las fija ahora a SHA completos, pero su mejora solo se podrá confirmar con un nuevo run después de fusionarlo.

## Parte T — Expediente de evidencias

El índice CRA está en [`docs/cra/expediente-evidencias.md`](cra/expediente-evidencias.md). Incluye los enlaces a la evidencia local y a GitHub, distingue lo demostrado de lo pendiente y ofrece comandos para repetir los análisis. El expediente no es una declaración de conformidad ni sustituye las comprobaciones de Settings y Security en GitHub.
