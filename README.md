# Arquitectura de cobranza y conciliación financiera con Saga Orquestada y Circuit Breaker

## 1. Propósito

Este documento describe una arquitectura para gestionar el ciclo completo de cobranza de una empresa financiera:

* Creación de obligaciones y cuotas.
* Recepción de pagos por distintos canales.
* Interacción con bancos, pasarelas y adquirentes.
* Aplicación del pago al crédito.
* Liquidación bancaria.
* Conciliación transaccional, bancaria y contable.
* Manejo de errores, retrasos, reversos y contracargos.
* Reintentos controlados.
* Compensaciones financieras.
* Protección de dependencias externas mediante Circuit Breaker.
* Resolución de excepciones mediante procesos automáticos o manuales.

La solución utiliza una **Saga Orquestada**, arquitectura hexagonal, mensajería asíncrona, ledger inmutable, patrones Inbox/Outbox, idempotencia y Circuit Breaker.

Una saga permite coordinar una secuencia de transacciones locales entre varios servicios. Cuando un paso no puede completarse, el orquestador decide entre continuar, reintentar, esperar o ejecutar una compensación. La orquestación utiliza un coordinador central que conoce el flujo y determina cuál participante debe ejecutarse después.

---

## 2. Objetivos de la arquitectura

La arquitectura debe garantizar que:

1. Un pago nunca se aplique dos veces.
2. Un timeout no sea interpretado automáticamente como rechazo.
3. Un proveedor caído no provoque una cascada de fallos.
4. Los reintentos no sobrecarguen bancos o pasarelas.
5. Los movimientos financieros confirmados no sean eliminados.
6. Las compensaciones mantengan trazabilidad.
7. Cada movimiento pueda relacionarse con su origen.
8. Las respuestas duplicadas o fuera de orden sean controladas.
9. Una diferencia de conciliación nunca se marque como resuelta sin evidencia.
10. Los procesos puedan continuar incluso después de reinicios.
11. Los casos ambiguos puedan resolverse mediante consultas o revisión humana.
12. La indisponibilidad de una dependencia no bloquee toda la plataforma.

---

## 3. Principios generales

### 3.1 Separar estado técnico y estado financiero

El estado del Circuit Breaker pertenece a una dependencia técnica:

```text
Circuito Banco Pichincha: OPEN
Circuito pasarela de pagos: CLOSED
Circuito core de crédito: HALF_OPEN
```

El estado de la saga pertenece al proceso de negocio:

```text
WAITING_PAYMENT_CONFIRMATION
PAYMENT_APPLIED
WAITING_SETTLEMENT
MANUAL_REVIEW
COMPLETED
```

Un circuito abierto no significa que el pago fue rechazado. Significa que el sistema suspendió temporalmente las llamadas hacia una dependencia que está fallando.

### 3.2 No usar una única transacción distribuida

Cada servicio ejecuta una transacción local y publica su resultado. El orquestador mantiene la consistencia global mediante:

* Continuación.
* Reintento.
* Espera.
* Consulta de estado.
* Compensación.
* Revisión manual.

### 3.3 No eliminar movimientos financieros

Una corrección debe crear un movimiento compensatorio.

```text
Pago original:              + USD 100
Movimiento de reversión:    - USD 100
Saldo neto:                   USD 0
```

Ambos movimientos permanecen registrados.

### 3.4 Todos los comandos deben ser idempotentes

Cada operación que pueda reintentarse debe aceptar una `idempotencyKey`.

```text
capture-payment:PAY-2026-000154
apply-payment:PAY-2026-000154:v1
reverse-payment:PAY-2026-000154:v1
post-accounting:PAY-2026-000154:v1
```

El patrón Retry con backoff requiere especial cuidado con la idempotencia, ya que una operación no idempotente podría repetir efectos parciales durante un reintento.

---

## 4. División del proceso en sagas

No se recomienda una sola saga que permanezca abierta durante todo el ciclo. El proceso se divide en sagas relacionadas.

```mermaid
flowchart LR
    S1["Saga de intención<br/>de cobro"] --> S2["Saga de procesamiento<br/>del pago"]

    S2 --> S3["Saga de aplicación<br/>al crédito"]

    S3 --> S4["Saga de liquidación<br/>y conciliación"]

    S2 -. Error o ambigüedad .-> EX["Saga de excepciones"]
    S3 -. Conflicto financiero .-> EX
    S4 -. Diferencia no explicada .-> EX

    S4 -. Reverso posterior .-> RV["Saga de reversos<br/>y contracargos"]

    RV --> EX
```

### 4.1 Saga de intención de cobro

Responsabilidades:

* Validar cliente.
* Validar crédito.
* Consultar la obligación.
* Validar moneda y monto.
* Identificar el canal de pago.
* Crear una intención de pago.
* Generar referencia única.
* Verificar duplicados.
* Obtener autorización de riesgo cuando corresponda.

### 4.2 Saga de procesamiento

Responsabilidades:

* Enviar el cobro al proveedor.
* Autorizar una tarjeta.
* Capturar una transacción.
* Emitir una orden de débito.
* Esperar una transferencia.
* Consultar el estado cuando la respuesta sea ambigua.
* Recibir webhooks.
* Identificar rechazos definitivos.

### 4.3 Saga de aplicación

Responsabilidades:

* Aplicar el pago al crédito.
* Distribuir el dinero entre capital, intereses, mora, seguros y otros conceptos.
* Actualizar el saldo.
* Registrar el movimiento en el ledger.
* Generar el comprobante.
* Publicar el evento de pago aplicado.

### 4.4 Saga de liquidación y conciliación

Responsabilidades:

