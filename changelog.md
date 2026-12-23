## 4.0.0 - 2026-12-23
### Breaking Changes
* **`CheckoutClient.createAddendum()`**, **`updateAddendum()`**, **`submitAddendum()`**, and **`archiveAddendum()`** — removed from `CheckoutClient`; remove all call sites for these methods.
* **`CreateCheckoutAddendumBody`**, **`UpdateCheckoutAddendumBody`**, **`SubmitAddendumCheckoutRequest`**, and **`ArchiveAddendumCheckoutRequest`** — exported types removed; remove all imports and references.
* **`CheckoutSession`** — now requires `lineItems` (`CheckoutQuoteLineItem[]`) and `taxAmountMinor` (`number`); callers constructing this type must supply both fields.
### Added
* **`CheckoutSession.lineItems`** and **`CheckoutSession.taxAmountMinor`** — new required fields providing itemised pricing and tax details on checkout sessions.
* **`GetOrdersLabTestsRequest.sampleId`** — new optional filter for exact, case-insensitive sample ID lookup via `LabTestsClient.getOrders()`.
* **`ClientFacingAppointment.requiresBookedAddress`** — new optional boolean field indicating whether a confirmed address is required for the appointment.
### Changed
* **`ClientFacingUnassignedOrderChangedData`** — now extends `ClientFacingOrder` directly rather than duplicating its fields; public shape is equivalent but the type relationship is now explicit.

## 3.0.0 - 2026-12-18

### Added

* **Test-kit fulfillment** — added `TestkitFulfillmentClient` methods for creating, retrieving, listing, and cancelling fulfillments and listing their orders, with types and webhook events for unregistered test kits.
* **Unassigned order lifecycle** — added assigned and unassigned order webhook variants so orders created before registration can be represented without user identifiers.
* **Lab operations** — added methods for clinical reports, collection instructions, ABNs, labels, requisitions, result files, order communications, promotions, test version history, phlebotomy cancellation reasons, unmatched-result activity and physicians, and organization-template resolution.
* **Typed service errors** — added `ConflictError`, `InternalServerError`, and `ServiceUnavailableError`.
* **Historical-pull progress** — added in-progress webhook types for supported timeseries resources.

### Changed

* **Orders awaiting registration** — `ClientFacingOrder.userId` is now optional and is absent until an unregistered test-kit order is assigned to a user.
* **Order webhook typing** — `ClientFacingOrderChanged` is now a union of `ClientFacingAssignedOrderChanged` and `ClientFacingUnassignedOrderChanged`. Assigned-order webhook payloads retain their existing fields; narrow the event variant before reading user identifiers.
* **Unmatched results** — `LabTestsClient.getUnmatchedResult()` now returns `UnmatchedResult` directly; the type adds physician, lab-account, critical-review, activity, accession-number, and collection-date details.
* **Returned lab data** — lab-test, communication-settings, lab-account, and team lab-account responses include newly required metadata fields.

### Removed

* **Unmatched-result staleness flag** — removed `UnmatchedResult.isStale`; use the result's current review and activity state.

### Beta

* **Checkout payments** — replaced payment `method` with `flow` and moved hosted-checkout URLs and PaymentIntent secrets into a discriminated `payment` handoff. Added patient-experience and shared-payment-token controls, receipt URLs, and appointment and payee details.
* **Checkout quotes** — replaced quote-level collection and pricing fields with condition-keyed `variants`, added `labAccountId`, and narrowed `orderSet` to a discriminated single-lab-test order set.


## 2.0.0 - 2026-09-24

### Added

* **Order tracking** — added `LabTestsClient.getOrderTracking()`, tracking types, and an order-tracking webhook type.
* **Test-kit idempotency** — added optional idempotency controls when creating a test-kit order.
* **Result and status details** — added stale-result indicators and expanded order-status values.
* **Horizon AI device reliability** — added reliability columns for query selection, grouping, and aggregate expressions.

