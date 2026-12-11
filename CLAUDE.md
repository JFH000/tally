# CLAUDE.md — App de finanzas personales (Android, MVP)

## Contexto
App Android de uso personal (un solo usuario, sideload, no Play Store) que reemplaza el registro manual de gastos. Lee las notificaciones de apps bancarias colombianas (Nequi, Bancolombia, Lulo Bank, tarjetas de crédito), extrae los movimientos (con un LLM como apoyo), detecta duplicados, identifica la cuenta de origen y los deja **pendientes** hasta que el usuario los confirma. También modela cuentas, tarjetas de crédito y bolsillos que generan rendimientos.

Toda la información vive **en el dispositivo**. Lo único que sale a la red es el texto mínimo necesario que se manda al LLM.

## Stack (no cambiar sin preguntar)
- Kotlin, Jetpack Compose (Material 3), arquitectura MVVM + capa de dominio (use cases).
- Room + SQLCipher para la base cifrada. La clave se genera y guarda con Android Keystore. No uses EncryptedSharedPreferences porque está deprecado.
- Hilt para DI, Coroutines + Flow, WorkManager para el procesamiento asíncrono y los reintentos.
- OkHttp + kotlinx.serialization para el cliente LLM.
- `NotificationListenerService` para la captura.
- minSdk 26, targetSdk la última estable.
- Tests: JUnit5 o JUnit4 + Truth y Robolectric donde haga falta. Room in-memory para los DAOs.

## Reglas generales para ti (Claude Code)
1. Antes de cada fase, propón un plan corto y espera mi OK. No implementes fases futuras por adelantado.
2. El dinero **nunca** se maneja como `Double`/`Float`. Usa `Long` en unidades menores (centavos de COP) y `BigDecimal` para los cálculos de interés, con redondeo `HALF_EVEN` solo al persistir.
3. Todo lo determinista va en código (origen, fingerprint, reglas de categoría, intereses). El LLM se usa solo para la extracción de texto libre, los duplicados ambiguos y la sugerencia de categoría.
4. Todo output del LLM se valida contra un schema (data class `@Serializable`). Si falla, se reintenta una vez con el error en el prompt; si vuelve a fallar, el movimiento queda en `NEEDS_REVIEW`. Nunca se inventan montos.
5. Nada de texto crudo de notificaciones en Logcat en builds release.
6. Cada parser, la deduplicación y el cálculo de intereses deben tener tests unitarios con fixtures de notificaciones reales anonimizadas (`app/src/test/resources/fixtures/`).
7. Commits pequeños por feature. Si una decisión de modelado es ambigua, pregúntame antes de seguir.
8. La lógica de dominio (matching, deduplicación, ciclos de tarjeta, intereses, aplicación de propuestas) va en un módulo Kotlin puro `:core:domain`, sin dependencias de Android. La app y el servidor MCP la comparten, y los tests corren rápido en la JVM.
9. Ninguna operación destructiva sin undo. Los movimientos descartados se pueden recuperar durante 30 días y toda propuesta aplicada se puede revertir completa.

## Modelo de datos (Room)

**Account**
- `id`, `name`, `institution`, `type`: `SAVINGS | CHECKING | WALLET | CREDIT_CARD | POCKET | CASH`
- `parentAccountId` (nullable; los bolsillos apuntan a su cuenta madre)
- `last4` (nullable), `currency` (default `COP`)
- `sourcePackages: List<String>` (apps cuyas notificaciones mapean a esta cuenta)
- Solo para tarjetas de crédito: `creditLimitMinor`, `statementDay` (día de corte), `dueDay` (día de pago)
- `isActive`
- **Nunca** se guardan números completos de tarjeta, CVV ni credenciales.

**InterestRate** (historial de tasas, porque cambian)
- `id`, `accountId`, `annualEffectiveRate` (EA, como String decimal → `BigDecimal`, p. ej. `"0.0900"`)
- `effectiveFrom` (fecha), `effectiveTo` (nullable)
- `accrualFrequency`: `DAILY`
- `payoutFrequency`: `DAILY | MONTHLY`
- `withholdingRate` (nullable, retención en la fuente sobre rendimientos, configurable)
- Una cuenta con tasa 0 o sin tasa no genera rendimiento. Ejemplo: la cuenta principal de Lulo tiene 0 % y sus bolsillos tienen EA > 0.