* Importar reportes del procesador.
* Obtener movimientos bancarios.
* Relacionar operaciones con lotes.
* Conciliar valores brutos y netos.
* Registrar comisiones, impuestos y retenciones.
* Emitir información contable.
* Abrir casos por diferencias.

### 4.5 Saga de reversos

Responsabilidades:

* Procesar anulaciones.
* Gestionar reembolsos.
* Procesar contracargos.
* Crear movimientos inversos.
* Reabrir cuotas cuando corresponda.
* Emitir contraasientos contables.

---

## 5. Arquitectura general

```mermaid
flowchart TB
    subgraph INPUTS["Puertos de entrada"]
        API["API de cobros"]
        WEBHOOK["Webhooks externos"]
        BANK_FILE["Archivos bancarios"]
        BANK_FEED["Consulta bancaria"]
        SETTLEMENT_FILE["Reportes de liquidación"]
        TIMER["Scheduler y timeouts"]
        EVENTS["Bus de eventos"]
        BACKOFFICE["Backoffice"]
    end

    subgraph ENTRY["Capa de entrada"]
        SECURITY["Firma, autenticación<br/>y autorización"]
        NORMALIZER["Normalizador<br/>a modelo canónico"]
        INBOX["Inbox y deduplicación"]
        VALIDATOR["Validador técnico<br/>y semántico"]
    end

    subgraph DOMAIN["Dominio financiero"]
        ORCHESTRATOR["Saga Orchestrator"]
        STATE["Máquina de estados"]
        RULES["Motor de reglas"]
        RECON["Motor de conciliación"]
        ALLOCATION["Motor de aplicación"]
        EXCEPTIONS["Gestor de excepciones"]
        LEDGER["Ledger inmutable"]
    end

    subgraph RESILIENCE["Capa de resiliencia"]
        TIMEOUT["Timeout"]
        RETRY["Retry con backoff"]
        CB["Circuit Breaker"]
        BULKHEAD["Bulkhead / límite<br/>de concurrencia"]
        DLQ["Dead Letter Queue"]
    end

    subgraph PORTS["Puertos de salida"]
        PAYMENT_PORT["Payment Provider Port"]
        BANK_PORT["Bank Port"]
        CREDIT_PORT["Credit Core Port"]
        ACCOUNTING_PORT["Accounting Port"]
        RISK_PORT["Risk Port"]
        NOTIFICATION_PORT["Notification Port"]
        EVENT_PORT["Event Publisher Port"]
    end

    subgraph ADAPTERS["Adaptadores"]
        PAYMENT_ADAPTER["Adaptador de pasarela"]
        BANK_ADAPTER["Adaptador bancario"]
        CREDIT_ADAPTER["Adaptador de créditos"]
        ACCOUNTING_ADAPTER["Adaptador contable"]
        RISK_ADAPTER["Adaptador de riesgo"]
        NOTIFICATION_ADAPTER["Adaptador de notificación"]
    end

    subgraph EXTERNAL["Sistemas externos"]
        PROVIDER["Pasarela / adquirente"]
        BANK["Banco"]
        CREDIT["Core de créditos"]
        ACCOUNTING["Contabilidad"]
        RISK["Riesgo / cumplimiento"]
        CUSTOMER["Cliente"]
    end

    API --> SECURITY
    WEBHOOK --> SECURITY
    BANK_FILE --> NORMALIZER
    BANK_FEED --> NORMALIZER
    SETTLEMENT_FILE --> NORMALIZER
    TIMER --> NORMALIZER
    EVENTS --> NORMALIZER
    BACKOFFICE --> SECURITY

    SECURITY --> NORMALIZER
    NORMALIZER --> INBOX
    INBOX --> VALIDATOR
    VALIDATOR --> ORCHESTRATOR

    ORCHESTRATOR --> STATE
    ORCHESTRATOR --> RULES
    ORCHESTRATOR --> RECON
    ORCHESTRATOR --> ALLOCATION
    ORCHESTRATOR --> EXCEPTIONS
    ORCHESTRATOR --> LEDGER

    ORCHESTRATOR --> PORTS

    PAYMENT_PORT --> RESILIENCE
    BANK_PORT --> RESILIENCE
    CREDIT_PORT --> RESILIENCE
    ACCOUNTING_PORT --> RESILIENCE
    RISK_PORT --> RESILIENCE
    NOTIFICATION_PORT --> RESILIENCE

    RESILIENCE --> PAYMENT_ADAPTER
    RESILIENCE --> BANK_ADAPTER
    RESILIENCE --> CREDIT_ADAPTER
    RESILIENCE --> ACCOUNTING_ADAPTER
    RESILIENCE --> RISK_ADAPTER
    RESILIENCE --> NOTIFICATION_ADAPTER

    PAYMENT_ADAPTER --> PROVIDER
    BANK_ADAPTER --> BANK
    CREDIT_ADAPTER --> CREDIT
    ACCOUNTING_ADAPTER --> ACCOUNTING
    RISK_ADAPTER --> RISK
    NOTIFICATION_ADAPTER --> CUSTOMER
```

---

## 6. Puertos de entrada

Un puerto de entrada inicia o reanuda una saga.

| Puerto          | Mensaje canónico             | Acción                                    |
| --------------- | ---------------------------- | ----------------------------------------- |
| API             | `CreatePaymentIntentCommand` | Crear intención de pago                   |
| Webhook         | `ProviderEventReceived`      | Confirmar autorización, captura o reverso |
| Banco           | `BankMovementDetected`       | Registrar movimiento                      |
| Archivo         | `SettlementReportImported`   | Procesar liquidación                      |
| Scheduler       | `SagaDeadlineReached`        | Evaluar timeout                           |
| Backoffice      | `ManualDecisionSubmitted`    | Continuar o finalizar excepción           |
| Bus             | `PaymentStatusChanged`       | Reanudar procesos relacionados            |
| Contracargo     | `ChargebackReceived`         | Iniciar reverso                           |
| Core de crédito | `DebtStatusChanged`          | Reevaluar la obligación                   |

