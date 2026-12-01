# PVC Colors | Frontend

Tienda web de pinturas PVC Colors y panel interno de gestión. La tienda permite consultar líneas, productos, presentaciones y colores, calcular cantidades de pintura, localizar distribuidores, leer artículos y comprar como invitado mediante Wompi. El panel reúne inventario, líneas, artículos, distribuidores, órdenes y facturas.

Repositorio complementario · [PVC Colors Backend](https://github.com/HugoOrielso/pvc-colors-backend)

## Arquitectura

```mermaid
flowchart LR
    B["Navegador"] --> N["Next.js App Router"]
    N --> P["Tienda: catálogo, carrito y checkout"]
    N --> D["Panel: sesión, menú y gestión"]
    D --> R["Rewrite /api de Next.js"]
    R --> A["API Express"]
    P --> A
    P --> W["Checkout Wompi"]
    W --> A
    A --> DB["PostgreSQL"]
```

- **Presentación.** Next.js 16, React 19, TypeScript, Tailwind CSS 4 y componentes shadcn/Radix. [Rutas y layouts](src/app) y [componentes](src/components).
- **Datos remotos.** Los hooks de TanStack Query llaman servicios que encapsulan las peticiones Axios. El cliente privado usa `/api` con credenciales. Next.js reenvía esas solicitudes a Express mediante un rewrite. El cliente público usa `NEXT_PUBLIC_API_URL` y algunas vistas de servidor usan `getApiUrl()`, que selecciona una URL fija según el entorno. [Hooks](src/hooks), [servicios](src/services), [rewrite](next.config.ts) y [resolución de URL](src/lib/getApiUrl.ts).
- **Estado local.** Zustand mantiene el usuario de sesión en memoria y persiste el carrito en el navegador. PostgreSQL, a través del backend, conserva los datos comerciales. [Sesión](src/store/sessionStore.ts) y [carrito](src/store/cart-store.ts).

## Módulos y datos

| Módulo | Qué hace | Evidencia |
| --- | --- | --- |
| Catálogo | Explora líneas, fichas de producto, colores y presentaciones | [Vistas públicas](src/app/(public)) |
| Compra | Administra cantidades en el carrito, recoge datos de contacto y entrega, inicia el pago y muestra el resultado | [Checkout](src/components/checkout/Checkout.tsx), [resultado](src/components/result) |
| Panel | Gestiona productos, líneas, artículos y distribuidores. Consulta órdenes y facturas | [Dashboard](src/app/dashboard) |
| Contenido y atención | Ofrece calculadora, artículos, búsqueda de distribuidores y contacto | [Vistas públicas](src/app/(public)), [formulario de contacto](src/components/contact) |

El inicio de sesión procesa correo y contraseña. El checkout trata nombre, correo, teléfono, documento y dirección de entrega. La compra genera una orden en el backend y redirige al checkout de Wompi. La confirmación del pago y la facturación dependen del evento que Wompi envía al backend. [Validación del checkout](src/schemas/checkout.schema.ts) y [servicio de pago](src/services/public/checkout/checkout.service.ts).

## Autenticación y sesión

1. `/login` envía correo y contraseña a `POST /api/auth/login`. Express devuelve cookies HttpOnly y el formulario lleva al usuario a `/dashboard`. [Formulario](src/components/login/LoginForm.tsx).
2. El proxy de Next.js comprueba la presencia de una cookie de acceso o renovación y redirige a `/login` cuando faltan ambas en el panel. Express valida la firma y la vigencia del token en la API. [Proxy](src/proxy.ts).
3. El layout del panel carga `GET /api/auth/me` y Zustand guarda los datos del usuario. Ante un `401` de una petición ordinaria, Axios intenta renovar la sesión y reintenta las solicitudes en espera. Si la renovación falla, fuerza el cierre de sesión. [Inicialización](src/components/common/SessionInitializer.tsx), [Axios](src/lib/axios.ts) y [cierre](src/lib/logout.ts).

## Visibilidad del menú por rol

| Rol | Enlaces en el panel |
| --- | --- |
| `ADMIN` | Panel, inventario y líneas con creación, facturas y órdenes, artículos y distribuidores con creación |
| `OPERATOR` | Panel, listados de productos y líneas, facturas, artículos y distribuidores |
| `GERENT` | Panel, inventario y líneas con creación, facturas y órdenes |

El menú filtra enlaces con el rol devuelto por la API. Las rutas administrativas de productos y líneas en Express exigen `ADMIN`, por lo que algunos enlaces visibles para `OPERATOR` y `GERENT` pueden terminar en `403`. El tipo del usuario en el almacén de sesión cubre `ADMIN` y `OPERATOR`, mientras que el menú y el esquema del backend también contemplan `GERENT`. [Configuración del menú](src/utils/sidebarInfo.ts) y [almacén de sesión](src/store/sessionStore.ts).

## Ejecución local

Con Node.js 22 y pnpm, levanta primero el backend en el puerto 4000 siguiendo su README. En este repositorio crea `.env.local` con:

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:4000/api
```

```bash
pnpm install --frozen-lockfile
pnpm dev
```

Abre `http://localhost:3000` para la tienda y `http://localhost:3000/login` para el panel. `pnpm lint` ejecuta ESLint y `pnpm build` compila la aplicación. El Dockerfile usa Node.js 22 y la salida standalone de Next.js. En producción, la URL pública de la API debe incluir el prefijo `/api` y estar disponible durante la compilación. [Scripts](package.json) y [Dockerfile](dockerfile).

## Evidencia para el examen

La [guía de verificación del frontend](docs/verificacion.md) reúne los recorridos que se deben evidenciar y sus referencias al código.

| Requisito | Evidencia disponible o pendiente |
| --- | --- |
| Aplicación web y tres o más módulos | Rutas de tienda y panel, tabla de módulos e instrucciones de ejecución de este README |
| Autenticación y roles | Formulario, proxy, almacén de sesión y menú enlazados arriba. La evidencia de permisos efectivos debe salir de pruebas contra la API |
| Datos personales y arquitectura | Diagrama, flujo del checkout y validación enlazada. El README del backend describe la persistencia y los activos críticos |
| Evidencias de calidad, seguridad y privacidad | El examen pide adjuntar a `docs/` los resultados medidos, reportes de pruebas y análisis, y respaldar el estado de cada ítem en el informe PDF. La revisión de código de este README documenta la implementación observada |