**InterestAccrual**
- `accountId`, `date`, `balanceMinor` (saldo de cierre usado), `grossMinor`, `withholdingMinor`, `netMinor`
- `status`: `ESTIMATED | RECONCILED`
- `reconciledTransactionId` (nullable)

**RawNotification**
- `id`, `packageName`, `title`, `text`, `postedAt`, `contentHash` (único)
- `processingStatus`: `NEW | PARSED | IGNORED | FAILED`, `error` (nullable)
- Se guarda siempre, para poder re-procesar cuando cambie un parser.

**Transaction**
- `id`, `accountId`, `counterAccountId` (nullable; transferencias entre cuentas propias)
- `kind`: `EXPENSE | INCOME | TRANSFER | CARD_PAYMENT | INTEREST | INTEREST_CHARGE | FEE | TAX | REFUND`
  - `INTEREST` = rendimiento que recibo. `INTEREST_CHARGE` = interés que pago (tarjeta, cuotas). `TAX` = GMF 4x1000 y retenciones.
- `amountMinor` (siempre positivo; el signo lo da `kind`)
- `amountIsEstimated` (bool; p. ej. compras en USD antes del extracto o GMF calculado)
- `originalAmountMinor`, `originalCurrency` (nullable; compras en moneda extranjera)
- `postedAt` (nullable; fecha en que el banco aplicó el movimiento, puede diferir de `occurredAt`)
- `refundOfId` (nullable; devolución o reverso ligado a la compra original)
- `replacesId` (nullable; preautorización cuyo monto final cambió)
- `reconciliationPeriodId` (nullable)
- `merchantRaw`, `merchantNormalized`, `categoryId` (nullable), `userNote` (lo que compré)
- `occurredAt`, `rawNotificationId` (nullable si es manual)
- `fingerprint`, `duplicateOfId` (nullable)
- `status`: `PENDING | NEEDS_REVIEW | CONFIRMED | DISCARDED | DUPLICATE`
- `extractionSource`: `REGEX | LLM | MANUAL`, `confidence` (0–1)

**Category**
- `id`, `name`, `parentId` (nullable), `kind` (`EXPENSE | INCOME`), `icon`
- Viene con un seed inicial editable: Mercado, Restaurantes, Transporte, Servicios, Arriendo, Salud, Educación, Entretenimiento, Suscripciones, Ropa, Regalos, Otros; e Ingresos: Salario, Monitorías, Rendimientos, Otros.

**MerchantRule**
- `merchantNormalized` (único), `categoryId`, `hitCount`, `source`: `USER | LLM_CONFIRMED`

**BalanceSnapshot**
- `accountId`, `balanceMinor`, `at`, `source`: `MANUAL | PARSED | STATEMENT`
- Se usa para la conciliación y como base del cálculo de intereses.

**InstallmentPlan** (compras diferidas a cuotas)
- `transactionId`, `installments` (n), `monthlyRate` (nullable, `BigDecimal` como String), `firstDueDate`, `paidInstallments`

**RecurringPayment** (suscripciones, seguros, servicios, arriendo)
- `id`, `name`, `accountId`, `merchantNormalized`, `categoryId`, `kind` (`EXPENSE | INCOME`)
- `expectedAmountMinor`, `amountTolerancePct` (default 5 %; más alto si `currency` ≠ COP)
- `currency`, `cadence`: `MONTHLY | YEARLY | WEEKLY | CUSTOM_DAYS`, `cadenceDays` (nullable), `dayOfMonth` (nullable), `toleranceDays` (default ±3)
- `nextExpectedDate`, `lastMatchedTransactionId`, `autoConfirm` (bool)
- `status`: `ACTIVE | PAUSED | CANCELLED`, `source`: `DETECTED | USER`
- `chargedOnlyOnStatement` (bool; p. ej. seguros que la tarjeta cobra sin notificar)

**Receivable** (me deben / debo)
- `id`, `personName`, `amountMinor`, `direction`: `OWED_TO_ME | I_OWE`, `originTransactionId`, `settledByTransactionId` (nullable), `note`

**ReconciliationPeriod**
- `id`, `accountId`, `periodStart`, `periodEnd`, `statementClosingBalanceMinor`, `status`: `OPEN | RECONCILED`, `reconciledAt`, `proposalId`