Los eventos externos no deben modificar directamente el crédito. Primero deben pasar por:

```text
Autenticación
    ↓
Validación de firma
    ↓
Normalización
    ↓
Inbox
    ↓
Deduplicación
    ↓
Correlación
    ↓
Saga Orchestrator
```

---

## 7. Puertos de salida

Los participantes externos se representan mediante interfaces internas.

```typescript
interface PaymentProviderPort {
  authorize(command: AuthorizePaymentCommand): Promise<PortResult>;
  capture(command: CapturePaymentCommand): Promise<PortResult>;
  queryStatus(command: QueryPaymentCommand): Promise<PortResult>;
  refund(command: RefundPaymentCommand): Promise<PortResult>;
}

interface BankPort {
  findMovement(query: BankMovementQuery): Promise<PortResult>;
  getStatement(query: StatementQuery): Promise<PortResult>;
  submitDebit(command: SubmitDebitCommand): Promise<PortResult>;
}

interface CreditCorePort {
  getDebt(query: DebtQuery): Promise<PortResult>;
  applyPayment(command: ApplyPaymentCommand): Promise<PortResult>;
  reverseApplication(command: ReverseApplicationCommand): Promise<PortResult>;
}
```

Cada proveedor concreto se implementa como un adaptador:

```text
PaymentProviderPort
    ├── DatafastAdapter
    ├── KushkiAdapter
    ├── BankCardAdapter
    └── FakePaymentProviderAdapter
```

---

## 8. Resultado canónico de un puerto

No debe utilizarse únicamente `success: true | false`.

```typescript
type PortOutcome =
  | "APPROVED"
  | "REJECTED"
  | "PENDING"
  | "UNKNOWN"
  | "DUPLICATE"
  | "CONFLICT"
  | "REVERSED"
  | "DEPENDENCY_UNAVAILABLE"
  | "CIRCUIT_OPEN";

interface PortResult {
  outcome: PortOutcome;

  source: string;
  operation: string;

  externalReference?: string;
  correlationId: string;
  idempotencyKey: string;

  amount?: number;
  currency?: "USD";

  retryable: boolean;
  ambiguousExecution: boolean;

  reasonCode?: string;
  reasonDescription?: string;

  occurredAt?: string;
  receivedAt: string;

  nextRetryAt?: string;
  circuitName?: string;
  circuitState?: "CLOSED" | "OPEN" | "HALF_OPEN";
}
```

---

## 9. Clasificación de resultados

### 9.1 Resultado aprobado

```text
APPROVED
```

El paso puede continuar.

### 9.2 Rechazo funcional

```text
REJECTED
```

Ejemplos:

* Fondos insuficientes.
* Tarjeta bloqueada.
* Cuenta inválida.
* Mandato inexistente.
* Crédito cerrado.

No debe afectar al Circuit Breaker, porque la dependencia respondió correctamente.

### 9.3 Pendiente

```text
PENDING
```

La operación fue recibida, pero todavía no existe resultado final.

La saga pasa a:

```text
WAITING_EXTERNAL_CONFIRMATION
```

### 9.4 Ejecución desconocida

```text
UNKNOWN
ambiguousExecution = true
```

Ejemplo:

1. El sistema envía una captura.
2. La pasarela procesa el cobro.
3. La respuesta se pierde.
4. El cliente pudo haber sido cobrado.

En este caso no se debe repetir inmediatamente la captura. Primero debe ejecutarse `queryStatus`.

### 9.5 Dependencia no disponible

```text
DEPENDENCY_UNAVAILABLE
```

La llamada fue intentada, pero el proveedor no respondió correctamente.

### 9.6 Circuito abierto

```text
CIRCUIT_OPEN
```

La llamada no fue enviada porque la dependencia está protegida por un Circuit Breaker abierto.

---

## 10. Circuit Breaker

### 10.1 Propósito

Circuit Breaker evita que el sistema continúe enviando llamadas a una dependencia que presenta fallos repetitivos o latencia excesiva. Cuando se supera un umbral, el circuito se abre y las nuevas solicitudes fallan rápidamente, permitiendo que la dependencia se recupere. Posteriormente se permiten solicitudes limitadas para comprobar su recuperación.

Circuit Breaker no sustituye:

* Reintentos.
* Timeouts.
* Idempotencia.
* Compensaciones.
* Saga.
* Conciliación.
* Revisión manual.

Cada patrón resuelve un problema diferente.

### 10.2 Estados

```mermaid
stateDiagram-v2
    [*] --> CLOSED

    CLOSED --> CLOSED: Llamadas exitosas
    CLOSED --> OPEN: Se supera umbral<br/>de errores o lentitud

    OPEN --> OPEN: Rechazo inmediato<br/>CIRCUIT_OPEN
    OPEN --> HALF_OPEN: Finaliza período<br/>de recuperación

    HALF_OPEN --> CLOSED: Pruebas exitosas
    HALF_OPEN --> OPEN: Prueba fallida

    CLOSED --> FORCED_OPEN: Acción operativa
    FORCED_OPEN --> CLOSED: Recuperación manual
```

Los estados normales utilizados habitualmente son `CLOSED`, `OPEN` y `HALF_OPEN`. Implementaciones como Resilience4j modelan el Circuit Breaker mediante una máquina de estados y permiten configurar umbrales de fallos, llamadas lentas y cantidad de llamadas permitidas durante `HALF_OPEN`.

