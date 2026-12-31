# Base técnica y arquitectura para aplicaciones web

**Versión del documento:** 1.0.  
**Estado:** referencia reutilizable de las decisiones adoptadas en Himnario MonteSanto.  
**Alcance:** iniciar otro proyecto sin analizar el código de un proyecto anterior.

Este documento es autocontenido: establece arquitectura, tecnologías, responsabilidades,
convenciones, configuración, validación y lecciones incorporadas. Los enlaces externos
son material de consulta; no se necesita otro repositorio para comprender las decisiones.

## 1. Cómo usar esta referencia en un nuevo proyecto

1. Copiar este archivo a la raíz del nuevo repositorio.
2. Referenciarlo desde `AGENTS.md` para que se lea antes de implementar.
3. Definir nombre, carpeta, módulos funcionales y requisitos del nuevo producto.
4. Consultar las versiones estables disponibles y sus requisitos de compatibilidad.
5. Implementar el esqueleto descrito aquí; agregar cada carpeta cuando tenga código real.
6. Completar las comprobaciones de la sección 18 y registrar cualquier desviación.

Instrucción sugerida para el nuevo chat:

> Lee ARQUITECTURA_BASE_WEB.md y úsalo como referencia técnica para crear este proyecto.
> Conserva el stack, las reglas de dependencia y las correcciones documentadas.
> Verifica las versiones estables actuales antes de instalar y documenta las diferencias.
> No necesitas revisar el repositorio de otro proyecto.

Instrucción mínima para el nuevo `AGENTS.md`:

```markdown
- Antes de implementar o cambiar la arquitectura, leer ARQUITECTURA_BASE_WEB.md.
- Conservar dominio y aplicación independientes de infraestructura.
- Documentar las diferencias deliberadas respecto de la base.
```

Las instrucciones explícitas del usuario y los requisitos del nuevo proyecto prevalecen.
La referencia define decisiones por defecto, no implica que todo producto tenga los mismos
módulos, permisos o necesidades. No copiar datos, cuentas, secretos ni recursos del proyecto
de origen. Para consultarlo en otro entorno, el archivo debe estar disponible allí.

## 2. Arquitectura general

Se adopta un **monolito modular** con una SPA React y una API Hono, desplegados juntos
en **Cloudflare Workers con Static Assets**. Los módulos comparten repositorio y despliegue,
pero mantienen separadas sus responsabilidades y dependencias.

```text
Navegador
  └── Cloudflare
       ├── Archivos estáticos de dist/ → React SPA
       └── /api/* → Worker → Hono → casos de uso → repositorios → Neon PostgreSQL
```

- Renderizado del frontend en el navegador.
- API de negocio bajo `/api/v1`.
- Cliente y API bajo el mismo origen en producción.
- Fallback de navegación de la SPA para abrir sus rutas directamente.
- `/api/*` se ejecuta primero en el Worker; una ruta API inexistente devuelve JSON 404.
- Aplicación de principios de Clean Architecture y DDD de forma pragmática.
- No introducir SSR, microservicios, colas o contenedores como requisitos del esqueleto.
- Agregar abstracciones cuando resuelvan una necesidad concreta, no para llenar el árbol.

La elección permite mantener un despliegue sencillo y probar la lógica sin depender
de React, Hono, el proveedor de autenticación ni una base remota.

## 3. Stack y responsabilidad de cada herramienta

| Área                    | Tecnología adoptada                              | Responsabilidad                                                  |
| ----------------------- | ------------------------------------------------ | ---------------------------------------------------------------- |
| Lenguaje                | TypeScript estricto                              | Tipado del frontend y backend                                    |
| Runtime de herramientas | Node.js                                          | Desarrollo, generación y scripts; no reemplaza al runtime Worker |
| Paquetes                | pnpm + lockfile                                  | Instalación reproducible                                         |
| Frontend                | React + React DOM                                | Presentación y estado de pantalla                                |
| Compilación             | Vite + plugin React                              | Servidor de desarrollo y SPA estática                            |
| Navegación              | TanStack Router                                  | Rutas tipadas por archivos y división de código                  |
| Estado remoto           | TanStack Query                                   | Consultas, mutaciones, caché y estados de carga/error            |
| HTTP de negocio         | Axios                                            | Cliente centralizado y normalización de errores                  |
| Formularios             | React Hook Form                                  | Estado, errores y envío                                          |
| Validación              | Zod + resolvers                                  | Contratos HTTP, variables y formularios                          |
| Estilos                 | Tailwind CSS + plugin de Vite                    | Utilidades y variables de tema                                   |
| Componentes             | Patrón shadcn/ui + Radix UI                      | Componentes locales y primitivas accesibles                      |
| Iconos                  | Lucide React                                     | Iconografía                                                      |
| Clases                  | clsx, tailwind-merge y class-variance-authority  | Composición y variantes                                          |
| API                     | Hono                                             | Rutas, middlewares y frontera HTTP                               |
| Autenticación           | Better Auth + adaptador Drizzle                  | Credenciales y sesiones                                          |
| Persistencia            | Drizzle ORM                                      | Consultas, esquemas y mapeo                                      |
| Base                    | Neon PostgreSQL                                  | Almacenamiento relacional                                        |
| Driver del Worker       | @neondatabase/serverless + drizzle-orm/neon-http | Consultas por HTTP                                               |
| Migraciones             | Drizzle Kit                                      | Generación y aplicación de SQL                                   |
| Infraestructura         | Cloudflare Workers + Wrangler                    | Runtime, assets, desarrollo y empaquetado                        |
| Calidad                 | Biome                                            | Análisis, formato e imports                                      |
| Pruebas                 | Vitest, Testing Library y jsdom                  | Lógica, HTTP y componentes                                       |
| Hooks                   | Husky + lint-staged                              | Comprobaciones locales respetando el staging                     |
| Automatización          | GitHub Actions                                   | CI y despliegue manual                                           |
| Scripts                 | tsx y dotenv                                     | Scripts TypeScript y entorno local                               |