**AdjustmentProposal** / **ProposalItem** (cambios propuestos por Claude vía MCP; ver sección MCP)
- Proposal: `id`, `title`, `source` (texto libre, p. ej. "Extracto Lulo nov 2026"), `accountId`, `createdAt`, `expiresAt`, `status`: `PENDING | PARTIALLY_APPLIED | APPLIED | REJECTED | EXPIRED | REVERTED`, `expectedClosingBalanceMinor`
- Item: `id`, `proposalId`, `op`, `payloadJson`, `reason`, `statementLineRef`, `confidence`, `decision`: `PENDING | ACCEPTED | REJECTED`, `inverseOpJson` (para el undo)

**AuditLog**
- `at`, `actor`: `USER | PIPELINE | MCP`, `action`, `entityRef`, `detail`. Todo acceso por MCP queda registrado y es visible en la app.

## Pipeline de ingesta
```
NotificationListenerService
  → filtro por whitelist de packageName (configurable en ajustes)
  → guardar RawNotification (dedupe por contentHash)
  → encolar WorkManager
Worker:
  1. Parser regex específico del banco (interfaz BankParser, uno por banco).
     Si no hay match → LLM extractor (JSON validado).
  2. Resolver cuenta: packageName + last4 → Account. Si es ambiguo → NEEDS_REVIEW.
  3. Detectar transferencias propias y pagos de tarjeta (ver reglas).
  4. Deduplicación (ver reglas).
  5. Categoría sugerida: MerchantRule → si no hay, LLM con la lista CERRADA de categorías.
  6. Guardar como PENDING (o DUPLICATE / NEEDS_REVIEW).
```

## Reglas de deduplicación
- `fingerprint = hash(accountId, amountMinor, merchantNormalized, bucket de occurredAt de 10 min)`.
- Coincidencia exacta de fingerprint → `DUPLICATE` con `duplicateOfId`.
- Mismo `amountMinor` y misma cuenta dentro de ±30 min pero con comercio distinto → caso ambiguo: se le pregunta al LLM `{same: bool, reason}`. Ante la duda, se deja `PENDING` con una marca de "posible duplicado" visible en la UI. Nunca se descarta automáticamente un caso ambiguo.
- Debito en una cuenta propia + crédito del mismo monto en otra cuenta propia dentro de ±10 min → un solo `TRANSFER` con `counterAccountId`. No cuenta como gasto ni como ingreso.
- Pago a la tarjeta de crédito desde una cuenta → `CARD_PAYMENT`. No es gasto; el gasto ya se registró en cada compra con la tarjeta.
- Mover plata entre la cuenta principal y un bolsillo → `TRANSFER`.

## Casos del dominio (todos deben estar modelados y testeados)

### Tarjeta de crédito
- La tarjeta es un **pasivo**: las compras aumentan la deuda y su saldo se muestra como "debes $X".
- **Pago de la tarjeta desde una cuenta** = `CARD_PAYMENT` (`accountId` = cuenta origen, `counterAccountId` = tarjeta). Reduce la deuda y el saldo de la cuenta, pero **no es gasto**, porque cada compra ya se registró como gasto. Si llegan dos notificaciones (el débito en la cuenta y "pago recibido" en la tarjeta), se agrupan en un solo movimiento.
- Un pago vía PSE desde otro banco puede aplicarse días después: la ventana de matching para pagos de tarjeta es de hasta 4 días.
- Pagos parciales, mínimos o totales; un sobrepago deja **saldo a favor** (se permite deuda negativa).
- **Compras a cuotas:** la notificación casi nunca dice las cuotas, así que al confirmar una compra con tarjeta de crédito se muestra un selector de cuotas (default 1). El gasto se reconoce completo en la fecha de compra, en su categoría; la deuda se amortiza por cuota con `InstallmentPlan`. Los intereses de las cuotas son `INTEREST_CHARGE`.
- **Intereses corrientes y de mora, cuota de manejo, seguros:** normalmente solo aparecen en el extracto. Entran por conciliación como `INTEREST_CHARGE` o `FEE`, en la categoría "Intereses y comisiones".
- **Avance en efectivo:** `TRANSFER` de la tarjeta a la cuenta `CASH` (o a la cuenta destino) + `FEE` de comisión + intereses desde el día uno.
- **Compras en moneda extranjera:** se guardan `originalAmountMinor` + `originalCurrency`. El monto en COP queda `amountIsEstimated = true`, calculado con una TRM configurable a mano, hasta que el extracto fija el valor real.
- **Ciclo de facturación:** a partir de `statementDay` y `dueDay`, calcula el período de cada compra. Una compra después del corte va al siguiente extracto. Expón `getCardCycle(account, date)` en `:core:domain`.

