# Changelog

## [2.0.0] - 2026-03-15
### Added
- Saved payment methods (`/methods`)
- Transaction history endpoint with filtering
- Partial capture support
- `metadata` field on payments

### Changed
- Auth now requires Bearer JWT (was API key)
- Amount fields now use cents (integer) instead of decimal

### Removed
- Deprecated v1 `/charge` endpoint

## [1.4.0] - 2025-11-20
### Added
- Partial refund support

## [1.3.0] - 2025-08-01
### Added
- Payment cancellation endpoint