No se adoptó TanStack Table en el esqueleto. Las tablas simples usan componentes locales;
una librería de tablas se añade cuando las necesidades lo justifiquen.

### Versiones y actualizaciones

- Fijar versiones exactas de dependencias directas y versionar `pnpm-lock.yaml`.
- Fijar pnpm mediante `packageManager` y Node mediante `.node-version` y `engines`.
- CI instala con `pnpm install --frozen-lockfile`.
- Las versiones de Router, su plugin y su CLI se verifican individualmente: sus números
  publicados pueden ser diferentes. No asumir que todos comparten el mismo número.
- Mantener los tipos de Node alineados con la versión mayor del runtime de herramientas.
- Antes de actualizar una versión mayor, revisar cambios relevantes y verificar tipos,
  pruebas, compilaciones y arranque del Worker.
- No presentar una versión antigua como obligatoria por compatibilidad sin comprobarlo.
- Las excepciones de antigüedad de publicaciones en pnpm deben ser específicas de paquete
  y versión. No convertir las excepciones de un proyecto en una desactivación global.
- Autorizar explícitamente los scripts de instalación necesarios. En esta base son
  `esbuild` y `workerd`, declarados mediante `allowBuilds` en pnpm.

El inventario de la sección 21 es una fotografía de una combinación comprobada,
no una declaración permanente sobre qué versión es la más reciente.

## 4. Estructura del repositorio

```text
proyecto/
├── ARQUITECTURA_BASE_WEB.md
├── AGENTS.md
├── README.md
├── .github/workflows/
│   ├── ci.yml
│   └── deploy.yml
├── .husky/
│   ├── pre-commit
│   └── pre-push
├── docs/
│   ├── architecture.md
│   └── development.md
├── drizzle/                          # Migraciones y metadatos generados
├── public/
├── src/
│   ├── main.tsx
│   ├── index.css
│   ├── routeTree.gen.ts              # Generado
│   ├── app/
│   │   ├── frontend/
│   │   │   ├── router.tsx
│   │   │   ├── providers.tsx
│   │   │   └── query-client.ts
│   │   └── backend/
│   │       ├── app.ts
│   │       ├── app-env.ts
│   │       ├── worker.ts
│   │       ├── env.ts
│   │       └── composition.ts
│   ├── routes/
│   │   ├── __root.tsx
│   │   ├── index.tsx
│   │   ├── login.tsx
│   │   └── _authenticated.tsx
│   ├── modules/
│   │   ├── identity/
│   │   └── <modulo-funcional>/
│   │       ├── domain/
│   │       │   ├── entities/
│   │       │   ├── value-objects/
│   │       │   └── errors/
│   │       ├── application/
│   │       │   ├── use-cases/
│   │       │   ├── ports/
│   │       │   ├── inputs/
│   │       │   └── outputs/
│   │       ├── contracts/
│   │       ├── backend/
│   │       │   ├── routes/
│   │       │   ├── mappers/
│   │       │   ├── persistence/
│   │       │   └── composition.ts
│   │       └── frontend/
│   │           ├── api/
│   │           ├── hooks/
│   │           ├── components/
│   │           ├── forms/
│   │           └── pages/
│   ├── shared/
│   │   ├── domain/
│   │   ├── application/
│   │   ├── contracts/
│   │   ├── backend/
│   │   │   ├── database/
│   │   │   │   ├── db.ts
│   │   │   │   └── schema.ts
│   │   │   └── http/
│   │   └── frontend/
│   │       ├── http/
│   │       ├── hooks/
│   │       └── ui/
│   └── components/ui/                # Componentes base locales de UI
├── tests/
│   ├── integration/
│   └── support/
├── .env.example
├── .dev.vars.example
├── .node-version
├── .npmrc
├── .editorconfig
├── .gitattributes
├── .gitignore
├── biome.json
├── components.json
├── drizzle.config.ts
├── index.html
├── package.json
├── pnpm-lock.yaml
├── pnpm-workspace.yaml
├── tsconfig.json
├── vite.config.ts
├── vitest.config.ts
├── worker-configuration.d.ts           # Generado
└── wrangler.jsonc
```

Las pruebas unitarias van junto a su código. Toda implementación propia de la aplicación,
incluidos comandos de aprovisionamiento, vive en `src/`. Las carpetas de negocio se crean
con contenido real; el árbol describe destinos, no exige directorios vacíos.

