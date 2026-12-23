# PagoQR

App Android para cobrar y pagar con códigos QR, integrada con **Stripe** en modo de prueba. Un usuario genera un QR con el monto y la descripción, otro lo escanea y paga con tarjeta. El resultado queda guardado en el historial, y desde ahí se puede reembolsar.

Incluye la app en Kotlin Multiplatform y un backend propio en Ktor que se comunica con Stripe.

Proyecto individual de Josue Junior Camacho Canaviri para la materia Programación de Dispositivos Móviles, Universidad Católica Boliviana (Cochabamba), 2026.

| Pago con Stripe | Pago exitoso | Pago rechazado | Historial y reembolsos |
|---|---|---|---|
| <img src="docs/capturas/stripe-paymentsheet.jpg" width="190" alt="Formulario de tarjeta de Stripe dentro de PagoQR"> | <img src="docs/capturas/pago-exitoso.jpg" width="190" alt="Pantalla de pago exitoso con el ID de Stripe"> | <img src="docs/capturas/fondos-insuficientes.jpg" width="190" alt="Aviso de fondos insuficientes"> | <img src="docs/capturas/historial.jpg" width="190" alt="Historial con pagos fallidos y reembolsados"> |

## Qué hace

- Genera un QR de cobro con identificador, monto y descripción, y lo lee con la cámara.
- Cobra con Stripe PaymentSheet. La app nunca ve ni guarda los datos de la tarjeta.
- Distingue un rechazo real de un usuario que solo cerró el formulario, consultando el estado del pago en el backend.
- Guarda cada operación en el teléfono con su estado: `PENDING`, `SUCCESS`, `FAILED` o `REFUNDED`.
- Reembolsa pagos completados.

## Cómo funciona

```mermaid
flowchart LR
    A[App Android<br>Compose + ViewModel] -->|monto y descripción| B[Backend Ktor<br>puerto 8080]
    B -->|clave secreta| C[Stripe Sandbox]
    B -->|clientSecret| A
    A -->|datos de tarjeta<br>PaymentSheet| C
    A --> D[(Room / SQLite<br>historial)]
```

El código está separado en capas `data`, `domain` y `presentation`. La lógica compartida está en `shared/src/commonMain`; Stripe y el escáner, que dependen de Android, están en `shared/src/androidMain`.

| Parte | Tecnologías |
|---|---|
| App | Kotlin Multiplatform, Compose Multiplatform, Koin, Room, QRose, Google Code Scanner, Stripe Android SDK |
| Backend | Kotlin, Ktor, Stripe Java SDK |

### Endpoints del backend

| Método | Ruta | Uso |
|---|---|---|
| `POST` | `/payments/create-intent` | Crea el pago y devuelve el `clientSecret` |
| `GET` | `/payments/{paymentIntentId}` | Consulta el estado y el motivo de un rechazo |
| `POST` | `/payments/{paymentIntentId}/refund` | Reembolsa el pago completo |

## Cómo ejecutarlo

Necesitas Android Studio, JDK 21, un teléfono Android con depuración USB y una cuenta de Stripe en modo de prueba.

**1. Configura tus claves de prueba**

- La clave publicable (`pk_test_...`) va en [`StripeConfig.kt`](shared/src/androidMain/kotlin/org/example/pagoqr/payment/config/StripeConfig.kt).
- La clave secreta (`sk_test_...`) va solo en una variable de entorno del backend. No la escribas en el código.

Las dos deben ser de la misma cuenta de Stripe.

**2. Inicia el backend**

```bash
cd stripe-backend/stripebackend
read -s STRIPE_SECRET_KEY   # pega la clave y presiona Enter
export STRIPE_SECRET_KEY
./gradlew run
```

**3. Conecta el teléfono e instala la app**

Desde la raíz del repositorio, en otra terminal:

```bash
adb reverse tcp:8080 tcp:8080
./gradlew :androidApp:installDebug
```

`adb reverse` hace que la app encuentre en `127.0.0.1:8080` el backend de tu computadora.

## Escenarios de prueba

La app trae una pantalla con estos cuatro casos. Las tarjetas son las de prueba de Stripe; usa cualquier fecha futura y cualquier CVC de tres dígitos.

| Escenario | Tarjeta | Resultado esperado |
|---|---|---|
| Pago exitoso | `4242 4242 4242 4242` | `SUCCESS` |
| Fondos insuficientes | `4000 0000 0000 9995` | `FAILED`, con el aviso "Fondos insuficientes" |
| Tarjeta robada | `4000 0000 0000 9979` | `FAILED`, con un mensaje genérico para no revelar el motivo |
| Reembolso | Un pago exitoso anterior | `REFUNDED` |

Estos casos se probaron a mano en un teléfono contra Stripe Sandbox.

## Limitaciones

- Funciona solo en modo de prueba y con el backend en la computadora local, por HTTP.
- El inicio de sesión es una pantalla de demostración, sin cuentas reales.
- El resultado se confirma consultando el pago. En producción se usarían webhooks de Stripe.
- Faltan pruebas automatizadas de los pagos.