### 10.3 Significado de los estados

#### CLOSED

Las llamadas están habilitadas.

El Circuit Breaker registra:

* Llamadas exitosas.
* Llamadas fallidas.
* Timeouts.
* Llamadas lentas.
* Tasa de fallos.

#### OPEN

Las llamadas son rechazadas inmediatamente.

```typescript
{
  outcome: "CIRCUIT_OPEN",
  retryable: true,
  nextRetryAt: "2026-08-03T20:15:00Z"
}
```

La llamada no llega al banco o proveedor.

#### HALF_OPEN

Se permite un número limitado de solicitudes de prueba.

* Si las pruebas son exitosas, el circuito se cierra.
* Si una prueba falla, vuelve a abrirse.

---

## 11. Alcance de los circuitos

No debe existir un único Circuit Breaker global.

Se recomienda un circuito por:

```text
Dependencia + operación crítica
```

Ejemplos:

```text
payment-provider.authorize
payment-provider.capture
payment-provider.query-status
payment-provider.refund

bank.submit-debit
bank.get-movements
bank.download-statement

credit-core.get-debt
credit-core.apply-payment
credit-core.reverse-payment

accounting.post-journal
accounting.reverse-journal
```

Separar los circuitos evita situaciones como esta:

```text
La captura está caída
pero la consulta de estado funciona.
```

Si ambas operaciones compartieran un único circuito, el sistema no podría consultar si una captura ambigua realmente se ejecutó.

---

## 12. Qué errores deben abrir el circuito

### Errores que deben contabilizarse

* Timeout.
* Error de conexión.
* HTTP 429.
* HTTP 502.
* HTTP 503.
* HTTP 504.
* Respuesta inválida del proveedor.
* Latencia superior al umbral.
* Error interno explícito del proveedor.
* Conexión cerrada inesperadamente.

### Errores que no deben contabilizarse

* Fondos insuficientes.
* Tarjeta vencida.
* Crédito inexistente.
* Cuenta inválida.
* Mandato no autorizado.
* Pago duplicado detectado.
* Monto fuera de rango.
* Incumplimiento de una regla funcional.
* Rechazo de riesgo válido.

Estos son resultados funcionales y demuestran que el proveedor se encuentra disponible.

### Errores de seguridad

* Firma inválida.
* Token inválido.
* Certificado incorrecto.
* Payload manipulado.
* Credenciales revocadas.

No deberían tratarse como un error transitorio común. Deben:

1. Rechazar la operación.
2. Generar una alerta.
3. Registrar evidencia.
4. Posiblemente forzar la apertura operativa del circuito.

---

## 13. Relación entre Saga y Circuit Breaker

El Circuit Breaker protege la llamada técnica.

La Saga decide qué hacer con el resultado.

```mermaid
flowchart TD
    STEP["Saga solicita ejecutar paso"] --> CB{"Estado del circuito"}

    CB -->|CLOSED| CALL["Ejecutar llamada<br/>con timeout"]
    CB -->|OPEN| FAST["Retornar CIRCUIT_OPEN"]
    CB -->|HALF_OPEN| PROBE["Permitir llamada<br/>de prueba"]

    CALL --> RESULT{"Resultado"}
    PROBE --> RESULT

    RESULT -->|Éxito| CONTINUE["Saga continúa"]
    RESULT -->|Rechazo funcional| BUSINESS["Saga finaliza o<br/>solicita corrección"]
    RESULT -->|Error transitorio| RETRY["Programar reintento"]
    RESULT -->|Resultado ambiguo| QUERY["Consultar estado"]
    RESULT -->|Conflicto| MANUAL["Revisión manual"]

    FAST --> DEADLINE{"¿Se superó el<br/>deadline de negocio?"}

    DEADLINE -->|No| WAIT["WAITING_DEPENDENCY<br/>nextRetryAt"]
    DEADLINE -->|Sí| DECIDE{"¿Se puede compensar?"}

    DECIDE -->|Sí| COMPENSATE["Iniciar compensación"]
    DECIDE -->|No| MANUAL
```

### Regla principal

```text
Circuito abierto ≠ pago rechazado
```

Cuando el circuito está abierto, la saga generalmente debe pasar a:

```text
WAITING_DEPENDENCY
```

y guardar:

```typescript
{
  dependency: "payment-provider.capture",
  circuitState: "OPEN",
  retryAfter: "2026-08-03T20:15:00Z",
  businessDeadlineAt: "2026-08-04T00:00:00Z"
}
```

Solo cuando se supera el límite de negocio se decide entre:

* Compensar.
* Cancelar.
* Escalar.
* Mantener en revisión.
* Cambiar a un proveedor alternativo.

---

## 14. Circuit Breaker y operaciones ambiguas

Las operaciones con efectos financieros necesitan un tratamiento especial.

### Caso: timeout durante una captura

```mermaid
sequenceDiagram
    participant S as Saga
    participant CB as Circuit Breaker
    participant P as Pasarela
    participant Q as Consulta de estado

    S->>CB: capture(paymentId, idempotencyKey)
    CB->>P: Ejecutar captura
    P->>P: Captura USD 100
    P--xCB: La respuesta se pierde
    CB-->>S: UNKNOWN / timeout ambiguo

    Note over S: No repetir la captura

    S->>Q: queryStatus(paymentId)
    Q->>P: Consultar referencia
    P-->>Q: CAPTURED
    Q-->>S: APPROVED
    S->>S: Continuar aplicación al crédito
```

Un error ambiguo debe dirigir el flujo hacia una consulta, no hacia una repetición inmediata.

Si el circuito de captura está abierto, pero el circuito de consulta está cerrado, todavía puede resolverse la operación.