## 5. Responsabilidades y dependencias

| Área          | Contiene                                                              | Puede depender de                                |
| ------------- | --------------------------------------------------------------------- | ------------------------------------------------ |
| `domain`      | Entidades, objetos de valor, invariantes y errores puros              | Dominio propio y compartido                      |
| `application` | Casos de uso, entradas/salidas e interfaces de repositorios/servicios | Aplicación y dominio                             |
| `contracts`   | Esquemas Zod y tipos de transporte                                    | Zod y contratos compartidos                      |
| `backend`     | Hono, adaptadores, Drizzle, proveedores, mappers y composición        | Aplicación, dominio, contratos e infraestructura |
| `frontend`    | Presentación, formularios, hooks y funciones HTTP                     | Frontend, contratos y librerías de cliente       |
| `app`         | Configuración y ensamblado del sistema                                | Piezas necesarias para componer la aplicación    |

Reglas concretas:

- Dominio y aplicación no importan React, Hono, Axios, Drizzle, Better Auth ni variables
  de entorno. Tampoco conocen estados HTTP o contextos de solicitud.
- Los casos de uso definen tipos propios; no importan DTO desde `backend`.
- La persistencia vive en `backend/persistence`, nunca dentro de `domain`.
- El frontend puede compartir contratos de transporte, pero no importa entidades,
  repositorios ni implementaciones del servidor.
- Cada módulo es dueño de sus tablas. Las interacciones entre módulos pasan por sus
  interfaces o casos de uso, sin acceder directamente a tablas ajenas.
- Usar inyección explícita mediante constructores y funciones de composición.
- Los tests de arquitectura comprueban los límites que puedan verificarse estáticamente.
- `shared` conserva la separación de capas; no se convierte en un contenedor de funciones
  sin dueño. Una pieza se comparte cuando su responsabilidad es realmente transversal.

## 6. Recorrido de una operación

```text
Página y formulario
  → validación y normalización de entrada
  → hook TanStack Query
  → función de API del módulo
  → Axios centralizado
  → ruta Hono
  → requireAuth y requireRole, si corresponden
  → contrato HTTP validado en el servidor
  → mapper a entrada del caso de uso
  → caso de uso y reglas de dominio
  → interfaz de repositorio
  → adaptador Drizzle
  → PostgreSQL
  → salida del caso de uso y DTO HTTP
  → respuesta, invalidación de caché y actualización de interfaz
```

Las rutas se encargan del transporte y la composición; las reglas de negocio pertenecen
al dominio y a la coordinación de aplicación. Los mappers convierten objetos de valor,
fechas y filas persistidas sin filtrar detalles del ORM al resto del sistema.

## 7. Contratos, validación y errores

Formato de éxito de la API de negocio:

```json
{ "success": true, "data": {} }
```

Formato de error:

```json
{
	"success": false,
	"error": {
		"code": "VALIDATION_ERROR",
		"message": "Revisa los datos ingresados.",
		"details": { "fieldErrors": {} }
	}
}
```

`details` es opcional. El cliente lee `error.message`, no `message` en la raíz.
Los códigos identifican el problema; los mensajes son apropiados para el usuario.

| Tipo de problema                              | Respuesta                |
| --------------------------------------------- | ------------------------ |
| Validación o regla de dominio inválida        | 400                      |
| Falta de sesión                               | 401                      |
| Permisos insuficientes                        | 403                      |
| Recurso o ruta inexistente                    | 404                      |
| Conflicto de estado o unicidad                | 409                      |
| Configuración del servicio ausente o inválida | 503                      |
| Error imprevisto                              | 500 con mensaje genérico |

- Traducir errores a HTTP en una frontera central del backend.
- No incluir credenciales, SQL, bindings, cookies ni trazas internas en las respuestas.
- El registro de errores usa metadatos mínimos; no imprimir objetos de error que puedan
  contener una URL de conexión o información privada.
- En cliente, distinguir errores de red de respuestas HTTP. La implementación de referencia
  usa `ApiError` con `code`, `message`, `status` y `details`; red sin respuesta usa estado 0.
- Validar en el servidor aunque el formulario ya haya validado en el navegador.
- Normalizar correo antes de validarlo: recortar espacios y convertirlo a minúsculas.
- Preservar la contraseña exactamente como fue ingresada, sin recortarla ni normalizarla.
- Vacío en un campo opcional se normaliza a `undefined`; `null` representa borrado solo
  cuando el contrato de la operación lo admite. Componer validadores específicos para
  correo y fecha; normalizar texto no reemplaza esa validación.
- Los DTO hacen explícita la representación de fechas y objetos de valor.

**Excepción deliberada:** `/api/v1/auth/*` conserva el contrato nativo de Better Auth,
porque lo consume su SDK oficial. No aplicar a esas respuestas el envoltorio de negocio.

## 8. Frontend y caché

### Navegación

- TanStack Router utiliza archivos en `src/routes/`.
- `routeTree.gen.ts` se genera mediante las herramientas de Router.
- El layout `_authenticated` verifica la sesión mediante `beforeLoad`.
- Una página protegida sin sesión redirige al login y conserva una ruta local de retorno.
- Rechazar destinos externos, esquemas alternativos, dobles barras iniciales, barras
  invertidas y caracteres de control. Evitar retornos al propio login o a endpoints API.
