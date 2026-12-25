# Ecoprima — Reactivación del marketplace B2B y diseño de pagos

**Fecha:** 25/12/2026  
**Estado:** propuesta para el futuro refactor; no implementada ni contratada.

## 1. Propósito

Ecoprima será un marketplace de economía circular entre empresas, orientado a la compraventa e intercambio de excedentes industriales, subproductos de cadenas productivas, materiales recuperados y sobrantes de construcción, incluso en grandes volúmenes. La plataforma debe facilitar que un material aprovechable vuelva a la cadena de valor en lugar de descartarse.

La publicación debe permitir especificar material, calidad, unidad de medida, cantidad disponible, lote, ubicación, precio, moneda, modalidad de entrega o retiro y documentación pertinente. Se podrán negociar ofertas, reservar lotes y registrar el cumplimiento comercial.

## 2. Objetivo del módulo de pagos

Ofrecer una experiencia integrada, similar a un marketplace comercial: el comprador paga desde el flujo de compra; la plataforma verifica y registra el estado del pago; el vendedor recibe una autorización de despacho o retiro. No se pretende que el comprador remita comprobantes manuales ni gestione un circuito bancario complejo. Algunos proveedores utilizan infraestructura bancaria o de billeteras por debajo de la interfaz.

Se contemplan ARS, USD y stablecoins (por ejemplo USDT o USDC), según cobertura contractual, jurídica y técnica de cada proveedor. USD fiduciario y una stablecoin no son lo mismo; establecer moneda y red explícitamente.

### Modalidades diferentes

- **Cobro confirmado:** el proveedor acredita o confirma el pago y Ecoprima autoriza la entrega según las reglas de la orden.
- **Split payments:** el proveedor distribuye el importe entre vendedor y marketplace, incluyendo la comisión de plataforma. No implica custodia hasta la entrega.
- **Preautorización y captura:** se reserva temporalmente un importe en una tarjeta y luego se captura o cancela. No equivale a un depósito en garantía; tiene límite temporal y medios elegibles.
- **Escrow:** un tercero habilitado mantiene fondos en garantía hasta que se cumple la condición contractual (recepción, inspección o conformidad). Permite gestionar desacuerdos y liberaciones o devoluciones conforme al contrato. No debe presentarse como disponible en Ecoprima hasta validar un proveedor real.

## 3. Proveedores candidatos

