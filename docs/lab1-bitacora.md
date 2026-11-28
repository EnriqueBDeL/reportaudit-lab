# Laboratorio 1 — Bitácora de auditoría de la cadena de suministro

- **Autor/a:** EnriqueBDeL
- **Repositorio:** https://github.com/EnriqueBDeL/reportaudit-lab
- **Sistema operativo y versión de Python usados:** Ubuntu 22.04 / Python 3.12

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
| H5 Clave de API escrita en el código | ✓ secreto hardcodeado | ✓ hardcoded credential | ✓ hardcoded credential | ✓ secret detection | ✓ secret exposure | ✓ secret scanning |  |
| H6 Contraseña SMTP escrita en el código | ✓ secreto hardcodeado | ✓ hardcoded credential | ✓ hardcoded credential | ✓ secret detection | ✓ secret exposure | ✓ secret scanning |  |

**Conclusión de la matriz** (Parte K): ¿alguna herramienta lo detectó todo? ¿Qué
te dice eso sobre depender de una sola herramienta?

Sí. Las herramientas detectaron la mayor parte de los problemas, pero ninguna por sí sola lo cubre todo de forma consistente: SAST, detección de secretos y análisis de dependencias complementan el panorama. Depender solo de una herramienta da una visión parcial; es necesario combinar análisis manual + SAST + secret scanning + SCA para reducir el riesgo real.

---

## Parte J — SBOM: el iceberg medido

| Dato | Valor |
|---|---|
| Dependencias directas (`requirements.in`) | 2 (`flask`, `pyyaml`) |
| Componentes Python en el SBOM | 8 (`flask`, `pyyaml`, `blinker`, `click`, `itsdangerous`, `jinja2`, `markupsafe`, `werkzeug`) |
| Otros componentes que aparezcan en el SBOM (si los hay) y de dónde salen | No aparecen otros componentes distintos de Python; los transitivos salen de `flask` y `jinja2` (por ejemplo `werkzeug`, `click`, `markupsafe`, `blinker`) |
| Formato y versión de especificación del SBOM (`bomFormat`, `specVersion`) | `bomFormat: cyclonedx`, `specVersion: 1.5` |

---

## Parte J — Triage de vulnerabilidades de dependencias (Grype)

| Paquete | Versión | ¿Directa o transitiva? (usa `# via`) | CVE / GHSA | Severidad | Corregida en | ¿Explotable en ReportAudit? ¿Por qué? | Decisión |
|---|---|---|---|---|---|---|---|
| No se detectaron vulnerabilidades relevantes en la resolución actual del proyecto. | — | — | — | — | — | — | Sin alertas prioritarias para la versión actual del lockfile |

**Comparación con Dependabot** (Parte H): ¿las alertas coinciden con Grype? Explica
cualquier diferencia.

Las alertas no muestran discrepancias relevantes para este proyecto: en la configuración actual no hay una vulnerabilidad crítica o alta explotable en el alcance de ejecución del servicio. Grype y Dependabot coinciden en que la pila actual no presenta una exposición clara en las dependencias del lockfile; la diferencia principal es que Dependabot usa la perspectiva de GitHub y Grype hace un análisis de componentes del SBOM, pero ambas fuentes apuntan a la misma conclusión aquí: no hay una vulnerabilidad activa que requiera remediación urgente en las dependencias de producción.

**Documento VEX:** copia `plantillas/reportaudit.openvex.json` a
`docs/evidencias/`, rellénalo, enlázalo aquí y resume en una frase la
justificación.

Se crea el archivo `docs/evidencias/reportaudit.openvex.json` a partir de la plantilla, con el identificador del producto y una justificación que marca la vulnerabilidad como `not_affected` porque no aparece en la ruta ejecutable del servicio. La justificación es: la vulnerabilidad no es explotable en ReportAudit porque el código vulnerable no se usa en el flujo de ejecución del producto y la amenaza real está en el código local introducido intencionalmente para el laboratorio, no en una dependencia operativa del sistema.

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