- La autorización del servidor se aplica aun cuando exista un guard de navegación.

### Estado

- React gestiona estado de pantalla: diálogos, selección y campos de búsqueda.
- TanStack Query gestiona datos del servidor, carga, errores, consultas y mutaciones.
- Claves de caché jerárquicas por módulo; agregar parámetros de búsqueda/paginación.
- Incluir el identificador de usuario en consultas privadas.
- Invalidar consultas afectadas después de escrituras exitosas.
- Limpiar la caché al iniciar sesión, cerrar sesión o cambiar de usuario.
- No conservar datos privados del usuario anterior después de una transición de sesión.

Configuración base comprobada: `staleTime` de cinco minutos, sin refetch automático al
recuperar foco, hasta un reintento en consultas salvo errores 4xx y cero reintentos
automáticos en mutaciones.

### HTTP, formularios y UI

- Única instancia Axios en `shared/frontend/http/api-client.ts`.
- `baseURL: "/api/v1"`, `withCredentials: true` y timeout de 15 segundos.
- Funciones HTTP por módulo, consumidas desde hooks; no dispersar Axios en componentes.
- Better Auth usa su cliente oficial para login, logout y sesión; no Axios.
- React Hook Form y Zod coordinan formularios, estado de envío y errores por campo.
- Componentes base en `components/ui`; composición reutilizable propia en `shared/frontend/ui`.
- shadcn usa configuración local `components.json`, Radix y variables de tema.
- En la referencia: estilo `new-york`, `rsc: false`, TSX y Lucide. La identidad visual,
  textos, paleta y fuentes se definen para cada producto, no se heredan automáticamente.
- Tailwind 4 se integra mediante `@tailwindcss/vite` y limita la detección de clases al
  código fuente: `@import "tailwindcss" source("./");` desde `src/index.css`.
- Formularios con labels, errores asociados y estados de carga y fallo visibles.

## 9. Identidad, sesiones y roles

- Encapsular Better Auth en el módulo `identity`.
- Usar una fábrica `createAuth(db, env, options)` y un adaptador `BetterAuthProvider`.
- Exponer al resto del sistema el modelo propio `AuthenticatedUser`, no los tipos del SDK.
- Modelo base: `id`, `name`, `email` y `role`.
- `requireAuth` obtiene la sesión mediante el proveedor y agrega el usuario al contexto.
- `requireRole` aplica los permisos sobre ese modelo propio.
- Roles iniciales `admin` y `member`; valor predeterminado `member`.
- Un cliente de registro no puede asignarse roles: campo adicional `role` con `input: false`.
- Registro público deshabilitado en el Worker.
- Acceso a datos privados de identidad con `Cache-Control: no-store`.
- Usar el origen de `BETTER_AUTH_URL` como origen de confianza de Better Auth.
- Las sesiones se persisten mediante el adaptador Drizzle en PostgreSQL.
- Better Auth gestiona credenciales y cookies; no duplicar ni reemplazar su lógica
  mediante tokens o almacenamiento de autenticación propios.

Configuración de referencia: autenticación por correo y contraseña, mínimo 12 caracteres
para crear contraseñas, `autoSignIn: false` y adaptador Drizzle PostgreSQL con
`transaction: false` por las capacidades del driver HTTP usado.

`autoSignIn: false` evita abrir una sesión durante el registro; no desactiva el login normal.

### Aprovisionamiento del primer administrador

- Comando local `pnpm user:create`, dentro de `identity/backend/scripts`.
- Solo ese proceso permite explícitamente `allowSignUp: true`.
- Recibir nombre, correo, rol y contraseña por entorno; nunca contraseña como argumento
  de línea de comandos ni en mensajes de salida.
- Variables: `BOOTSTRAP_USER_NAME`, `BOOTSTRAP_USER_EMAIL`, `BOOTSTRAP_USER_ROLE`
  y `BOOTSTRAP_USER_PASSWORD`.
- Si se genera una contraseña inicial, guardarla solo en un archivo local ignorado,
  por ejemplo `.env.admin.local`; nunca documentar su valor.
- Confirmar que el usuario retornado por el SDK realmente existe antes de informar éxito.
  Con el inicio automático deshabilitado, un correo duplicado puede producir una respuesta
  genérica: no asumir que esa respuesta confirma una creación.
- La asignación de rol comprueba la fila afectada mediante `returning`.
- El alta y la actualización de rol son operaciones separadas: un fallo intermedio puede
  dejar un usuario `member`. Revisar el estado antes de reintentar.
- Crear un usuario no debe dejar una sesión de aprovisionamiento activa.
- Un alta de cuenta no implica enviar invitaciones ni correo: eso no está implementado.

## 10. Persistencia, migraciones y concurrencia

- Neon PostgreSQL con `@neondatabase/serverless` y Drizzle `neon-http` dentro del Worker.
- Crear el cliente por solicitud que necesita servicios, no por cada archivo estático
  ni para el endpoint de liveness.