| Proveedor | Monedas / alcance | Capacidades | Limitación principal |
| --- | --- | --- | --- |
| [Mercado Pago](https://www.mercadopago.com.ar/developers/es/docs/split-payments/split-1-1/overview) | ARS, Argentina | Checkout Pro y API, split 1:1 vendedor/plataforma, OAuth, webhooks, devoluciones. | No acredita por sí mismo un escrow controlado por conformidad. Requiere onboarding del vendedor y validar límites y condiciones. |
| [Mobbex](https://www.mobbex.com/split-payments/) | ARS | Checkout, distribución entre originante y proveedores, reglas de comisión. | Validar procesadoras, aranceles, liquidación y posibilidad de retención. |
| [dLocal for Platforms](https://www.dlocal.com/es/nuestras-soluciones/dlocal-for-platforms/) | Según país y moneda | Cobros, splits, subcuentas de vendedores, liquidaciones y calendarios configurables. | Validar oferta comercial argentina, límites, tarifas y liberación condicionada a recepción; no asumir escrow. |
| [dLocal Go](https://helpcenter.dlocalgo.com/es/articles/12059682-split-payments) | Según mercado | Split entre cuentas de vendedor y colaborador por API; incorporación y aceptación bilateral. | Requiere cuentas aprobadas; reparto al procesar el pago, no custodia. |
| [Talo Pay](https://talo.com.ar/transfer) | ARS | CVU/alias por orden, conciliación automática, API y notificación. | [No ofrece split automático](https://talo.com.ar/partner); comisión de plataforma por vía separada. Es una transferencia subyacente. |
| [Escrow.com](https://www.escrow.com/api) | USD y otras divisas admitidas | Custodia de terceros, inspección y aceptación, intermediario, comisión, webhooks, sandbox. | [Argentina figura entre países admitidos](https://www.escrow.com/support/faqs/what-countries-regions-does-escrowcom-support), pero se debe confirmar elegibilidad de empresas, mercancías y cuentas; para grandes importes suele requerir transferencias. |
| [Bitso Business](https://bitso.com/ar/business/products/multi-currency-account) | ARS, USD y activos virtuales compatibles | API de cobros/pagos, conversión, cuentas multimoneda y conciliación. | Validar onboarding, límites, titularidad por vendedor, split y custodia de entrega; no se confirmó escrow. |
| [Binance Pay](https://merchant.binance.com/es-AR/how-to-accept/USDT) | USDT, USDC y otros activos compatibles | Checkout cripto y API para comercios; confirmación y webhooks. | Alta comercial/KYB; no equivale a escrow ni se confirmó reparto a vendedores. |

### Referencias de costos consultadas

- [Mercado Pago Checkout](https://www.mercadopago.com.ar/herramientas-para-vender/check-out): las tasas dependen del medio de pago, provincia y plazo de acreditación.
- [Talo](https://talo.com.ar/pricing): escala B2C publicada de 0,8–1% + IVA según volumen; solicitar cotización B2B.
- [Escrow.com](https://www.escrow.com/fee-calculator): tarifa estándar USD de 2,4% para operaciones entre USD 5.000,01 y USD 50.000 (mínimo USD 130), más gastos aplicables. En USD 10.000, la tarifa base sería USD 240, sin gastos adicionales.
- Mercado Pago documenta capturas diferidas: [Orders API: 5 días](https://www.mercadopago.com.ar/developers/es/docs/checkout-api-orders/payment-management/reserve-capture-cancel), [Payments API: 7 días para tarjetas elegibles](https://www.mercadopago.com.ar/developers/es/docs/checkout-api-payments/payment-management/capture-authorized-payment?scope=prod).

Referencias consultadas el 25/12/2026, no son ofertas comerciales ni acuerdos. Confirmar costos, IVA, retenciones, contracargos, topes, plazo de liquidación, cuentas empresariales, reembolsos y servicio antes de contratar.

## 4. Flujo comercial propuesto

Ejemplo ilustrativo: un fabricante vende 10 toneladas de plástico recuperado por ARS 5.000.000.

1. El comprador acepta una oferta. Se crea la orden con cantidad, precio, moneda y condiciones; se reserva el lote con vencimiento.
2. La orden genera una intención de pago única en el proveedor elegido. El comprador completa el checkout integrado.
3. El webhook del proveedor notifica cambios. El backend consulta la API, verifica identidad, monto, moneda, orden y estado, y registra la confirmación. Una pantalla de éxito o un comprobante aportado no bastan.
4. Si los fondos alcanzaron el estado exigido por la modalidad de la operación, se habilita el retiro o despacho.
5. El comprador registra recepción, cantidad, pesaje, calidad y conformidad; se contemplan entregas parciales y diferencias.
6. En modalidad con escrow contratado, se libera el dinero al vendedor y la comisión acordada conforme al contrato. En modalidad de cobro directo, el dinero ya puede haber sido acreditado al vendedor.
7. Si hay un reclamo, se registra evidencia y se activa el procedimiento de mediación, suspensión de liberación cuando corresponda, devolución total/parcial o resolución.
8. Se concilian cobro, liquidación, comisión, impuestos y comprobantes; se cierra la operación.

Los intercambios sin dinero podrán negociarse como dos entregas relacionadas con cantidades y valores de referencia; si existe diferencia monetaria, se crea un pago por esa diferencia. El tratamiento fiscal y la documentación deben validarse.

## 5. Arquitectura propuesta para el refactor

```mermaid
flowchart TD
    UI[Marketplace Ecoprima] --> ORD[Orden y reserva de lote]
    ORD --> PAY[Servicio de pagos multiproveedor]
    PAY --> MP[Adaptador Mercado Pago]
    PAY --> ALT[Adaptadores dLocal / Bitso / otros]
    PAY --> ESC[Proveedor de custodia habilitado]
    MP --> WH[Recepción y verificación de webhooks]
    ALT --> WH
    ESC --> WH
    WH --> PAY
    PAY --> ORD
    ORD --> LOG[Despacho, entrega y conformidad]
    LOG --> PAY
    PAY --> AUD[Conciliación y auditoría]
```

- Reutilizar y auditar el proyecto actual antes de seleccionar cambios de arquitectura (aplicación, cliente, API y base de datos).
- Separar dominio de órdenes, reservas, entregas y reclamos del dominio de pagos.
- Definir un contrato de adaptador con capacidades explícitas: crear pago, consultar, recibir evento, capturar/cancelar reserva, reembolsar, liberar custodia y conciliar, según soporte real. No exponer una capacidad no soportada.
- Estado de orden independiente de estado financiero. Ejemplos: borrador, pendiente de pago, reservado, habilitado para despacho, en tránsito, recibido, en disputa, cerrado, cancelado. Estados de pago: pendiente, autorizado, confirmado, en custodia, liquidado, rechazado, expirado, reembolsado, contracargo.
- Registrar identificador interno y externo, monto exacto en unidad monetaria mínima, moneda/red, fecha, comisión, saldo liquidado, registro de eventos y correlación. Contemplar pagos parciales, expiración e idempotencia.
- Verificar autenticidad de webhooks con el mecanismo del proveedor, reconciliar contra API, tolerar duplicados y eventos fuera de orden. Reintentos acotados y auditoría sin credenciales ni datos de tarjeta. No marcar pagos por retorno del navegador.
- Usar checkout alojado o tokenización del proveedor; secretos solo servidor/gestor de secretos, entornos de prueba y producción separados. No guardar claves privadas de billeteras ni datos sensibles de tarjeta.
- Control de acceso por empresa/rol, identificación empresarial (CUIT/KYB), comprobantes, evidencia de entrega y conciliación contable. Facturación e impuestos separados de la confirmación del pago.
- La aplicación no mantendrá dinero de terceros en una billetera propia. Contratar un proveedor adecuado para cualquier custodia, conversión o liquidación condicionada. Revisar normas aplicables del [BCRA](https://www.bcra.gob.ar/archivos/Pdfs/texord/t-snp-psp.pdf) y [CNV/PSAV](https://www.cnv.gov.ar/SitioWeb/RegistrosPublicos/Psav), obligaciones fiscales y clasificación ambiental de los materiales. No presumir que toda clase de residuo puede comercializarse sin autorización.

## 6. Etapas sugeridas

- [ ] Diagnóstico y refactor del proyecto existente: estructura, seguridad, esquema de datos, catálogo, usuarios/empresas, órdenes y despliegue reproducible.
- [ ] MVP ARS: Mercado Pago split 1:1, confirmación por webhook/API, registro de comisión y reserva de mercadería, usando sandbox antes de cualquier operación real.
- [ ] Prueba de integraciones para empresas de alto volumen: dLocal, Mobbex y Talo (sin asumir split en Talo).
- [ ] Prueba de pagos en moneda extranjera y stablecoins: Bitso Business y, como alternativa de checkout, Binance Pay; verificar las capacidades B2B y de liquidación.
- [ ] Evaluación de custodia externa: Escrow.com y/o proveedor habilitado que permita liberación contra entrega y resolución de disputas. Validar disponibilidad y costos para empresas argentinas.
- [ ] Flujo de prueba completo: pago pendiente, aprobado/rechazado, duplicado, expirado, devolución, discrepancia, entrega parcial y conformidad; sin cobros reales hasta autorización y validación.
- [ ] Definir tarifas de plataforma y acuerdos de uso, onboarding, responsabilidades, logística, facturación y documentación de materiales.

**Decisión inicial:** módulo de pagos independiente y multiproveedor, Mercado Pago como candidato del MVP en pesos, dLocal y Bitso Business como candidatos para escala/multimoneda, y custodia real externa para operaciones protegidas. No se ha contratado ningún servicio ni cambiado código de Ecoprima con este documento.
