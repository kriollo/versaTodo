# AGENTS.md — versaTodo

Contexto por-repo para agentes (Hermes/OpenCode/Claude). Creado 2026-12-06 desde inspección real (composer.json, package.json, estructura). Si algo acá no calza con el código, manda el código. Convenciones generales: skill `versa-stack`.

## Stack real

- **Plataforma multiempresa de gestión empresarial** (README): PHP >=8.4 sobre versaWYS (`versawys/kernel`, `versaorm/versaorm-php`, Twig), frontend Vue 3 + TypeScript + Tailwind (pnpm workspace).
- Estructura versaWYS estándar: `index.php`, `app/`, `configs/`, `public/`, `src/`; también `versaCLI/`.
- ⚠️ `versaWYS/` en raíz parece copia/vendor del framework (trae su propio `phpunit.xml`/`rector.php`): no editar adentro; los cambios de framework van en `versaWYS` / `versawys-kernel`.
- Deploys: ver `versa_deploy.example.yml` (ejemplo, no producción).

## Comandos (scripts reales)

- PHP: `composer test` · `composer check` · `composer fix` · `composer mago:lint` / `mago:fmt` · `composer rector:check`.
- JS: `pnpm run compile` · `pnpm run lint` · `pnpm run format:check` (sin script `test` JS definido).
- Lint JS: oxlint (`.oxlintrc.json`); PHP: mago (`mago.toml`).

## Reglas de trabajo

- Multiempresa: toda consulta/modelo nuevo debe respetar aislamiento por empresa (revisar cómo filtran los existentes antes de escribir código).
- Gramática global: skill `pro-coding` (toplevel verificado, árbol limpio o parar, tests reales, sin commit/push sin pedirlo).

## Verificación

```bash
composer test
~/.hermes/skills/software-development/pro-coding/scripts/repo_check.sh . --run
```