### Cuentas débito y billeteras
- **GMF 4x1000:** configurable por cuenta (exenta o no, con monto exento opcional). Si aplica, se genera un `TAX` estimado por cada salida, que se concilia con el extracto. No codifiques reglas de exención de ningún banco; todo es configurable.
- **Preautorizaciones** (gasolina, hoteles, alquiler de carros, apps de transporte): si en menos de 72 h llega otra notificación del mismo comercio y la misma cuenta con un monto distinto, se propone *reemplazo* (`replacesId`), no duplicado ni gasto nuevo.
- **Reversos y devoluciones:** ver la sección "Reembolsos".
- **Retiro en cajero:** `TRANSFER` a la cuenta `CASH` + `FEE` si hay comisión. Los gastos en efectivo se registran a mano.
- **Transferencias a terceros** (Bre-B, Nequi a Nequi, llaves): `EXPENSE` por defecto, salvo que la contraparte sea una cuenta propia. Al confirmar se ofrece la opción "Le presté / me deben", que crea un `Receivable`.
- **Gastos compartidos:** al confirmar se puede dividir en "mi parte" (gasto) y "me deben" (`Receivable`). Cuando el pago entra, se liquida el receivable en vez de contarlo como ingreso.
- **Ingresos:** salario y monitorías son `INCOME`. Un reembolso de trabajo liquida un receivable.
- **Movimientos entre la cuenta principal y un bolsillo:** `TRANSFER`.
- **Fechas:** guarda `occurredAt` y `postedAt`. Los reportes usan `occurredAt`; la conciliación tolera la diferencia entre ambas.

### Reembolsos (refunds, reversos, devoluciones)
- **Detección:** palabras clave en el parser ("reverso", "devolución", "reembolso", "abono … compra") o crédito de un comercio al que antes se le pagó. El LLM extrae `isRefund` cuando el regex no alcanza.
- **Emparejamiento con la compra original:** se buscan compras de la misma cuenta y el mismo comercio normalizado en los últimos 90 días.
  - Primero, un candidato con el mismo monto.
  - Si no hay, un candidato con monto mayor, y se trata como reembolso parcial.
  - Si hay un solo candidato claro, se liga solo (`refundOfId`). Si hay varios o ninguno, se pregunta en la bandeja: "¿De qué compra es este reembolso?", con una lista de candidatos y la opción "No sé / sin compra".
- **Efectos:**
  - En los reportes resta del gasto de la categoría original, en el mes en que se *recibe* (configurable: el mes de recepción o el de la compra original).
  - En una tarjeta de crédito reduce la deuda. Si la compra fue a cuotas, se ajusta el `InstallmentPlan`; si hay ambigüedad, se crea una propuesta de ajuste para que el usuario decida.
  - Si la compra original estaba ligada a un `Receivable` (gasto compartido), el reembolso se reparte de forma proporcional.
- **Casos especiales:**
  - Se aceptan varios reembolsos parciales sobre una misma compra, pero la suma nunca puede superar el monto original; si lo supera, el movimiento va a `NEEDS_REVIEW`.
  - Reembolso en otra cuenta distinta a la de la compra (p. ej. compra con tarjeta, devolución a Nequi): se permite ligarlo de todas formas.
  - Un reverso de un cobro duplicado del banco anula los dos movimientos en el reporte.
  - Un reembolso todavía pendiente ("te devolveremos en 5–15 días") se puede registrar como `Receivable` contra el comercio, que se liquida cuando llega el reembolso.

### Pagos recurrentes (suscripciones, seguros, servicios)
- **Detección automática:** un worker semanal busca el mismo comercio normalizado en la misma cuenta con al menos 3 ocurrencias, un intervalo de 30 ± 3 días (o 365 / 7 días) y una variación de monto ≤ tolerancia. Cuando encuentra uno, sugiere "Parece que pagas Spotify cada mes, ~$ 16.900 el día 5. ¿Registrar como recurrente?" con las opciones [Sí, confirmar automáticamente] [Sí, pero preguntarme] [No].
- **Creación manual:** también se puede crear uno a mano (arriendo, seguros, plan de celular).
- **Cuando llega un movimiento que coincide:**
  - Si `autoConfirm` está activo y el monto está dentro de la tolerancia, se confirma solo con su categoría. La app envía una notificación silenciosa con [Deshacer].
  - Si el monto cambió más que la tolerancia, el movimiento queda pendiente con el badge "Subió de $ 16.900 a $ 19.900", y se ofrece actualizar el monto esperado.
  - En suscripciones en USD, se compara `originalAmountMinor` en vez del monto en COP para no generar falsas alarmas por la TRM.
