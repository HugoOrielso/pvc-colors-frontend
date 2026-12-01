# Evidencia del frontend para el examen

Registra commit, fecha, navegador, versión y resultado por caso. Usa una API de prueba, cuentas autorizadas y datos sintéticos. Los resultados siguientes son expectativas a verificar.

| ID | Recorrido | Resultado esperado | Evidencia en código |
| --- | --- | --- | --- |
| A2 | Abrir catálogo, navegar por líneas y seleccionar una presentación | Se muestra el producto y el carrito conserva la selección al recargar | [Vistas públicas](../src/app/(public)), [carrito](../src/store/cart-store.ts) |
| A2 | Completar checkout con datos ficticios y usar el entorno de pruebas de Wompi | Se crea una orden y el resultado refleja el estado confirmado por la API | [Checkout](../src/components/checkout/Checkout.tsx), [resultado](../src/components/result) |
| B3 | Abrir el panel sin sesión y después iniciar y cerrar sesión | El panel redirige a login sin cookies y se puede acceder con credenciales autorizadas | [Proxy](../src/proxy.ts), [login](../src/components/login/LoginForm.tsx), [cierre](../src/lib/logout.ts) |
| B3 | Comparar menú y acceso efectivo para los tres roles | Registrar enlaces visibles y respuestas de la API. Productos y líneas administrativas requieren `ADMIN` en el código actual | [Menú](../src/utils/sidebarInfo.ts) |
| B5 | Enviar datos incompletos en checkout | La interfaz informa errores antes de iniciar el pago | [Esquema](../src/schemas/checkout.schema.ts) |
| B9 | Revisar la información de privacidad mostrada antes de pagar | Registrar qué texto se presenta, a qué documento apunta y si se conserva evidencia de aceptación | [Checkout](../src/components/checkout/Checkout.tsx), [términos](../src/components/conditions/Conditions.tsx) |

La [automatización de despliegue](../.github/workflows/deploy.yml) sirve como evidencia parcial de A6. La [lista de chequeo consolidada](https://github.com/HugoOrielso/pvc-colors-backend/blob/HEAD/docs/lista-examen.md) está en el repositorio backend.