---

## 15. Orden recomendado de las políticas de resiliencia

La propuesta separa dos niveles de reintento.

### 15.1 Reintento técnico corto

Se ejecuta dentro del adaptador.

```text
Circuit Breaker
    ↓
Límite de concurrencia
    ↓
Intento
    ↓
Timeout por intento
    ↓
Backoff corto con jitter
```

Ejemplos:

* Dos o tres intentos.
* Esperas de milisegundos o pocos segundos.
* Solo para errores claramente transitorios.
* Solo para operaciones idempotentes.

### 15.2 Reintento durable de la saga

Se programa en minutos u horas.

```text
Saga
    ↓
RETRY_SCHEDULED
    ↓
nextRetryAt
    ↓
Persistencia
    ↓
Scheduler o evento
    ↓
Nuevo intento
```

El reintento durable no mantiene hilos bloqueados y sobrevive a reinicios.

Los reintentos frecuentes pueden agravar la degradación de una dependencia; el backoff exponencial incrementa progresivamente el intervalo entre intentos.

---

## 16. Política inicial del Circuit Breaker

Los valores deben calibrarse con métricas reales. Una configuración inicial podría ser:

```yaml
payment-provider.capture:
  slidingWindowType: COUNT_BASED
  slidingWindowSize: 20
  minimumNumberOfCalls: 10

  failureRateThreshold: 50
  slowCallRateThreshold: 60
  slowCallDurationThreshold: 4s

  waitDurationInOpenState: 30s
  permittedCallsInHalfOpenState: 3

  automaticTransitionToHalfOpen: true

  recordedFailures:
    - CONNECTION_ERROR
    - TIMEOUT
    - HTTP_429
    - HTTP_502
    - HTTP_503
    - HTTP_504

  ignoredFailures:
    - INSUFFICIENT_FUNDS
    - CARD_EXPIRED
    - INVALID_ACCOUNT
    - BUSINESS_REJECTION
```

Para servicios bancarios con ventanas operativas más largas:

```yaml
bank.statement-download:
  slidingWindowSize: 10
  minimumNumberOfCalls: 5
  failureRateThreshold: 50
  waitDurationInOpenState: 5m
  permittedCallsInHalfOpenState: 1
```

No se deben copiar los mismos valores para todas las dependencias.

---

## 17. Máquina de estados de la saga

```mermaid
stateDiagram-v2
    [*] --> RECEIVED

    RECEIVED --> VALIDATING
    VALIDATING --> REJECTED: Datos inválidos
    VALIDATING --> DEBT_VALIDATED: Obligación válida

    DEBT_VALIDATED --> SUBMITTING_PAYMENT

    SUBMITTING_PAYMENT --> PAYMENT_CONFIRMED: APPROVED
    SUBMITTING_PAYMENT --> PAYMENT_REJECTED: REJECTED
    SUBMITTING_PAYMENT --> WAITING_PROVIDER: PENDING
    SUBMITTING_PAYMENT --> QUERYING_STATUS: UNKNOWN
    SUBMITTING_PAYMENT --> WAITING_DEPENDENCY: CIRCUIT_OPEN
    SUBMITTING_PAYMENT --> RETRY_SCHEDULED: Error transitorio

    WAITING_DEPENDENCY --> SUBMITTING_PAYMENT: Circuito recuperado
    WAITING_DEPENDENCY --> MANUAL_REVIEW: Deadline superado

    RETRY_SCHEDULED --> SUBMITTING_PAYMENT: nextRetryAt

    WAITING_PROVIDER --> PAYMENT_CONFIRMED: Callback confirmado
    WAITING_PROVIDER --> QUERYING_STATUS: Callback no recibido

    QUERYING_STATUS --> PAYMENT_CONFIRMED: Cobro encontrado
    QUERYING_STATUS --> PAYMENT_REJECTED: Cobro rechazado
    QUERYING_STATUS --> WAITING_DEPENDENCY: Circuito de consulta abierto
    QUERYING_STATUS --> MANUAL_REVIEW: Resultado inconcluso

    PAYMENT_CONFIRMED --> APPLYING_PAYMENT

    APPLYING_PAYMENT --> PAYMENT_APPLIED: Aplicación exitosa
    APPLYING_PAYMENT --> RETRYING_APPLICATION: Error técnico
    APPLYING_PAYMENT --> MANUAL_REVIEW: Conflicto funcional
    APPLYING_PAYMENT --> WAITING_DEPENDENCY: Core circuit OPEN

    RETRYING_APPLICATION --> APPLYING_PAYMENT

    PAYMENT_APPLIED --> WAITING_SETTLEMENT

    WAITING_SETTLEMENT --> RECONCILING: Banco y reporte disponibles
    WAITING_SETTLEMENT --> WAITING_DEPENDENCY: Banco no disponible
    WAITING_SETTLEMENT --> MANUAL_REVIEW: SLA superado

    RECONCILING --> COMPLETED: Coincidencia
    RECONCILING --> COMPLETED_WITH_OBSERVATION: Diferencia explicada
    RECONCILING --> MANUAL_REVIEW: Diferencia no explicada

    COMPLETED --> REVERSAL_PENDING: Reverso posterior
    COMPLETED_WITH_OBSERVATION --> REVERSAL_PENDING: Reverso posterior

    REVERSAL_PENDING --> COMPENSATING
    COMPENSATING --> REVERSAL_COMPLETED
    COMPENSATING --> WAITING_DEPENDENCY: Dependencia no disponible
    COMPENSATING --> MANUAL_REVIEW: Compensación no automática

    REJECTED --> [*]
    PAYMENT_REJECTED --> [*]
    COMPLETED --> [*]
    COMPLETED_WITH_OBSERVATION --> [*]
    REVERSAL_COMPLETED --> [*]
```

