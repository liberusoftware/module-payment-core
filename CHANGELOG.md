# Changelog

## Unreleased
- The package registers through the module manager only, not Laravel package discovery.
- Tests run standalone and in CI.

## 1.1.0
- Added `sendOutboundPayment()` and `sendOutboundBatch()` orchestration methods to `PaymentOrchestrator` using `OutboundPaymentAdapterContract`.

## 1.0.0
- Initial release of `liberusoftware/payment-core`.