- **Cuando no llega:**
  - Si pasa `nextExpectedDate + toleranceDays` sin match, se avisa: "No vimos el cobro de Seguro X (esperado el 5)". Las opciones son: llegará en el extracto, fue cancelado o lo pagué de otra forma.
  - Si `chargedOnlyOnStatement = true`, no se avisa y se espera a la conciliación. Además, el MCP entrega la lista de recurrentes esperados del período para que Claude los busque en el extracto.
- **Cobros que caen en fin de semana o festivo** pueden correrse: la tolerancia de días cubre ese caso.
- **No se generan movimientos fantasma automáticos.** Un recurrente esperado solo se muestra como proyección (en el home y en el disponible real), nunca como movimiento confirmado, hasta que hay evidencia.
- **Prueba gratis → cobro:** si aparece un primer cobro de un comercio que tiene historial de $ 0 o $ 1 (preautorización de prueba), se marca "¿Nueva suscripción?".
- El dedup de un recurrente usa la misma lógica general, para que la notificación duplicada de un mismo cobro no confirme dos veces.

### Períodos conciliados
- Al aplicar una conciliación, el período queda `RECONCILED` y el saldo de cierre se fija con un `BalanceSnapshot(source = STATEMENT)`.
- Si se edita un movimiento dentro de un período conciliado, la app muestra una advertencia ("esto descuadra el extracto de noviembre") y el período vuelve a `OPEN`.

## Intereses de bolsillos (tipo Lulo)
- Tasa diaria: `(1 + EA)^(1/365) − 1`, calculada con `BigDecimal` (MathContext de 20 dígitos).
- Un worker diario calcula `InterestAccrual` por cada cuenta con tasa > 0, usando el saldo de cierre del día. El saldo sale del último `BalanceSnapshot` + movimientos confirmados.
- Usa la tasa vigente en esa fecha según `InterestRate.effectiveFrom/effectiveTo`.
- Si `payoutFrequency = DAILY`, el rendimiento suma al saldo del bolsillo cada día (interés compuesto). Si es `MONTHLY`, se acumula y se abona a fin de mes.
- Cuando llega una notificación real de abono de rendimientos, se crea `Transaction(kind = INTEREST)` y se concilia con los accruals estimados del período (`RECONCILED`). La diferencia se muestra en la UI.
- Tests obligatorios: tasa 0 → cero; cambio de tasa a mitad de mes; retención; payout diario vs mensual; saldo que cambia durante el mes.

## LLM (provider configurable)
- Interfaz `LlmClient` con implementación `OpenAiCompatibleClient`. La URL base, el modelo y la API key se configuran en ajustes. Default: NVIDIA NIM (endpoint compatible con OpenAI).
- La API key se cifra con Keystore; nunca va hardcodeada ni en el repo.
- Antes de enviar: redactar secuencias de dígitos largas (más de 4), saldos ("saldo disponible …") y nombres propios si es posible. Solo se envía el texto de la notificación, el nombre del banco y la lista de categorías.
- Usa `response_format`/JSON mode si el modelo lo soporta; si no, pide JSON estricto en el prompt. Valida siempre.
- Prompts versionados en `llm/prompts/` como constantes, con tests sobre el parseo de respuestas mockeadas.
- Timeout, backoff exponencial y circuito abierto: si el LLM falla, la notificación queda `FAILED` y se reintenta después. La app funciona sin red; lo que dependía del LLM queda en `NEEDS_REVIEW`.

## Experiencia de usuario
La meta de la app es reemplazar el registro manual, así que cualquier fricción en confirmar mata el proyecto.

### Principios
- **Confirmar un movimiento toma 1 toque en el caso típico y máximo 3 en el peor.**
- La app propone y el usuario decide. Nada cambia saldos confirmados sin que el usuario lo vea.
- Todo saldo dice de dónde sale: "Conciliado al 30 nov" o "Estimado". Un toque muestra cómo se calculó.
- Los errores se ven y se corrigen, nunca fallan en silencio.