- El esquema de cada módulo vive en `backend/persistence/*.schema.ts`.
- `shared/backend/database/schema.ts` compone todos los esquemas.
- Mappers de persistencia separan filas SQL de entidades y salidas de aplicación.
- Listados con filtros, orden y paginación ejecutados en PostgreSQL, no después de cargar
  todos los registros en memoria.
- Contrato base: página desde 1, valor predeterminado 1; tamaño predeterminado 20,
  máximo 100; máximo de página del contrato actual 1.000.000.
- Unicidad, claves foráneas y restricciones de integridad también se implementan en SQL.
- Un chequeo previo seguido de una escritura no garantiza consistencia concurrente.
  Resolver cada operación crítica con restricciones y mecanismos adecuados en la base.

### Migraciones

1. Cambiar el esquema o la configuración de identidad.
2. Para cambios de Better Auth, ejecutar `pnpm auth:generate`.
3. Ejecutar `pnpm db:generate` y revisar el SQL.
4. Verificar el destino y aplicar `pnpm db:migrate` cuando esté autorizado.
5. Comprobar tablas y registro de migraciones sin mostrar secretos ni datos personales.

El esquema inicial contiene `user`, `session`, `account` y `verification`, más el registro
de migraciones. No duplicar tablas gestionadas por Better Auth.

La generación de su esquema usa configuración sintética offline, sin secretos ni base reales.
La aplicación de migraciones sí modifica la base indicada por `DATABASE_URL`. Drizzle Kit
puede utilizar un transporte diferente del HTTP empleado por el Worker; no asumir que el
transporte del comando de migración define la conexión de la aplicación.

No editar ni borrar manualmente migraciones aplicadas. Usar cambios compatibles con la
versión aún desplegada: expandir, migrar y retirar posteriormente lo obsoleto.

### Auditoría: decisión adoptada para futuros módulos

No existe todavía un repositorio de auditoría ni escrituras de negocio auditables en el
esqueleto de referencia. La regla acordada es persistir operación y auditoría de forma
atómica cuando la operación exija auditoría.

- No capturar un fallo de auditoría y continuar silenciosamente.
- Usar lotes transaccionales compatibles con Neon HTTP si las escrituras pueden prepararse juntas.
- No utilizar una transacción interactiva con callback sobre ese driver HTTP.
- Si la operación requiere lecturas y decisiones dentro de una transacción interactiva,
  documentar y resolver primero la decisión de transporte/consistencia.
- No presentar auditoría, bloqueos o transacciones futuras como funcionalidades ya implementadas.

## 11. Entornos, secretos y configuración

| Variable             | Uso                                | Valor en un nuevo proyecto                          |
| -------------------- | ---------------------------------- | --------------------------------------------------- |
| `DATABASE_URL`       | Conexión PostgreSQL de Neon        | Conexión propia del proyecto y entorno              |
| `BETTER_AUTH_URL`    | Origen/base de autenticación       | `http://localhost:5173` en desarrollo               |
| `BETTER_AUTH_SECRET` | Secreto del proveedor de identidad | Aleatorio, propio del entorno, mínimo 32 caracteres |

- `.env`: herramientas, Drizzle y scripts locales.
- `.dev.vars`: bindings de Wrangler local.
- Ambos archivos contienen valores coincidentes para el mismo entorno.
- Versionar únicamente `.env.example` y `.dev.vars.example`, con placeholders inválidos.
- Ignorar `.env`, `.env.*`, `.dev.vars` y `.dev.vars.*`, exceptuando sus ejemplos.
- Ningún secreto lleva prefijo `VITE_` ni se importa desde el frontend.
- Validar entorno en el servidor con Zod. Falta de configuración de servicios devuelve 503.
- No sobrescribir credenciales existentes ni copiar las de otro proyecto.
- No escribir secretos en logs, documentación, commits o artefactos de compilación.
- Usar secretos del Worker para el runtime publicado; secretos de GitHub no se convierten
  automáticamente en bindings de Cloudflare.

La implementación de referencia acepta una URL PostgreSQL, una URL HTTP/HTTPS de Better
Auth y un secreto que cumpla longitud y no sea el placeholder de ejemplo.

## 12. Desarrollo local y runtime de producción

Desarrollo:

```text
Navegador → http://localhost:5173 → Vite
                                  └── /api → http://127.0.0.1:8787 → Wrangler/Hono
```

- `pnpm dev` inicia ambos procesos con `concurrently`; si uno termina, se detiene el otro.
- Vite y Wrangler escuchan en loopback; Vite usa puerto estricto 5173.
- Usar `localhost:5173` en el navegador para coincidir con `BETTER_AUTH_URL`.
- El frontend consume URLs relativas, sin fijar el puerto del backend.
- Wrangler ejecuta el backend en el runtime local de Workers.

Producción, configuración base de Wrangler:

```jsonc
{
	"name": "nombre-unico-del-proyecto",
	"main": "src/app/backend/worker.ts",
	"compatibility_date": "2026-12-01",
	"compatibility_flags": ["nodejs_compat"],
	"assets": {
		"directory": "./dist",
		"binding": "ASSETS",
		"not_found_handling": "single-page-application",
		"run_worker_first": ["/api/*"]
	},
	"secrets": {
		"required": ["DATABASE_URL", "BETTER_AUTH_URL", "BETTER_AUTH_SECRET"]
	},
	"observability": { "enabled": true }
}
```