---

## 18. Estados de la saga

```typescript
type SagaStatus =
  | "RECEIVED"
  | "VALIDATING"
  | "SUBMITTING_PAYMENT"
  | "WAITING_PROVIDER"
  | "WAITING_DEPENDENCY"
  | "RETRY_SCHEDULED"
  | "QUERYING_STATUS"
  | "PAYMENT_CONFIRMED"
  | "APPLYING_PAYMENT"
  | "PAYMENT_APPLIED"
  | "WAITING_SETTLEMENT"
  | "RECONCILING"
  | "MANUAL_REVIEW"
  | "COMPENSATING"
  | "COMPLETED"
  | "COMPLETED_WITH_OBSERVATION"
  | "REJECTED"
  | "FAILED_FINAL"
  | "REVERSAL_COMPLETED";
```

Cada espera debe incluir una razón:

```typescript
interface WaitingReason {
  type:
    | "PROVIDER_CALLBACK"
    | "CIRCUIT_OPEN"
    | "BANK_MOVEMENT"
    | "SETTLEMENT_REPORT"
    | "RETRY_BACKOFF"
    | "MANUAL_DECISION";

  dependency?: string;
  nextEvaluationAt?: string;
  deadlineAt?: string;
}
```

---



---

## 20. Matriz de decisiones

| Resultado                 |    ¿Reintentar? | ¿Afecta el circuito? | Acción de la saga        |
| ------------------------- | --------------: | -------------------: | ------------------------ |
| Aprobado                  |              No |       Registra éxito | Continuar                |
| Fondos insuficientes      |              No |                   No | Finalizar rechazado      |
| Cuenta inválida           |              No |                   No | Solicitar corrección     |
| HTTP 429                  |              Sí |                   Sí | Backoff                  |
| HTTP 503                  |              Sí |                   Sí | Backoff                  |
| Timeout antes de enviar   |              Sí |                   Sí | Reintentar               |
| Timeout después de enviar | No directamente |                   Sí | Consultar estado         |
| Firma inválida            |              No | No como fallo normal | Alerta de seguridad      |
| Circuito abierto          |    Más adelante |      Ya está abierto | Esperar                  |
| Monto diferente           |              No |                   No | Revisión manual          |
| Webhook duplicado         |              No |                   No | No-op                    |
| Evento fuera de orden     | No inicialmente |                   No | Posponer o correlacionar |
| Contracargo               |              No |                   No | Iniciar compensación     |

---

## 21. Compensaciones

Una saga no ejecuta un rollback tradicional sobre sistemas externos. Ejecuta transacciones compensatorias.

| Operación completada  | Problema posterior | Compensación                         |
| --------------------- | ------------------ | ------------------------------------ |
| Intención creada      | Cliente cancela    | Cancelar intención                   |
| Autorización obtenida | No se capturará    | Anular autorización                  |
| Captura confirmada    | Cobro incorrecto   | Solicitar reembolso                  |
| Pago aplicado         | Reverso confirmado | Aplicación inversa                   |
| Cuota cerrada         | Contracargo        | Reabrir cuota                        |
| Ledger registrado     | Error confirmado   | Movimiento compensatorio             |
| Asiento enviado       | Reversión          | Contraasiento                        |
| Comprobante emitido   | Corrección         | Emitir nota o comprobante correctivo |

La Saga utiliza recuperación hacia adelante mediante continuación o reintento, y recuperación hacia atrás mediante transacciones compensatorias.

### Circuit Breaker durante una compensación

Una compensación también puede encontrar el circuito abierto.

```text
COMPENSATING
    ↓
CIRCUIT_OPEN
    ↓
WAITING_DEPENDENCY
    ↓
Reintento durable
```

No debe marcarse como compensada hasta que el efecto esté confirmado.

---

## 22. Inbox y Outbox

### Inbox

Evita procesar dos veces el mismo evento.

```sql
CREATE TABLE inbox_event (
    source              VARCHAR(100) NOT NULL,
    external_event_id   VARCHAR(200) NOT NULL,
    payload_hash        VARCHAR(128) NOT NULL,
    received_at         TIMESTAMP NOT NULL,
    processed_at        TIMESTAMP,
    status              VARCHAR(30) NOT NULL,

    UNIQUE (source, external_event_id)
);
```

### Outbox

Garantiza que el cambio de estado y el evento se registren dentro de la misma transacción local.

```text
Transacción local:
    1. Actualizar saga
    2. Registrar movimiento
    3. Insertar evento en outbox
    4. Commit

Proceso posterior:
    5. Publicar outbox
    6. Marcar como publicado
```

Transactional Outbox resuelve el problema de escribir en una base de datos y publicar un mensaje como dos operaciones independientes que podrían quedar inconsistentes.

---

## 23. Persistencia

### Entidades principales

```text
saga_instance
saga_step
saga_transition

payment_intent
payment_transaction
payment_attempt
payment_application

ledger_entry

settlement_batch
settlement_transaction
bank_movement
reconciliation_match

inbox_event
outbox_event

exception_case
manual_decision

circuit_state_snapshot
circuit_transition

audit_log
```

### Saga instance

```typescript
interface SagaInstance {
  sagaId: string;
  sagaType: string;
  status: SagaStatus;

  paymentIntentId: string;
  customerId: string;
  creditId: string;

  version: number;

  currentStep: string;
  waitingReason?: WaitingReason;

  businessDeadlineAt: string;
  nextExecutionAt?: string;

  createdAt: string;
  updatedAt: string;
}
```

### Saga step

