# AGENTS Guide for `waimai`
This file is for agentic coding assistants working in this repository.
Scope: entire repo at `/Users/muyu/Code/waimai`.

## 1) Repository Layout
- `backend/sky-take-out`: Java Spring Boot multi-module backend (Maven).
- `frontend`: Vue 2 + TypeScript admin frontend (Vue CLI, Jest, Cypress).
- `mp-weixin`: WeChat Mini Program source.
- `frontend-nginx`: Nginx source/config folder used for deployment artifacts.
- `sql`: SQL scripts/data.

## 2) Tooling Assumptions
- Backend uses Maven parent `pom.xml` with modules `sky-common`, `sky-pojo`, `sky-server`.
- Frontend uses npm scripts from `frontend/package.json`.
- Frontend has both `yarn.lock` and `package-lock.json`; prefer `npm` unless instructed.
- TypeScript is configured with `strict: false` in `frontend/tsconfig.json`.

## 3) Build / Lint / Test Commands
Run commands in the correct subdirectory.

### Frontend (`/Users/muyu/Code/waimai/frontend`)
- Install deps: `npm install`
- Dev server: `npm run serve`
- Production build: `npm run build`
- UAT build: `npm run build:uat`
- Lint: `npm run lint`
- Unit tests: `npm run test:unit`
- E2E tests: `npm run test:e2e`

Single-test (frontend, important):
- Single test file: `npm run test:unit -- tests/unit/utils/validate.spec.ts`
- Single test by name:
  - `npm run test:unit -- --testPathPattern=tests/unit/utils/validate.spec.ts --testNamePattern="isExternal"`

### Backend (`/Users/muyu/Code/waimai/backend/sky-take-out`)
- Build all modules: `mvn clean package`
- Build without tests: `mvn clean package -DskipTests`
- Run backend app module: `mvn -pl sky-server spring-boot:run`
- Run all tests: `mvn test`

Single-test (backend, important):
- Single test class: `mvn -pl sky-server -Dtest=EmployeeServiceImplTest test`
- Single test method:
  - `mvn -pl sky-server -Dtest=EmployeeServiceImplTest#login_should_fail_when_password_wrong test`

### Mini Program (`/Users/muyu/Code/waimai/mp-weixin`)
- No standard npm/maven scripts were found here.
- Usually run/debug in WeChat DevTools using `project.config.json`.

## 4) Formatting & Style Sources of Truth
Frontend style config files:
- `frontend/.editorconfig`
- `frontend/.prettierrc.json` (`singleQuote: true`, `semi: false`)
- `frontend/.eslintrc.js` (Vue + TypeScript + Standard rules with spacing relaxations)

Backend style:
- No Checkstyle/Spotless config found.
- Follow existing package/class conventions in `com.sky.*` modules.

## 5) General Code Guidelines
- Match existing file style before introducing new conventions.
- Keep edits minimal and scoped to the task.
- Avoid broad refactors unless requested.
- Do not add license headers.
- Preserve Chinese comments/docs where surrounding code uses Chinese.
- Keep new dependencies minimal and justified.

## 6) Frontend Guidelines (Vue2 + TS)
### Imports
- Prefer alias imports from `@/` for project source.
- Import order when practical:
  1) framework/libs (`vue`, `element-ui`, etc.)
  2) internal aliases (`@/...`)
  3) relative imports (`./...`)
- Use single quotes.

### Formatting
- Use 2-space indentation.
- Avoid semicolons unless the target file already uses them consistently.
- Keep object/property quoting consistent with nearby code.
- Keep SFC section order: `<template>`, `<script>`, `<style>`.

### Types
- Prefer explicit types for public function params/returns.
- Since `strict` is disabled, avoid adding new `any` unless unavoidable.
- Keep compatibility with class-style components (`vue-property-decorator`).

### Naming
- Vue component names: PascalCase.
- Utility functions/variables: camelCase.
- Constants: UPPER_SNAKE_CASE when truly constant.

### Error Handling
- Reuse axios interceptor flow in `frontend/src/utils/request.ts`.
- Preserve auth handling semantics (401 routes to login).
- Do not silently swallow promise rejections.

### Tests
- Unit tests live in `frontend/tests/unit`.
- Place tests near domain (`components/` vs `utils/`).
- Use behavior-oriented test names.

## 7) Backend Guidelines (Spring Boot)
### Project Structure
- `sky-server`: controllers/services/mappers/config/runtime.
- `sky-common`: shared constants/utils/exceptions/result wrappers/properties.
- `sky-pojo`: DTO/VO/entity models.

### Imports & Dependencies
- Follow current injection style (mostly field injection via `@Autowired`).
- Continue using Lombok where already present (`@Data`, `@Builder`, `@Slf4j`).
- Reuse constants from `com.sky.constant.*` rather than hardcoding literals.

### Naming
- Keep suffix conventions: `*Controller`, `*Service`, `*Mapper`.
- Keep DTO/VO/Entity naming aligned with existing packages.
- Keep mapper XML IDs and Java mapper methods aligned.

### Error Handling
- Throw business exceptions from `com.sky.exception` for domain failures.
- Let `GlobalExceptionHandler` convert to `Result.error(...)`.
- Controller methods should generally return `Result<T>`.
- Log key failure context with `log.error(...)`; never log secrets.

### API Conventions
- Keep Swagger annotations where present (`@Api`, `@ApiOperation`).
- Preserve admin/user namespace split (`/admin/*`, `/user/*`).

## 8) Security & Secrets
- Do not commit real credentials or private keys.
- Treat `application-dev.yml` as sensitive even if it contains placeholders.
- Do not print passwords, tokens, or key material in logs/tests.

## 9) Cursor / Copilot Rules Check
At generation time, no repository rules were found at:
- `.cursor/rules/`
- `.cursorrules`
- `.github/copilot-instructions.md`

If these files appear later, treat them as higher-priority repo instructions.

## 10) Practical Agent Workflow
- Identify target module first (`frontend` vs `backend/sky-take-out`).
- Prefer focused validation first, then broader checks.
- Frontend: run `npm run lint` + targeted `npm run test:unit -- ...`.
- Backend: run targeted `mvn -pl sky-server -Dtest=... test` when tests exist.
- Keep patches scoped and avoid unrelated edits.