La fecha de compatibilidad mostrada pertenece a la combinación comprobada. Revisarla al
crear otro proyecto y regenerar tipos con `pnpm cf:types`; no cambiarla sin validar.

## 13. Composición del backend y salud

- `createApp()` construye Hono y permite inyectar servicios para pruebas.
- `worker.ts` exporta la aplicación ensamblada.
- `composition.ts` conecta DB, identidad y adaptadores concretos.
- Inicializar servicios solo para rutas que los requieren.
- Registrar el manejador global de errores y una respuesta JSON para rutas inexistentes.
- Montar Better Auth con el `Request` original y devolver su `Response` sin modificar.

| Endpoint base                       | Requisito                           | Función                         |
| ----------------------------------- | ----------------------------------- | ------------------------------- |
| `GET /api/v1/health`                | Ninguno                             | Liveness sin consultar Neon     |
| `/api/v1/auth/*`                    | Entorno y persistencia configurados | Protocolo del SDK               |
| `GET /api/v1/identity/me`           | Sesión                              | Usuario propio de la aplicación |
| `GET /api/v1/identity/admin/status` | Sesión con rol admin                | Comprobar autorización          |

El endpoint de salud no certifica conexión, migraciones ni disponibilidad de la base.

## 14. TypeScript, formato y archivos generados

Configuración base: ES2022, módulos ESNext, resolución Bundler, JSX `react-jsx`,
`strict`, `noUncheckedIndexedAccess`, comprobación de variables/parámetros sin uso,
`noFallthroughCasesInSwitch`, `verbatimModuleSyntax`, `isolatedModules`, `noEmit`
y `skipLibCheck`. Alias `@/*` hacia `src/*`, alineado en TypeScript, Vite y Vitest.

- Ejecutar `tsc --noEmit` explícitamente: compilar con Vite no reemplaza comprobar tipos.
- Los archivos con JSX llevan extensión `.tsx`.
- Biome: preset recomendado, organización de imports, tabuladores y comillas dobles.
- UTF-8 y finales de línea LF; Markdown/YAML con espacios según `.editorconfig`.
- Excluir del formato/análisis automático los artefactos generados y componentes base
  cuando corresponda a su mecanismo de generación o mantenimiento.

| Archivo o área                                | Mecanismo de mantenimiento                                            |
| --------------------------------------------- | --------------------------------------------------------------------- |
| `src/routeTree.gen.ts`                        | Router CLI/plugin                                                     |
| `identity/backend/persistence/auth.schema.ts` | CLI de Better Auth                                                    |
| `drizzle/*.sql` y `drizzle/meta`              | Drizzle Kit                                                           |
| `worker-configuration.d.ts`                   | Wrangler types                                                        |
| `pnpm-lock.yaml`                              | pnpm                                                                  |
| `components/ui`                               | Componentes locales compatibles con shadcn; cambios deliberados de UI |

Los componentes de UI son código local, no se consideran todos generados automáticamente.
La exclusión de Biome no impide personalizarlos cuando el producto lo requiera.

## 15. Pruebas

- Vitest como ejecutor; Node para lógica y HTTP, jsdom por archivo para componentes.
- Testing Library prueba interacción y comportamiento accesible.
- Tests unitarios junto al código; integración en `tests/integration` y soporte en `tests/support`.
- Repositorios en memoria y servicios inyectados para aislar reglas de negocio.
- Hono se prueba con `.request()` sin levantar un servidor.
- La suite habitual no requiere credenciales, datos reales ni conexión a Neon.
- Comprobar restricciones de importación entre capas mediante pruebas de arquitectura.
- Probar invariantes y regresiones relevantes, sin duplicar mecánicamente la implementación.

Cobertura mínima del esqueleto:

- Salud sin DB, 404 consistente y 503 por entorno inválido.
- 401 sin sesión, 403 por rol insuficiente y acceso permitido con el rol adecuado.
- Delegación de auth sin alterar su protocolo.
- Mapeo de errores sin filtrar información interna.
- Interpretación cliente de errores anidados, errores de red y respuestas no JSON.
- Normalización, paginación acotada y redirecciones locales.
- Formulario de login y limpieza de caché entre sesiones.
- Registro público deshabilitado y aprovisionamiento sin inicio automático de sesión.

Una suite con sesiones simuladas no sustituye una prueba real contra Neon.

## 16. Scripts y flujo de trabajo

| Script                     | Responsabilidad                                           |
| -------------------------- | --------------------------------------------------------- |
| `pnpm dev`                 | Vite + Wrangler                                           |
| `pnpm routes:generate`     | Generación de rutas                                       |
| `pnpm typecheck`           | Generación de rutas + `tsc --noEmit`                      |
| `pnpm lint` / `lint:fix`   | Biome sin/con escritura                                   |
| `pnpm test` / `test:watch` | Vitest                                                    |
| `pnpm check`               | Linter, tipos y pruebas                                   |
| `pnpm build`               | Tipos + compilación de la SPA                             |
| `pnpm worker:check`        | Empaquetado con `wrangler deploy --dry-run`, sin publicar |
| `pnpm auth:generate`       | Generar esquema de identidad                              |
| `pnpm db:generate`         | Generar migraciones                                       |
| `pnpm db:migrate`          | Aplicar migraciones al destino configurado                |
| `pnpm cf:types`            | Generar tipos del Worker                                  |
| `pnpm user:create`         | Aprovisionar un usuario desde variables de entorno        |

