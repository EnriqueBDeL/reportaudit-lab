# Expediente de evidencias — ReportAudit 1.0.0
- Repositorio: https://github.com/EnriqueBDeL/reportaudit-lab
- Versión: v1.0.0
- Fecha: AAAA-MM-DD
- Responsable: TU NOMBRE Y APELLIDOS
> Índice de evidencias frente a la Cyber Resilience Act (Reglamento (UE) 2024/2847).
> No es una declaración de conformidad: dice qué está demostrado y cómo comprobarlo.
| # | Requisito | Referencia | Evidencia en ReportAudit | Enlace | Cómo lo verifica un tercero |
|---|---|---|---|---|---|
| 1 | Sin vulnerabilidades explotables conocidas al publicar | Anexo I, Parte I, 2.a | Checks SAST y SCA
en verde en el commit de v1.0.0; Grype y Trivy «después»; VEX | | |
| 2 | Configuración segura por defecto | Anexo I, Parte I, 2.b | PR de auditoría (yaml.safe_load,
secretos fuera del código); hotspots revisados | | |
| 3 | Protección frente a accesos no autorizados | Anexo I, Parte I, 2.d | Credenciales en variables de
entorno; regla propia de Gitleaks; push protection | | |
| 4 | Identificar y documentar los componentes (SBOM) | Anexo I, Parte II, 1 | SBOM CycloneDX atestado en
la Release v1.0.0 | | |
| 5 | Corregir las vulnerabilidades sin demora | Anexo I, Parte II, 2 | Dependabot activo; PR de
dependencias fusionado; puerta SCA obligatoria | | |
| 6 | Pruebas y revisiones periódicas | Anexo I, Parte II, 3 | Pipeline en cada PR; Scorecard semanal | |
|
| 7 | Información sobre vulnerabilidades corregidas | Anexo I, Parte II, 4 | Borrador de aviso del
simulacro (en un caso real, se publicaría con la versión corregida) | | |
| 8 | Política de divulgación coordinada | Anexo I, Parte II, 5 | SECURITY.md y canal privado activado |
| |
| 9 | Dirección de contacto para vulnerabilidades | Anexo I, Parte II, 6 | SECURITY.md → Report a
vulnerability | | |
| 10 | Distribución segura de las actualizaciones | Anexo I, Parte II, 7 | Release firmada: SHA256SUMS y
procedencia Sigstore | | |
| 11 | Período de soporte declarado | Art. 13.8 | SECURITY.md → Supported versions | | |
| 12 | Trazabilidad: cada cambio nace de un Issue y entra por un PR revisado | Buena práctica (no es un
requisito literal) | Milestone «Lab 1 - Secure supply chain» con sus Issues cerrados; PRs aprobados;
protección de main | | |
## Lo que este expediente todavía no incluye
La evaluación de riesgos documentada, la documentación técnica completa del Anexo VII, la declaración UE
de conformidad y el marcado CE. Los estudiaste en la Práctica 2.