### Confirmar desde la notificación (flujo principal)
- Por cada movimiento nuevo, la app publica su **propia notificación**, por ejemplo: "Nequi · $ 23.500 · Rappi → Restaurantes".
  - Acciones: **[Confirmar]**, **[Editar]** y una respuesta inline (`RemoteInput`) "¿Qué compraste?". Responder confirma con esa nota.
  - Si la categoría es incierta (no hay regla de comercio), la acción principal es **[Elegir categoría]**, que abre la app directo en ese movimiento.
  - Si hay varios pendientes, las notificaciones se agrupan ("4 movimientos por confirmar").
- Los pagos de tarjeta, las transferencias propias y los movimientos a bolsillos se confirman solos cuando el emparejamiento es exacto. Solo se notifican si son ambiguos.

### Bandeja de pendientes (pantalla principal)
- Lista de tarjetas: monto grande, cuenta con color e ícono, comercio, hora, categoría sugerida y badges.
- Swipe a la derecha confirma, swipe a la izquierda descarta, siempre con snackbar de **Deshacer** por 5 s y haptics.
- Chips con las 5 categorías más probables (por comercio, hora y día) para cambiar con un toque.
- Botón "Confirmar N de alta confianza" para los movimientos con una regla de comercio confirmada 3 o más veces.
- Si la cuenta es tarjeta de crédito, aparece un selector de cuotas (1 por defecto).
- Acciones secundarias: dividir gasto (mi parte / me deben), marcar como préstamo, cambiar cuenta, marcar duplicado.
- Badges claros:
  - "Posible duplicado": un toque abre la comparación lado a lado.
  - "Monto estimado (USD 12,99)".
  - "Pago de tarjeta: no cuenta como gasto".
  - "Reemplaza preautorización de $ 50.000".
- Sección **"No entendí esto"**: notificaciones que no se pudieron parsear, con un formulario para clasificarlas a mano. La clasificación se guarda como fixture para mejorar el parser.

### Home
- **Disponible real** = saldo de cuentas − lo que debes pagar en el próximo corte de cada tarjeta. Es el número más importante.
- Patrimonio neto (activos − deudas), gasto del mes vs el mes anterior por categoría y rendimiento estimado de los bolsillos este mes.
- Próximos pagos de tarjeta con fecha y monto (total y mínimo, si se conoce), cuotas activas y receivables pendientes.
- **Próximos 30 días**: recurrentes esperados (suscripciones, seguros, arriendo) y su efecto en el disponible real.
- Pantalla **Suscripciones**: total mensual y anual, historial de precio por cada una, alertas de subida de precio y botón de pausar o marcar como cancelada.

### Cuentas
- Cuenta madre con sus bolsillos anidados; cada bolsillo muestra su tasa EA y lo que ha rendido este mes.
- Tarjeta: cupo usado / disponible, período actual, fecha de corte y de pago, cuotas activas.
- Estado de conciliación de cada cuenta y acceso a "Conciliar con extracto".

### Onboarding
1. Explicar en una pantalla qué lee la app y qué sale del teléfono (solo el texto de la notificación, al LLM).
2. Pedir el permiso de acceso a notificaciones con un deep link a la pantalla del sistema.
3. Pedir la exclusión de la optimización de batería. Detectar el fabricante (Xiaomi, Samsung, etc.) y mostrar las instrucciones específicas.
4. Crear las cuentas a partir de lo detectado: "Vimos una notificación de Lulo Bank, ¿crear la cuenta?". Para tarjetas se piden últimos 4, día de corte, día de pago y cupo.
5. Pedir el saldo inicial de cada cuenta (`BalanceSnapshot` manual).

### Otros
- Quick Settings tile + widget para registrar un gasto en efectivo en 2 toques.
- Montos en formato COP (`$ 23.500`), modo oscuro y textos accesibles (TalkBack).
- **Debug** (solo en build debug): log de notificaciones capturadas con su `packageName`, para descubrir los paquetes de cada banco y armar fixtures.

## Servidor MCP: conciliación con extractos usando Claude

### Objetivo
El usuario le pasa a Claude (Claude Code o Claude Desktop) el PDF de su extracto y le dice "acomoda los números de Lulo de noviembre". Claude lee el extracto, consulta la app por MCP, compara y **crea una propuesta de ajustes**. El usuario la revisa y la aplica desde el teléfono.