Precommit: `pnpm exec lint-staged`. Corregir solo los archivos seleccionados y conservar
el staging parcial. Nunca ejecutar `git add .` desde un hook.

Prepush: `pnpm typecheck && pnpm test`. No sustituye a CI.

## 17. CI/CD y operación

CI en push y pull requests a `main`:

1. Checkout, pnpm fijado y Node de `.node-version`.
2. Instalar con lockfile congelado y caché pnpm.
3. Ejecutar linter y pruebas.
4. Compilar SPA, incluyendo tipos.
5. Empaquetar Worker mediante dry-run.

Despliegue inicial **manual**, mediante `workflow_dispatch`, limitado a `main` y al
entorno `production` de GitHub. Validar y compilar antes de migrar; migrar antes de
publicar el Worker y sus assets. Serializar despliegues para evitar migraciones simultáneas.

- GitHub: `DATABASE_URL`, `CLOUDFLARE_API_TOKEN` y `CLOUDFLARE_ACCOUNT_ID`.
- Worker: `DATABASE_URL`, `BETTER_AUTH_URL` HTTPS definitivo y `BETTER_AUTH_SECRET` propio.
- Observabilidad habilitada, sin incorporar secretos a logs.
- Dry-run no despliega ni aplica migraciones.
- Crear usuarios, aplicar migraciones remotas o publicar recursos requiere autorización
  para la tarea concreta; no se deduce de copiar esta referencia.

## 18. Secuencia de arranque y aceptación

### Primera etapa: esqueleto

1. Crear configuración, scripts, CI y documentación.
2. Implementar inicio público, login, cuenta protegida y health.
3. Implementar contratos, errores, identidad y composición de DB.
4. Generar esquema de auth, migración inicial, rutas y tipos del Worker.
5. Ejecutar `pnpm check`, `pnpm build` y `pnpm worker:check`.
6. Arrancar localmente y comprobar assets, rutas directas y proxy de API.

### Segunda etapa: conexión real

1. Solicitar la conexión del nuevo proyecto y configurar entorno sin imprimir valores.
2. Comprobar conectividad y revisar el estado de la base antes de migrar.
3. Revisar y aplicar la migración autorizada.
4. Verificar tablas y registro de migraciones.
5. Comprobar que Wrangler recibe bindings y devuelve 401 sin sesión, en lugar de 503.

### Tercera etapa: identidad real

1. Obtener nombre y correo del administrador; generar o recibir su contraseña de forma adecuada.
2. Aprovisionarlo sin abrir sesiones automáticas.
3. Confirmar registro y rol en la base, sin mostrar contraseñas ni tokens.
4. En navegador, comprobar acceso protegido sin sesión y retorno al login.
5. Comprobar formulario vacío y credenciales incorrectas.
6. Iniciar sesión, verificar la cuenta y el acceso al endpoint admin.
7. Recargar y comprobar persistencia.
8. Cerrar sesión y comprobar redirección, rechazo de API y bloqueo de la cuenta.
9. Confirmar revocación de las sesiones creadas por la prueba. No revocar sesiones ajenas.

No marcar esta tercera etapa como completada basándose solo en tests con mocks.
No crear usuarios de prueba remotos ni modificar datos reales sin autorización.

## 19. Correcciones incorporadas y su motivo

| Problema identificado                                 | Decisión incorporada                                          |
| ----------------------------------------------------- | ------------------------------------------------------------- |
| Backend enviaba `error.message`; Axios leía `message` | Contrato anidado único y parser cliente alineado              |
| Casos de uso importaban DTO de backend                | Entradas/salidas de aplicación y mappers de frontera          |
| Persistencia dentro del dominio                       | Drizzle, esquemas y mappers en `backend/persistence`          |
| Opcionales vacíos aceptados solo por el formulario    | Normalización explícita y validación en ambas fronteras       |
| Correo validado antes de recortar espacios            | Normalizar antes de validar; contraseña intacta               |
| Listados completos filtrados en memoria               | Filtros y paginación SQL para los módulos futuros             |
| Fallos de auditoría ignorados                         | Atomicidad exigida para escrituras auditables futuras         |
| Caché privada reutilizable entre sesiones             | Claves por usuario y limpieza en transiciones                 |
| Build sin comprobación explícita de tipos             | `tsc --noEmit` en scripts y CI                                |
| Precommit agregaba todos los archivos al staging      | lint-staged, sin `git add .`                                  |
| Documentación confundía intención con implementación  | Separar estado comprobado, reglas y pendientes                |
| Versiones mayores antiguas conservadas sin verificar  | Actualizar versiones estables y comprobar compatibilidad real |
| Registro local abría una sesión implícita             | `autoSignIn: false` y comprobación de sesiones                |
| Respuesta genérica de alta podía parecer éxito        | Verificar existencia/fila afectada antes de confirmar         |

## 20. Estado comprobado y decisiones pendientes