```typescript
interface SagaStep {
  stepId: string;
  sagaId: string;
  stepName: string;

  status:
    | "NOT_STARTED"
    | "RUNNING"
    | "WAITING"
    | "SUCCEEDED"
    | "FAILED_RETRYABLE"
    | "FAILED_FINAL"
    | "COMPENSATING"
    | "COMPENSATED";

  attempt: number;
  maxAttempts: number;

  idempotencyKey: string;

  startedAt?: string;
  finishedAt?: string;
  nextRetryAt?: string;

  outcome?: PortOutcome;
  errorCode?: string;
  circuitName?: string;
  circuitState?: string;
}
```

---

## 24. Dead Letter Queue

Una DLQ debe recibir mensajes que no pudieron procesarse después del máximo de intentos técnicos.

La DLQ no reemplaza el gestor de excepciones de negocio.

```text
DLQ:
    Mensaje corrupto
    Schema incompatible
    Excepción no controlada
    Fallo técnico reiterado

Exception Case:
    Monto diferente
    Pago sin referencia
    Crédito ya pagado
    Diferencia de conciliación
    Decisión humana necesaria
```

AWS recomienda utilizar DLQ para aislar mensajes problemáticos que no pueden procesarse correctamente.

---

## 25. Simulación de dependencias

Los adaptadores falsos deben implementar los mismos puertos que producción.

```typescript
class FakePaymentProvider implements PaymentProviderPort {
  constructor(
    private readonly scenario: ProviderScenario
  ) {}

  authorize(command: AuthorizePaymentCommand) {
    return this.scenario.execute("AUTHORIZE", command);
  }

  capture(command: CapturePaymentCommand) {
    return this.scenario.execute("CAPTURE", command);
  }

  queryStatus(command: QueryPaymentCommand) {
    return this.scenario.execute("QUERY_STATUS", command);
  }

  refund(command: RefundPaymentCommand) {
    return this.scenario.execute("REFUND", command);
  }
}
```

### Escenario: circuito abierto

```yaml
scenario: provider_outage_opens_circuit

provider:
  operation: CAPTURE

responses:
  - HTTP_503
  - HTTP_503
  - TIMEOUT
  - HTTP_503
  - HTTP_503

circuitBreaker:
  minimumCalls: 5
  failureRateThreshold: 50
  openDuration: 30s
  halfOpenCalls: 2

expected:
  circuitState: OPEN
  sagaStatus: WAITING_DEPENDENCY
  paymentApplied: false
  paymentDuplicated: false
```

### Escenario: recuperación

```yaml
scenario: provider_recovers_in_half_open

initialCircuitState: OPEN

after: 30s

halfOpenResponses:
  - APPROVED
  - APPROVED

expected:
  circuitState: CLOSED
  sagaResumed: true
  finalSagaStatus: PAYMENT_CONFIRMED
```

### Escenario: captura ambigua

```yaml
scenario: timeout_after_capture

capture:
  sideEffect: CAPTURED
  response: TIMEOUT

queryStatus:
  response:
    outcome: APPROVED
    externalReference: CAP-12345

expected:
  captureAttempts: 1
  queryAttempts: 1
  paymentApplications: 1
  finalStatus: PAYMENT_APPLIED
```

---

## 26. Escenarios mínimos de prueba

### Flujo normal

1. Transferencia identificada.
2. Tarjeta autorizada y capturada.
3. Débito bancario confirmado.
4. Pago aplicado.
5. Liquidación conciliada.

### Circuit Breaker

6. Circuito se abre por errores consecutivos.
7. Las llamadas posteriores fallan rápidamente.
8. La saga entra en espera.
9. El circuito pasa a `HALF_OPEN`.
10. Las pruebas exitosas cierran el circuito.
11. Las pruebas fallidas vuelven a abrirlo.
12. La saga supera su deadline con circuito abierto.

### Ambigüedad

13. Timeout antes de ejecutar.
14. Timeout después de ejecutar.
15. Consulta de estado exitosa.
16. Consulta de estado también indisponible.
17. Webhook llega después de la consulta.

### Mensajería

18. Evento duplicado.
19. Evento fuera de orden.
20. Mensaje corrupto.
21. Mensaje enviado a DLQ.
22. Reinicio del worker a mitad del paso.
23. Outbox pendiente después de reinicio.

### Conciliación

24. Pago sin referencia.
25. Pago parcial.
26. Pago excedente.
27. Comisión esperada.
28. Comisión inesperada.
29. Liquidación agrupada.
30. Movimiento bancario tardío.
31. Contracargo posterior.

### Compensaciones

32. Reembolso exitoso.
33. Circuito abierto durante el reembolso.
34. Aplicación inversa duplicada.
35. Contraasiento contable pendiente.
36. Compensación enviada a revisión manual.

---

## 27. Observabilidad

La plataforma debe correlacionar:

```text
traceId
sagaId
paymentIntentId
paymentTransactionId
externalReference
settlementBatchId
bankMovementId
creditId
customerId
circuitName
```

OpenTelemetry permite instrumentar y recopilar trazas, métricas y logs de forma neutral respecto al proveedor de observabilidad.

### Métricas de saga

```text
saga_started_total
saga_completed_total
saga_failed_total
saga_manual_review_total
saga_compensation_total
saga_duration_seconds
saga_waiting_dependency_total
```

### Métricas del Circuit Breaker

```text
circuit_state
circuit_failure_rate
circuit_slow_call_rate
circuit_rejected_calls_total
circuit_opened_total
circuit_half_opened_total
circuit_closed_total
dependency_latency_seconds
```

### Métricas financieras