**Claude nunca modifica datos directamente.** La única tool de escritura crea propuestas.

### Transporte y seguridad
- El servidor MCP corre **dentro de la app**: Ktor + Streamable HTTP en un foreground service. Usa el SDK oficial de MCP para Kotlin; verifica la versión actual y que soporte Streamable HTTP del lado servidor. Si no lo soporta, implementa el JSON-RPC mínimo sobre Ktor.
- Se activa solo con el toggle **"Conectar con Claude"**:
  - Hace bind en la IP privada del Wi-Fi, puerto 8765, ruta `/mcp`. Rechaza todo lo que no venga de un rango privado.
  - Usa un bearer token aleatorio de 256 bits, regenerable con un toque y guardado con Keystore.
  - Se apaga solo después de 20 min sin llamadas.
  - Mientras está activo hay una notificación persistente: "Claude conectado · 12 consultas · [Desconectar]".
- La pantalla de conexión muestra, listo para copiar:
  - Claude Code: `claude mcp add --transport http finanzas http://<IP>:8765/mcp --header "Authorization: Bearer <TOKEN>"`
  - Claude Desktop: el bloque JSON de configuración usando un puente stdio→HTTP (p. ej. `mcp-remote` con header de autorización). Verifica la sintaxis actual antes de mostrarla.
- Cada llamada queda en `AuditLog` y se ve en "Actividad de Claude".
- Privacidad: al activar el toggle, la app avisa que los movimientos consultados se enviarán a Claude. Hay una opción "No compartir notas personales" que omite `userNote`.

### Tools de lectura
- `list_accounts()`: id, nombre, tipo, institución, last4, saldo actual (con flag de estimado), cuenta madre, tasa vigente, datos de ciclo si es tarjeta y estado del último período conciliado.
- `list_transactions(account_id, from, to, statuses?, cursor?)`: paginado, máximo 200 por página. Incluye pendientes, con su estado, para que Claude sepa qué falta confirmar.
- `get_card_cycle(account_id, reference_date)`: inicio y fin del período (corte) y fecha de pago.
- `get_balance_history(account_id, from, to)`: snapshots y saldo calculado por día.
- `list_categories()`
- `get_interest_accruals(account_id, from, to)`
- `list_recurring(account_id?, from, to)`: recurrentes activos y las ocurrencias esperadas en el rango, con su estado (matched / missing).
- `list_refunds(account_id, from, to)`: reembolsos con la compra a la que están ligados, y los que están sin ligar.
- `reconcile_statement(account_id, period_start, period_end, opening_balance, closing_balance, lines[])`
  - Cada línea: `{ref, date, description, amount, direction: DEBIT|CREDIT, currency?, original_amount?, installment?: "3/12"}`.
  - El matching es **determinista**, en `:core:domain`:
    - Un candidato debe tener el mismo monto (tolerancia configurable solo para compras en moneda extranjera) y una fecha dentro de ±3 días de `occurredAt` o `postedAt` (±4 días para pagos de tarjeta).
    - El score combina similitud de comercio normalizado (Jaro-Winkler o tokens) y cercanía de fecha.
    - Se hace asignación uno a uno greedy por score.
  - Devuelve: `matched`, `missing_in_app` (está en el extracto, falta en la app), `missing_in_statement` (está en la app, no en el extracto), `amount_mismatch`, `possible_duplicates`, `pending_that_match` (pendientes que el extracto confirma) y `balance_check` (saldo de la app vs el extracto, diferencia y diferencia restante si se aplica todo lo propuesto).
- `get_proposal(proposal_id)`: estado y decisiones del usuario.

### Tool de escritura
- `create_adjustment_proposal(account_id, title, source, expected_closing_balance, items[])`
  - Cada item: `{op, payload, reason, statement_line_ref?, confidence}`. `reason` es una frase legible para el usuario, por ejemplo: "Cuota de manejo de nov que no tenía notificación".
  - Operaciones permitidas:
    - `CREATE_TRANSACTION`
    - `UPDATE_TRANSACTION` (solo monto, fecha, `postedAt`, kind y categoría)
    - `CONFIRM_PENDING`, `MARK_DUPLICATE`, `DISCARD_TRANSACTION`
    - `SET_FX_FINAL_AMOUNT`, `CREATE_INSTALLMENT_PLAN`, `LINK_REFUND`
    - `RECONCILE_INTEREST`, `SET_BALANCE_SNAPSHOT`, `CLOSE_PERIOD`
  - El servidor valida cada item (que las cuentas existan, los montos sean > 0 y las categorías existan) y calcula el saldo resultante. Si no cuadra con `expected_closing_balance`, la propuesta se acepta igual pero marcada como "No cuadra por $ X".
  - Devuelve el `proposal_id` y un resumen. La app publica la notificación "Claude propone 7 ajustes para Lulo · nov".

