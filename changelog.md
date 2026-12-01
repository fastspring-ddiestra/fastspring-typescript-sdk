## 2.0.0 - 2026-12-01
### Breaking Changes
* **`CancelSurveyReasonsResponse`** and **`CancelSurveyRecordedResponse`** have been removed and replaced by the unified **`CancelSurveyResponse`** type; update all references and type guards to use `CancelSurveyResponse`.
* **`CancelSurveyClient.retrieve()`** now returns `core.HttpResponsePromise<CancelSurveyResponse>` instead of `core.HttpResponsePromise<subscriptions.RetrieveCancelSurveyResponse>`; remove any import of `RetrieveCancelSurveyResponse` from the `subscriptions` namespace.
* **`CreateProductsResponse`** and **`UpdateProductsResponse`** have been removed and replaced by the unified top-level **`CreateOrUpdateProductsResponse`** type; update all references accordingly.
* **`TaxResultItemSuccess`** and **`TaxResultItemError`** have been removed and replaced by the unified **`TaxResultItem`** type; `TaxResult.items` is now typed as `TaxResultItem[]` instead of a discriminated union.
### Added
* **`error`** field and **`Error`** enum value added to `AddCodesSuccessResponse`, `DeleteCodesSuccessResponse`, and `DeleteCouponSuccessResponse` to surface operation failures that are returned with HTTP 200 OK; always check `result` before assuming success.