### Changed

* **Pricing conditions** — `PricingModifierMarkerPricingConditions.keys` is now required; callers constructing this type must supply it.

### Removed

* **Legacy timeseries methods** — removed the non-grouped `vitals` methods (including `steps()` and `heartrate()`) and their request types. Use the corresponding `*Grouped()` methods and handle their paginated grouped responses.
* **Hypnogram timeseries** — removed `hypnogram()`, `hypnogramGrouped()`, their types, and the sleep-stream hypnogram field. Use sleep-cycle summaries and events.
* **Deprecated event fields** — removed `ClientFacingSource.name`, `logo`, and `slug`; `ProviderConnectionCreated.source`; and `HistoricalPullCompleted.isFinal`. Use source context, `ProviderConnectionCreated.provider`, and the completed event itself.

### Beta

* **Checkout** — added `CheckoutClient` methods for quotes and checkout sessions, with checkout webhook types and the `upfront_payment` billing value.
* **Order-set pricing estimates** — added `LabTestsClient.estimateOrderSetPricing()` and pricing types.

## 1.3.0 - 2026-08-14

### Added

* **Orderable-test search** — added `CompendiumClient.searchOrderableTests()` and the related request and response types.
* **Unmatched lab-result management** — added methods for listing, testing, reviewing, accepting, and resolving unmatched results, together with match-review webhook types.
* **Lab-test pricing** — added pricing types and optional `includePricing` and `labAccountId` request fields.
* **Provider and lab coverage** — added Google Health provider and OAuth values and the MTL lab value.
* **Lab metadata** — added optional source interpretation, lab logo URL, and lab-location website fields.

### Changed

* **Request controls** — added SSE reconnection settings and support for merging `additionalBodyParameters` into serialized request bodies.
* **Errors** — `JunctionError.requestId` exposes the response request ID, and `JunctionTimeoutError` now extends `JunctionError` while remaining an `Error`.

### Beta

* **Aggregate and lab-report states** — added the result-table resource and processing-error parsing state without affecting the stable-surface SemVer calculation.

## 1.2.0 - 2026-06-05
### Added
* **`AlignExpr`** — new public symbol
* **`AlignExprCarry`** — new public symbol
* **`CarryBackwardExpr`** — new public symbol
* **`CarryForwardExpr`** — new public symbol
* **`CarryNearestExpr`** — new public symbol
### Changed
* **`Query`** — new optional field(s): align
### Beta
* **`LabReportResult`** — field(s) removed: isSensitive
* **`LabReportResultIsSensitive`** — public symbol removed
* **`LabReportResultSensitivity`** — new public symbol

## 1.1.0 - 2026-05-27
### Added
* **`LabTestsClient.updateOrder()`** — new method to update a modifiable order's scheduled activation date via PATCH, accepting an `UpdateOrderBody` with `orderId` and optional `activateBy`.
* **`UpdateOrderBody`** — new request type for the `updateOrder` method, supporting `orderId` and an optional nullable `activateBy` date string.
* **`LabReportResultIsSensitive`** and **`LabReportResultLoincMatchStatus`** — new enum types added as optional fields on `LabReportResult` to surface sensitivity classification and LOINC match status.
* **`GetOrderCommunicationSettingsResponse`**, **`PatchOrderCommunicationSettingsBody`**, and **`PatchOrderCommunicationSettingsResponse`** — new types for managing order-level SMS communication settings.

## 1.0.1 - 2026-05-07
* chore: deprecate sleep stream method
* Mark the `GetStreamBySleepId` method on `SleepClient` as deprecated via
* a `@deprecated` JSDoc tag. This signals to consumers that the method
* should no longer be used and may be removed in a future release.
* Key changes:
* Added `@deprecated` annotation to `SleepClient.GetStreamBySleepId`
* 🌿 Generated with Fern

## 1.0.0 - 2026-05-06
* Initial SDK generation
* 🌿 Generated with Fern