### Prompt MCP
Expón un prompt `conciliar_extracto(account)` con este flujo:
1. Leer el extracto completo.
2. `list_accounts` → identificar la cuenta (por last4 o institución).
3. `get_card_cycle` si es tarjeta, para fijar el período.
4. `reconcile_statement` con todas las líneas.
5. Para cada diferencia, decidir la operación. Las reglas:
   - Nunca inventar montos.
   - Si algo es dudoso, ponerle confidence baja y explicarlo en `reason`.
   - Los pagos de tarjeta son `CARD_PAYMENT`, nunca `EXPENSE`.
   - Los cargos sin notificación (intereses, cuota de manejo, GMF) se crean con su kind correcto.
6. `create_adjustment_proposal`, con `CLOSE_PERIOD` al final solo si el saldo cuadra.
7. Resumirle al usuario qué encontró y decirle que revise la propuesta en el teléfono.

### UX de las propuestas en la app
- Abrir una propuesta muestra primero el **resumen de saldo**: "Saldo en la app $ 1.230.000 → después de aplicar $ 1.198.500 = extracto ✓" (o "No cuadra por $ X").
- Los items se agrupan por tipo: Faltaban en la app · Montos corregidos · Duplicados · Pendientes que el extracto confirma · Intereses y comisiones · Cierre de período.
- Cada item viene seleccionado por defecto si su confidence es ≥ 0,8; si es menor, viene sin seleccionar y marcado "Revisa esto". Muestra `reason` y la línea del extracto, y un toque abre el antes/después.
- Botones **"Aplicar seleccionados"** y **"Rechazar todo"**.
- Se aplica en una sola transacción de Room. La propuesta se puede revertir completa durante 7 días (con `inverseOpJson`).
- Las propuestas expiran a los 7 días sin respuesta.
- Al aplicar con `CLOSE_PERIOD`, la cuenta pasa a "Conciliado al <fecha>" con un check verde.

### Tests MCP
- Matching: duplicados de monto, fechas en el borde de la ventana, compras en USD, pagos de tarjeta aplicados tarde, cuotas "3/12".
- Que la aplicación de una propuesta sea atómica y que el undo restaure exactamente el estado anterior.
- Que sin token, con un token inválido o desde una IP pública la respuesta sea 401/403.
- Que no exista ningún path de escritura distinto a `create_adjustment_proposal`.

## Fases
- **Fase 0:** scaffolding con los módulos `:app` y `:core:domain`, Hilt, Room + SQLCipher, todas las entidades, migraciones, seed de categorías, pantalla de debug de notificaciones.
- **Fase 1:** NotificationListener + RawNotification + parser regex de **Nequi** + bandeja de pendientes con swipe/undo + notificación propia con acciones e inline reply + onboarding de permisos.
- **Fase 2:** cuentas, tarjetas de crédito (ciclo, cuotas, pagos), resolución de origen, transferencias propias, deduplicación, preautorizaciones, reversos, receivables y split.
- **Fase 3:** cliente LLM (extracción + categorías + duplicados ambiguos), MerchantRules, "Confirmar N de alta confianza" y la sección "No entendí esto".
- **Fase 4:** intereses de bolsillos, GMF, snapshots, home con "disponible real", períodos conciliados, emparejamiento de reembolsos, detección de recurrentes y pantalla de suscripciones.
- **Fase 5:** servidor MCP (lectura + `reconcile_statement` + propuestas), pantalla de propuestas con undo y "Actividad de Claude".
- **Fase 6:** export CSV (compatible con importación de Bluecoins si es viable), backup cifrado local, widget y Quick Settings tile.

## Fuera de alcance (por ahora)
iOS, sincronización en la nube, multiusuario, Open Finance/APIs bancarias, scraping de apps bancarias, presupuestos y gráficas avanzadas.
