---
name: quality
description: Estandar de verificacion de calidad para Codex. Carga este skill antes de verificar un proyecto con Spec Kit, Spring Boot/Gradle o Node/Next.js.
---

# Skill: Quality

Este skill define como Codex verifica si una implementacion real esta lista.
No es un slash command de Claude. En Codex se invoca asi:

```text
$quality verifica <ruta-del-proyecto>
```

o con una instruccion equivalente:

```text
Usa el skill quality y verifica <ruta-del-proyecto>
```

## Regla principal

El trabajo del verificador es reunir evidencia honesta. No se aprueba por opinion.
Si falta evidencia, el resultado del punto afectado es `desconocido` o `incumple`,
nunca `cumple`.

No edites el codigo del proyecto auditado. La salida permitida de la verificacion es
`<proyecto>/quality-output/verification.json` y, si se solicita, un reporte derivado.

## Definition of Done

Un proyecto pasa solo si los tres pilares tienen evidencia:

- Pruebas: la suite relevante pasa y la cobertura alcanza el umbral acordado.
  El umbral por defecto es `QUALITY_MIN_COVERAGE=80`.
- Seguridad: no hay vulnerabilidades criticas confirmadas y no hay secretos
  versionables en el codigo/configuracion.
- Criterios: cada `FR-xxx`, escenario de aceptacion y edge case relevante del
  `spec.md` esta cubierto por una prueba o evidencia verificable.

## Deteccion de stack

Antes de ejecutar comandos, identifica el stack por archivos reales:

- Spring Boot/Gradle: `build.gradle`, `settings.gradle`, `gradlew`, `src/main/java`.
- Node/Next.js: `package.json`, `next.config.*`, `src/app`, `jest.config.*`,
  `prisma/schema.prisma`.

Si el proyecto no coincide con esos stacks, no inventes comandos. Reporta que el
stack no esta soportado por este skill y enumera que evidencia si pudiste reunir.

## Flujo para Spring Boot + Gradle

1. Lee `specs/**/spec.md` y `.specify/memory/constitution.md` si existe.
2. Ejecuta desde la raiz del proyecto:

```bash
./gradlew test jacocoTestReport
```

3. Lee cobertura desde:

```text
build/reports/jacoco/test/jacocoTestReport.xml
```

4. Escanea seguridad con Semgrep MCP sobre `src/main/java` cuando este disponible.
5. Busca secretos en `src/main`, archivos de configuracion y plantillas de entorno,
   sin imprimir valores sensibles en la respuesta.
6. Cruza cada `FR-xxx` y edge case con pruebas en `src/test`.

## Flujo para Node / Next.js / Prisma

1. Lee `package.json`, `specs/**/spec.md`, `tasks.md`, `plan.md` y
   `.specify/memory/constitution.md` si existen.
2. Ejecuta solo scripts que existan en `package.json`. Orden recomendado:

```bash
npm run lint
npm run typecheck
npm run test
npm run build
```

3. Si hay Jest, mide cobertura con:

```bash
npx jest --coverage
```

Usa `coverage/coverage-summary.json` si existe; si no, usa el resumen de consola.
No estimes cobertura.

4. Escanea seguridad con Semgrep MCP sobre archivos reales de `src`:
   `*.ts`, `*.tsx`, `*.js`, `*.jsx`. Si Semgrep falla o hace timeout, registra
   `security.semgrep_status = "error"` o `"timeout"` y no declares cero hallazgos
   por Semgrep.
5. Revisa secretos con busqueda local acotada. Excluye `node_modules`, `.next`,
   `.git`, `coverage` y artefactos de navegador. Comprueba que `.env`, `.env.local`
   y artefactos sensibles esten ignorados por Git. No imprimas secretos.
6. Cruza cada `FR-xxx`, Acceptance Scenario y Edge Case del `spec.md` con pruebas
   en `src/**/*.test.*`, `tests/**` o evidencia ejecutada. Si un requisito critico
   no tiene prueba/evidencia directa, marcala como `incumple` o `desconocido`.

## Formato de salida

Escribe la evidencia en:

```text
<proyecto>/quality-output/verification.json
```

Formato minimo:

```json
{
  "proyecto": "nombre-del-proyecto",
  "version": "0.1.0",
  "fecha": "2026-07-05",
  "commit": "abc1234",
  "stack": "node-nextjs",
  "tests": {
    "comandos": [
      {"comando": "npm run lint", "status": "passed"},
      {"comando": "npm run typecheck", "status": "passed"},
      {"comando": "npm run test", "status": "passed"},
      {"comando": "npm run build", "status": "passed"}
    ],
    "passed": 124,
    "total": 124,
    "coverage": 90.82,
    "coverage_fuente": "coverage/coverage-summary.json"
  },
  "security": {
    "fuente": "Semgrep MCP + busqueda local de secretos",
    "semgrep_status": "passed",
    "critical": 0,
    "high": 0,
    "secrets": 0,
    "hallazgos": []
  },
  "spec": "specs/001-feature/spec.md",
  "criteria": [
    {
      "id": "FR-001",
      "fuente": "spec.md - FR-001",
      "status": "cumple",
      "evidencia": "prueba X PASA"
    }
  ]
}
```

Campos duros:

- `tests.passed == tests.total`
- `tests.coverage >= QUALITY_MIN_COVERAGE`
- `security.critical == 0`
- `security.secrets == 0`
- todos los `criteria[].status == "cumple"`

Si Semgrep no responde, deja la seguridad como no confirmada aunque los secretos
locales esten limpios.

## Reporte al usuario

Reporta en lenguaje directo:

- Veredicto: `APROBADO`, `BLOQUEADO` o `NO CONFIRMADO`.
- Comandos ejecutados y resultado.
- Cobertura y fuente.
- Estado de Semgrep y secretos.
- Criterios sin evidencia.
- Archivos generados.

No digas que algo esta aprobado si una herramienta requerida fallo o quedo sin
evidencia.