En Himnario MonteSanto se comprobó la combinación listada abajo: 37 pruebas automatizadas,
TypeScript, Biome, compilación SPA, empaquetado del Worker y arranque local. Se verificaron
Neon, la migración inicial y un ciclo real de login, persistencia, permisos admin y logout
desde el navegador. La sesión implícita del aprovisionamiento fue revocada y el comando
se corrigió para evitar que vuelva a generarla.

Esto no implica un despliegue de producción ni una suite E2E automatizada. El nuevo proyecto
debe repetir su propia validación y usar sus propios recursos.

Quedan fuera del esqueleto: modelo funcional específico, auditoría implementada, mecanismos
de concurrencia de negocio, recuperación de contraseña, envío/verificación de correo, MFA,
OAuth, almacenamiento de archivos, trabajo offline y pruebas automatizadas contra una base
remota. Su incorporación requiere requisitos y decisiones concretas; no asumirlas incluidas.

## 21. Inventario de versiones de la referencia

Las siguientes versiones proceden del manifiesto local validado. Al crear un proyecto,
consultar versiones estables actuales y conservar la política de instalación reproducible.

**Herramientas:** Node.js 24.16.0; pnpm@11.23.0.

### Dependencias de aplicación

| Paquete                        | Versión exacta verificada |
| ------------------------------ | ------------------------- |
| `@better-auth/drizzle-adapter` | 1.7.32                    |
| `@hookform/resolvers`          | 7.1.1                     |
| `@neondatabase/serverless`     | 1.2.2                     |
| `@tanstack/react-query`        | 5.109.0                   |
| `@tanstack/react-router`       | 1.172.1                   |
| `axios`                        | 1.23.0                    |
| `better-auth`                  | 1.7.32                    |
| `class-variance-authority`     | 0.7.1                     |
| `clsx`                         | 2.1.1                     |
| `drizzle-orm`                  | 0.45.4                    |
| `hono`                         | 5.0.7                     |
| `lucide-react`                 | 1.97.0                    |
| `radix-ui`                     | 1.10.1                    |
| `react`                        | 19.3.1                    |
| `react-dom`                    | 19.3.1                    |
| `react-hook-form`              | 7.94.0                    |
| `tailwind-merge`               | 3.7.3                     |
| `zod`                          | 4.6.7                     |

### Dependencias de desarrollo

| Paquete                       | Versión exacta verificada |
| ----------------------------- | ------------------------- |
| `@biomejs/biome`              | 2.6.12                    |
| `@tailwindcss/vite`           | 4.3.5                     |
| `@tanstack/router-cli`        | 1.168.4                   |
| `@tanstack/router-plugin`     | 1.170.3                   |
| `@testing-library/dom`        | 10.4.2                    |
| `@testing-library/jest-dom`   | 8.0.0                     |
| `@testing-library/react`      | 16.3.3                    |
| `@testing-library/user-event` | 14.6.15                   |
| `@types/node`                 | 24.19.5                   |
| `@types/react`                | 19.3.4                    |
| `@types/react-dom`            | 19.3.0                    |
| `@vitejs/plugin-react`        | 6.4.0                     |
| `auth`                        | 1.7.32                    |
| `concurrently`                | 10.1.0                    |
| `dotenv`                      | 18.0.10                   |
| `drizzle-kit`                 | 0.31.11                   |
| `husky`                       | 9.1.7                     |
| `jsdom`                       | 31.3.0                    |
| `lint-staged`                 | 17.7.1                    |
| `tailwindcss`                 | 4.3.5                     |
| `tsx`                         | 4.23.18                   |
| `typescript`                  | 7.1.2                     |
| `vite`                        | 8.4.6                     |
| `vitest`                      | 5.1.2                     |
| `wrangler`                    | 4.177.0                   |

## 22. Mantenimiento de la referencia

- Actualizar este archivo al adoptar una decisión reutilizable o corregir un problema de base.
- Actualizar el inventario de versiones solo después de verificar la nueva combinación.
- Registrar decisiones específicas del producto en `docs/architecture.md` y operación en
  `docs/development.md`; no trasladar detalles privados a esta referencia portátil.
- Mantener alineados README, scripts, CI y documentación.
- No describir una regla futura como una capacidad ya implementada.
- Una nueva necesidad puede justificar una desviación; documentar motivo, alcance y validación.

Fuentes oficiales de consulta opcional para revisar compatibilidad y comportamiento:

- [Cloudflare Workers y assets](https://developers.cloudflare.com/workers/static-assets/)
- [Hono](https://hono.dev/docs/)
- [Better Auth con Hono](https://better-auth.com/docs/integrations/hono)
- [Better Auth y Drizzle](https://better-auth.com/docs/adapters/drizzle)
- [Drizzle y Neon](https://orm.drizzle.team/docs/connect-neon)
- [TanStack Router](https://tanstack.com/router/latest/docs/framework/react/overview)
- [TanStack Query](https://tanstack.com/query/latest/docs/framework/react/overview)

Esas páginas pueden evolucionar. Las reglas adoptadas y el inventario validado de este
documento constituyen la referencia; ante una actualización, comprobar la documentación
de la versión elegida y ejecutar las verificaciones correspondientes.