```text
payment_received_total
payment_applied_total
payment_duplicate_total
payment_unknown_total
settlement_expected_amount
settlement_received_amount
reconciliation_difference_amount
unmatched_bank_movements_total
chargebacks_total
```

### Alertas recomendadas

* Circuito abierto más tiempo que el SLA.
* Varios circuitos abiertos simultáneamente.
* Incremento de estados `UNKNOWN`.
* Incremento de conciliaciones no resueltas.
* Acumulación de sagas en espera.
* Mensajes en DLQ.
* Compensaciones pendientes.
* Diferencias financieras por encima del umbral.
* Llamadas en `HALF_OPEN` fallando repetidamente.

---

## 28. Seguridad y auditoría

Toda acción debe registrar:

* Usuario o sistema ejecutor.
* Fecha y hora.
* Dirección de transición.
* Estado anterior.
* Estado nuevo.
* Motivo.
* Referencia externa.
* Hash del payload.
* Evidencia.
* Identificador de correlación.

Las decisiones manuales deben requerir:

```text
Usuario autenticado
    +
Permiso específico
    +
Motivo obligatorio
    +
Evidencia opcional u obligatoria
    +
Registro inmutable
```

No se deben almacenar datos completos de tarjetas ni información sensible innecesaria dentro de eventos o logs.

---

## 29. Implementación de referencia

Una implementación sobre AWS podría utilizar:

```text
API Gateway
    ↓
ECS, EKS o Lambda
    ↓
Step Functions Standard o motor propio de sagas
    ↓
SQS para comandos
EventBridge para eventos
    ↓
PostgreSQL o DynamoDB
    ↓
Outbox Publisher
    ↓
S3 para archivos y evidencias
    ↓
CloudWatch y OpenTelemetry
```

Para Java:

```text
Spring Boot
Resilience4j
PostgreSQL
Kafka o SQS
Temporal o Step Functions
OpenTelemetry
```

Para Node.js:

```text
NestJS
PostgreSQL
SQS, Kafka o RabbitMQ
Temporal o Step Functions
Biblioteca de Circuit Breaker
OpenTelemetry
```

La tecnología elegida no cambia las reglas de dominio:

* Idempotencia.
* Persistencia durable.
* Transiciones válidas.
* Compensaciones.
* Separación de errores funcionales y técnicos.
* Conciliación con evidencia.

---

## 30. Flujo resumido

```mermaid
flowchart TD
    START["Comando o evento"] --> ENTRY["Validar, normalizar<br/>y deduplicar"]

    ENTRY --> ORCH["Saga Orchestrator"]
    ORCH --> PORT["Puerto de salida"]

    PORT --> CB{"Circuit Breaker"}

    CB -->|OPEN| WAIT["Esperar recuperación"]
    CB -->|CLOSED / HALF_OPEN| EXECUTE["Ejecutar operación<br/>con timeout"]

    EXECUTE --> OUTCOME{"Resultado"}

    OUTCOME -->|Aprobado| NEXT["Continuar"]
    OUTCOME -->|Rechazo funcional| FINAL["Finalizar o corregir"]
    OUTCOME -->|Transitorio| RETRY["Retry con backoff"]
    OUTCOME -->|Ambiguo| QUERY["Consultar estado"]
    OUTCOME -->|Conflicto| REVIEW["Revisión manual"]
    OUTCOME -->|Reverso| COMP["Compensar"]

    RETRY --> CB
    QUERY --> PORT
    WAIT --> DEADLINE{"¿Deadline vigente?"}

    DEADLINE -->|Sí| CB
    DEADLINE -->|No| REVIEW

    NEXT --> LEDGER["Ledger + Outbox"]
    COMP --> LEDGER
    LEDGER --> EVENT["Publicar evento"]
    EVENT --> ORCH
```

---

## 31. Reglas finales

1. El Circuit Breaker protege dependencias, no resuelve decisiones de negocio.
2. La Saga dirige el proceso financiero.
3. Un circuito abierto genera espera, no rechazo financiero.
4. Los rechazos funcionales no deben abrir circuitos.
5. Los timeouts ambiguos deben consultarse antes de reintentar.
6. Capturar, aplicar y liquidar son estados diferentes.
7. Cada operación crítica debe ser idempotente.
8. Los reintentos técnicos deben ser limitados.
9. Los reintentos largos deben persistirse como parte de la saga.
10. Las compensaciones son nuevos movimientos, no eliminaciones.
11. Inbox controla duplicados recibidos.
12. Outbox garantiza publicación confiable.
13. DLQ maneja mensajes técnicos problemáticos.
14. Los conflictos financieros van al gestor de excepciones.
15. La revisión manual es un puerto formal del sistema.
16. Cada circuito debe configurarse por dependencia y operación.
17. El circuito de consulta debe separarse del circuito de ejecución.
18. Toda transición debe quedar auditada.
19. Toda diferencia debe conservar evidencia.
20. La conciliación es el cierre financiero real del proceso.

## 32. Conclusión

La combinación de Saga Orquestada y Circuit Breaker permite construir un proceso financiero resistente a caídas, respuestas tardías, duplicados, timeouts, degradaciones y fallos parciales.

La Saga proporciona control sobre el ciclo de negocio:

```text
Continuar
Esperar
Reintentar
Consultar
Compensar
Escalar
```

El Circuit Breaker proporciona protección técnica:

```text
Detectar fallos repetitivos
Suspender llamadas
Evitar sobrecarga
Probar recuperación
Restablecer el tráfico
```

Junto con idempotencia, Inbox/Outbox, ledger inmutable, conciliación, DLQ, observabilidad y revisión manual, estos patrones permiten preservar la consistencia financiera sin depender de transacciones distribuidas largas ni asumir que los sistemas externos estarán siempre disponibles.
