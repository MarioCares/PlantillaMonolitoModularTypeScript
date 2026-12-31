# Himnario MonteSanto

- Leer `ARQUITECTURA_BASE_WEB.md` antes de implementar; contiene las decisiones técnicas reutilizables.
- Leer `docs/architecture.md` antes de modificar límites de módulos.
- Toda implementación propia vive en `src/`; tests unitarios junto al código.
- `domain` no importa infraestructura, contratos HTTP ni librerías de UI.
- `application` depende de dominio y de interfaces propias; nunca importa `backend`.
- `frontend` usa contratos, nunca entidades ni repositorios del servidor.
- Axios se importa solo desde `shared/frontend/http`; Better Auth solo en `identity`.
- Cada módulo es dueño de sus tablas. El esquema global se compone en `shared/backend/database/schema.ts`.
- Errores de negocio: `{ success: false, error: { code, message, details? } }`.
- Listados paginados y filtrados en SQL. Las escrituras auditables deben ser atómicas.
- No editar manualmente `routeTree.gen.ts`, `auth.schema.ts`, migraciones o tipos de Wrangler.
- No agregar secretos, letras de himnos ni material musical al esqueleto.
- Validar con `pnpm check`, `pnpm build` y `pnpm worker:check`.
- No ejecutar migraciones remotas, crear usuarios reales, desplegar ni publicar sin autorización.
- No agregar automáticamente al staging archivos que el usuario no haya seleccionado.
