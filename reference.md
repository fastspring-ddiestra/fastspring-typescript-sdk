# Reference
## Accounts
<details><summary><code>client.accounts.<a href="/src/api/resources/accounts/client/Client.ts">list</a>({ ...params }) -> FastSpring.GetAllAccounts</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of your accounts.

If no parameters are sent, the operation will return an array of account IDs.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.accounts.list({
    email: "first.last@domain.com",
    custom: "customKey",
    global: "ab-Cd9e8F6ghiJ-Okl3M3n",
    orderId: "aAB0cdefGHiJkL0m8n8OpQ",
    orderReference: "ABC230906-7581-30108",
    subscriptionId: "84a1bCDEf86g_-HijK_LMN",
    products: "product-testing",
    refunds: "true",
    limit: 50,
    page: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.ListAccountsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AccountsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.accounts.<a href="/src/api/resources/accounts/client/Client.ts">create</a>({ ...params }) -> FastSpring.CreateOneAccountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new account object.

When you create an account, we recommend to include the customer's country. Some transactions may fail if you do not include it, as this field is required for specific payment methods.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.accounts.create({
    contact: {
        first: "First",
        last: "Last",
        email: "first.last@domain.com"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.CreateOneAccountRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AccountsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.accounts.<a href="/src/api/resources/accounts/client/Client.ts">retrieve</a>({ ...params }) -> FastSpring.GetOneAccount</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the details of an account with the given `account_id`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.accounts.retrieve({
    account_id: "abcDEFgHiJklM1N-3OP9q"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.RetrieveAccountsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AccountsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.accounts.<a href="/src/api/resources/accounts/client/Client.ts">update</a>({ ...params }) -> FastSpring.UpdateOneAccountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an account by setting the values of the parameters passed. Any parameters not provided are left unchanged.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.accounts.update({
    account_id: "account_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.UpdateOneAccountRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AccountsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.accounts.<a href="/src/api/resources/accounts/client/Client.ts">retrieveAuthenticate</a>({ ...params }) -> FastSpring.AuthenticateAccount</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the URL of a customer's Account Management Portal.

To direct customers to land on the **Subscriptions** tab instead of the **Orders** tab, append <code>#/subscriptions</code> to the URL returned in the API response.       
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.accounts.retrieveAuthenticate({
    account_id: "abcDEFgHiJklM1N-3OP9q"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.RetrieveAuthenticateAccountsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AccountsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Coupons
<details><summary><code>client.coupons.<a href="/src/api/resources/coupons/client/Client.ts">list</a>() -> FastSpring.ListCouponsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns an array of all coupon path identifiers.

**Note:** Returns path identifiers only — not full coupon objects.
Use `GET /coupons/{coupon_id}` to retrieve full details for a specific
coupon. Expansion is not supported on this endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.coupons.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `CouponsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.coupons.<a href="/src/api/resources/coupons/client/Client.ts">create</a>({ ...params }) -> FastSpring.CreateCouponsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new coupon or updates an existing one. The operation is
determined automatically based on whether the `coupon` path identifier
already exists — no separate update endpoint is required.

The `action` field in the response confirms which operation was
performed: `coupon.create` or `coupon.update`.

**Warning:** Including the `codes` array in an update request
permanently replaces all existing codes. Omit the `codes` field to
preserve existing codes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.coupons.create({
    coupon: "summer-sale-2026",
    orderLevelDiscount: true,
    discount: {
        type: "flat",
        amount: {
            USD: 10,
            EUR: 9,
            GBP: 8
        }
    },
    reason: {
        en: "Summer Sale \u2014 $10 off your order"
    },
    limit: 500,
    available: {
        start: "2026-06-01",
        end: "2026-08-31"
    },
    codes: ["SUMMER10"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.CouponRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CouponsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.coupons.<a href="/src/api/resources/coupons/client/Client.ts">retrieve</a>({ ...params }) -> FastSpring.CouponResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns full details for a specific coupon by its path identifier.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.coupons.retrieve({
    coupon_id: "summer-sale-2026"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.RetrieveCouponsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CouponsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.coupons.<a href="/src/api/resources/coupons/client/Client.ts">createCodes</a>({ ...params }) -> FastSpring.AddCodesSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Adds new codes to an existing coupon. This operation is additive —
existing codes are preserved and the new codes are appended.

**Code handling**

- **Case:** Codes are normalized to uppercase on storage. `summer10`
  and `SUMMER10` are treated as the same code.
- **Duplicates:** Duplicate codes within a single request are
  accepted without error and echoed verbatim in the response, but
  storage silently dedupes to a single entry per unique
  (case-insensitive) code. Call
  `GET /coupons/{coupon_id}/codes` after a write to confirm the
  stored state.
- **Format:** Codes must contain only alphanumeric characters,
  hyphens, and underscores. Spaces and other special characters
  are rejected.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.coupons.createCodes({
    coupon_id: "summer-sale-2026",
    codes: ["SUMMER10", "SUMMER20", "SUMMER30"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.AddCodesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CouponsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.coupons.<a href="/src/api/resources/coupons/client/Client.ts">delete</a>({ ...params }) -> FastSpring.DeleteCouponSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes a coupon by its path identifier.

**Warning:** A coupon cannot be deleted while it has active codes.
Remove all codes first using `DELETE /coupons/{coupon_id}/codes`,
then delete the coupon.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.coupons.delete({
    coupon_id: "summer-sale-2026"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.DeleteCouponsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CouponsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Events
<details><summary><code>client.events.<a href="/src/api/resources/events/client/Client.ts">listProcessed</a>({ ...params }) -> FastSpring.GetEventsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of processed events within a specific time range.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.events.listProcessed({
    begin: "2025-01-01",
    end: "2025-01-31"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.ListProcessedEventsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.events.<a href="/src/api/resources/events/client/Client.ts">listUnprocessed</a>({ ...params }) -> FastSpring.GetEventsResponseUnprocessed</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of unprocessed events within a specific time range.

After you retrieve a missed event, you can mark it as processed by posting to the `/events` endpoint.  
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.events.listUnprocessed({
    begin: "2025-01-01",
    end: "2025-01-31"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.ListUnprocessedEventsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.events.<a href="/src/api/resources/events/client/Client.ts">update</a>({ ...params }) -> FastSpring.EventsUpdateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Marks an event with the given `event_id` as either **processed** or **unprocessed**.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.events.update({
    event_id: "ABCDEFGHIJK1LMNOPQR2STUV3WXYZAB",
    processed: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.UpdateasingleeventRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EventsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Invoices
<details><summary><code>client.invoices.<a href="/src/api/resources/invoices/client/Client.ts">create</a>({ ...params }) -> FastSpring.InvoicePostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates and finalizes a new invoice with custom contacts, items, pricing, and optional payment configuration.

This endpoint returns a detailed invoice object, including totals, payment URLs, and contact metadata, based on the request body provided.      
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.invoices.create({
    currencyCode: "USD",
    languageCode: "en",
    autoConvertPaymentCurrency: true,
    contacts: [{
            contactType: "deliverTo",
            contact: {
                email: "recipient@example.com",
                firstName: "John",
                lastName: "Smith",
                phoneNumber: "+1 555 000-0001",
                companyName: "Example Company",
                website: "https://example.com"
            },
            address: {
                addressLine1: "123 Main Street",
                addressLine2: "Suite 100",
                city: "Metropolis",
                postalCode: "12345",
                country: "US"
            },
            organization: {
                organizationName: "Example Company",
                organizationType: "S Corporation"
            }
        }, {
            contactType: "billTo",
            contact: {
                email: "billing@example.com",
                firstName: "Jane",
                lastName: "Doe",
                phoneNumber: "+1 555 000-0002",
                companyName: "Sample Corp",
                website: "https://samplecorp.example",
                fullName: "Jane Doe"
            },
            address: {
                addressLine1: "456 Elm Street",
                addressLine2: "Building B",
                city: "Gotham",
                region: "CA",
                postalCode: "90210",
                country: "US"
            },
            organization: {
                organizationName: "Sample Corp",
                organizationType: "Corporation",
                organizationReference: "REF-001"
            }
        }],
    dueDate: "2026-12-01T00:00:00Z",
    invoiceNote: "Sample invoice note for reference.",
    invoiceItems: [{
            productPath: "sample-product",
            quantity: 4,
            sku: "SKU-123",
            useCatalogPricing: true,
            display: "Sample Product Display Name",
            summary: "Short product summary here.",
            extendedItemDescription: "Extended product description with additional details."
        }],
    paymentMethod: "CARD",
    mode: "TEST",
    tagsJson: "{\"costCenter\": \"CC-1042\", \"purchaseOrder\": \"PO-2026-Q2-0042\"}"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.InvoiceRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InvoicesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.invoices.<a href="/src/api/resources/invoices/client/Client.ts">retrieve</a>({ ...params }) -> FastSpring.InvoiceGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the full details of an invoice using its unique `invoiceId`.

This endpoint returns all invoice metadata, contacts, items, organization info, and calculated financial totals including tax, discount, and shipping.    
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.invoices.retrieve({
    invoiceId: "ABCD0EF1GHIJKLMNOPQRSTUVWXYZ"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.RetrieveInvoicesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InvoicesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Orders
<details><summary><code>client.orders.<a href="/src/api/resources/orders/client/Client.ts">list</a>({ ...params }) -> FastSpring.GetAllOrders</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of your orders by order ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.orders.list({
    begin: "2025-01-01",
    end: "2025-01-31",
    products: "furious-falcon"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.ListOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="/src/api/resources/orders/client/Client.ts">update</a>({ ...params }) -> FastSpring.UpdateOrderTagsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates order tags and attributes.

Active subscriptions with these attributes will automatically update to reflect the new tags and attributes.      
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.orders.update({
    orders: [{
            order: "abcDEFgHiJklM1N-3OP9q"
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.UpdateOrderTagsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="/src/api/resources/orders/client/Client.ts">retrieve</a>({ ...params }) -> FastSpring.GetOrdersById</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the details of an order with the given `order_id`.

If you specify multiple order IDs in the request, the response will return an array with each order object.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.orders.retrieve({
    order_id: "abcDEFgHiJklM1N-3OP9q"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.RetrieveOrdersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OrdersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Products
<details><summary><code>client.products.<a href="/src/api/resources/products/client/Client.ts">list</a>() -> FastSpring.GetAllProducts</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of all product path IDs.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.products.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `ProductsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.<a href="/src/api/resources/products/client/Client.ts">createOrUpdate</a>({ ...params }) -> FastSpring.CreateOrUpdateProductsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates products or updates existing products.

If you are creating products in bulk, you can add up to 300 at a time.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.products.createOrUpdate({
    products: [{
            product: "new-laptop",
            display: {
                en: "New Laptop"
            },
            pricing: {
                price: {
                    USD: 444.99,
                    EUR: 899.99
                },
                trial: 14,
                interval: "month",
                intervalLength: 1,
                quantityBehavior: "allow",
                paymentCollected: true,
                paidTrial: false,
                quantityDiscounts: {
                    "10": 25
                },
                discountReason: {
                    en: "Seasonal Promotion"
                },
                discountDuration: 1,
                reminderNotification: {
                    enabled: true,
                    interval: "day",
                    intervalLength: 3
                },
                overdueNotification: {
                    enabled: true,
                    interval: "day",
                    intervalLength: 3,
                    amount: 10
                },
                cancellation: {
                    interval: "month",
                    intervalLength: 2
                }
            },
            badge: {
                en: "Best Value"
            },
            rank: 1,
            description: {
                summary: {
                    en: "A lightweight, high-performance laptop."
                },
                action: {
                    en: "Buy now to experience unparalleled portability."
                },
                full: {
                    en: "The New Laptop is designed for students and professionals on the go."
                }
            },
            fulfillment: {
                instructions: {
                    en: "Ships within 2-3 business days.",
                    es: "Se env\u00EDa en 2-3 d\u00EDas h\u00E1biles."
                }
            },
            image: "https://example.com/images/new-laptop.jpg",
            format: "digital",
            sku: "sku-98765",
            attributes: {
                color: "Silver",
                storage: "512GB SSD"
            }
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.CreateoneormorenewproductsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.<a href="/src/api/resources/products/client/Client.ts">retrieve</a>({ ...params }) -> FastSpring.GetProductsByPth</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the details of an existing product with the given `product_path`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.products.retrieve({
    product_path: "premium-laptop"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.RetrieveProductsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.<a href="/src/api/resources/products/client/Client.ts">delete</a>({ ...params }) -> FastSpring.DeleteProductSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a product with the given `product_path`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.products.delete({
    product_path: "premium-laptop"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.DeleteProductsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.<a href="/src/api/resources/products/client/Client.ts">previewTax</a>({ ...params }) -> FastSpring.TaxResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Preview estimated indirect taxes (VAT, GST, sales tax) for products before checkout.

Returns per-item details:
- `jurisdiction`, `taxType`, `taxRate`, `taxPercent`, `taxPrice`, and localized display amounts.

Send requests as one or more country/currency groups:
- U.S. groups: include `zip` at the **group level** to compute sales tax. If omitted, the response may return `taxRate: 0` and `taxPrice: 0`. ZIP is only supported at the group level.
- Pricing:


  - Virtual/non-catalog items: `pricing.price` is required.
  - Catalog items: if `pricing.price` (or `price`) is provided, it overrides the catalog price for the preview.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.products.previewTax({
    groups: [{
            country: "US",
            currency: "USD",
            zip: "35006",
            items: [{
                    product: "virtual-coaching",
                    pricing: {
                        price: 299
                    }
                }]
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.TaxRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProductsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Quotes
<details><summary><code>client.quotes.<a href="/src/api/resources/quotes/client/Client.ts">list</a>({ ...params }) -> FastSpring.ListAllQuotesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of your quotes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.quotes.list({
    createdEmail: "jane.doe@example.com",
    onlyQuoteId: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.ListQuotesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `QuotesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.quotes.<a href="/src/api/resources/quotes/client/Client.ts">create</a>({ ...params }) -> FastSpring.Quote</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new quote with an open status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.quotes.create({
    items: [{
            product: "add-on-subscription"
        }],
    name: "Name of the quote",
    recipient: {
        email: "jane.doe@example.com",
        first: "Jane",
        last: "Doe"
    },
    recipientAddress: {
        country: "US",
        postalCode: "12345"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.CreateQuoteRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `QuotesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.quotes.<a href="/src/api/resources/quotes/client/Client.ts">retrieve</a>({ ...params }) -> FastSpring.Quote</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the details of an existing quote with the given `quote_id`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.quotes.retrieve({
    quote_id: "AB1CD23EFG45H6IJKLMNOPQ78R9S"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.RetrieveQuotesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `QuotesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.quotes.<a href="/src/api/resources/quotes/client/Client.ts">update</a>({ ...params }) -> FastSpring.Quote</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing quote with the given `quote_id` by setting the values of the request body passed. Any properties not provided will be left unchanged.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.quotes.update({
    quote_id: "AB1CD23EFG45H6IJKLMNOPQ78R9S",
    currency: "USD",
    expirationDateDays: 30,
    fulfillmentTerm: "ON_PAYMENT",
    items: [{
            product: "add-on-subscription"
        }],
    name: "Name of the quote",
    recipient: {
        email: "jane.doe@example.com",
        first: "Jane",
        last: "Doe"
    },
    recipientAddress: {
        country: "US",
        postalCode: "12345"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.UpdateQuoteRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `QuotesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.quotes.<a href="/src/api/resources/quotes/client/Client.ts">cancel</a>({ ...params }) -> FastSpring.Quote</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancels a quote with the given `quote_id` and sets the status to `CANCELED`. Once canceled, the quote link is no longer available.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.quotes.cancel({
    quote_id: "AB1CD23EFG45H6IJKLMNOPQ78R9S"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.CancelQuotesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `QuotesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Returns
<details><summary><code>client.returns.<a href="/src/api/resources/returns/client/Client.ts">create</a>({ ...params }) -> FastSpring.PostReturnsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates an order return request for full, partial, or combined refunds and returns processing details for each requested return.

Use the **Examples** dropdown in the **Try It!** panel to select a request body:



  | Example           | Description                                                                                         |
  |-------------------|-----------------------------------------------------------------------------------------------------|
  | **Full return**   | Submits a full refund for the specified order, returning 100% of its value without item‑level details. |
  | **Partial return**| Issues a partial refund for the specified order, refunding only the listed items and amounts.       |
  | **Combined return**| Mixes modes: one order is fully refunded, while another gets a partial refund on specified items.  |
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.returns.create({
    returns: [{
            order: "abCdE1FGH2Hij3KLMnOpqR",
            reason: "DUPLICATE_ORDER",
            note: "As requested by customer",
            notification: "ORIGINAL",
            refundType: "FULL"
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.PostReturnsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ReturnsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.returns.<a href="/src/api/resources/returns/client/Client.ts">retrieve</a>({ ...params }) -> FastSpring.GetReturnsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the details of one or more returns.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.returns.retrieve({
    return_id: "aBCDE12fGH3iJkL4mNOpqr"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.RetrieveReturnsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ReturnsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Subscriptions
<details><summary><code>client.subscriptions.<a href="/src/api/resources/subscriptions/client/Client.ts">list</a>({ ...params }) -> FastSpring.GetAllSubscriptionsInstancesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of all subscription IDs.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.list({
    accountId: "abCdE1FGH2Hij3KLMnOpqR",
    begin: "2025-01-01",
    end: "2025-12-31",
    products: "product-12345",
    page: 1,
    limit: 50
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.ListSubscriptionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="/src/api/resources/subscriptions/client/Client.ts">update</a>({ ...params }) -> FastSpring.UpdateSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates active subscriptions, including product changes, discounts, add-ons, renewal settings, and more.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.update({
    subscriptions: [{
            subscription: "aBCDE12fGH3iJkL4mNOpqr",
            product: "new-monthly-subscription",
            quantity: 1,
            coupons: ["coupon_code"],
            prorate: true
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.UpdateSubscriptionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="/src/api/resources/subscriptions/client/Client.ts">estimate</a>({ ...params }) -> FastSpring.EstimateSubscriptionSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generates a preview of the estimated charges, credits, or refunds for a subscription before making any changes.

This endpoint returns a prorated estimate for only one subscription per request.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.estimate({
    subscription: "aBCDE12fGH3iJkL4mNOpqr",
    product: "hulu",
    quantity: 1,
    pricing: {
        price: {
            USD: 50,
            EUR: 45
        }
    },
    addons: [{
            product: "extra-storage",
            quantity: 2,
            pricing: {
                price: {
                    USD: 5,
                    EUR: 4.5
                }
            }
        }],
    prorate: true,
    coupons: ["20AMOFF"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.EstimateSubscriptionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="/src/api/resources/subscriptions/client/Client.ts">transfer</a>({ ...params }) -> FastSpring.TransferSubscriptionSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Transfers up to 20 subscriptions from a source account to a target account within the same `siteId`.



  - `sourceAccountId` and `targetAccountId` (if provided) must reference the same `siteId`.
  - A maximum of 20 subscriptions can be transferred per request.


In the “Try It!” panel, open the **EXAMPLES** dropdown to select a request example:



  | **Request example**             | **When to use it**                                                                                          |
  | ---------------------------- | ---------------------------------------------------------------------------------------------------------- |
  | New Account Transfer     | Create a new target account **and** transfer subscriptions in one call.                                     |
  | Existing Account Transfer | Transfer subscriptions to an **existing** target account.                                                  |
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.transfer({
    initiatedBy: "first.last@domain.com",
    sourceAccountId: "aAB0cdefGHiJkL0m8n8OpQ",
    targetAccount: {
        email: "first.last@domain.com",
        account: {
            firstName: "First",
            lastName: "Last",
            company: "Company Name",
            phone: "555-555-5555",
            language: "en",
            address: {
                line1: "123 Main Street",
                city: "Santa Barbara",
                region: "US-CA",
                country: "US",
                postalCode: "93101"
            }
        }
    },
    subscriptions: ["1abc2DE_FGhIjKLm3NoPQR", "12cDfgHIjKLmNOPqRs_tUV"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.TransferSubscriptionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="/src/api/resources/subscriptions/client/Client.ts">retrieve</a>({ ...params }) -> FastSpring.GetASubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the details of a subscription with the given `subscription_id`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.retrieve({
    subscription_id: "1abc2DE_FGhIjKLm3NoPQR",
    accountId: "abCdE1FGH2Hij3KLMnOpqR",
    begin: "2025-01-01",
    end: "2025-12-31",
    products: "product-12345"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.RetrieveSubscriptionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="/src/api/resources/subscriptions/client/Client.ts">cancel</a>({ ...params }) -> FastSpring.CancelSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancels an active subscription with the given `subscription_id`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.cancel({
    subscription_id: "1abc2DE_FGhIjKLm3NoPQR"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.CancelSubscriptionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="/src/api/resources/subscriptions/client/Client.ts">listEntries</a>({ ...params }) -> FastSpring.SubscriptionEntriesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns an array of order objects associated with the given `subscription_id`.

Each order object provides detailed information about transactions related to the subscription, including:
- **Original Order**: The initial purchase associated with the subscription.
- **Rebills**: Recurring transactions for subscription renewals.
- **Prorations and Edits**: Transactions related to prorated adjustments or subscription changes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.listEntries({
    subscription_id: "1abc2DE_FGhIjKLm3NoPQR"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.ListEntriesSubscriptionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="/src/api/resources/subscriptions/client/Client.ts">rebill</a>({ ...params }) -> FastSpring.ChargeSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Charges a customer for their [managed subscription](https://developer.fastspring.com/docs/managed-subscriptions-and-usage-based-billing).

This API processes charges immediately and sends notifications to the customer. It is used for managed subscriptions that rely on seller actions for charges, reminders, and deactivation, with no internal subscription date tracking.

For large rebill volumes (e.g., January 1st annual renewals), we recommend to divide workloads into batches and call the endpoint sequentially, waiting for each batch to complete.Partial failures in a batch are detailed in the response for each subscription.

**Note:** Routine payment failures (e.g., insufficient funds, soft decline) are now returned with a `200` status instead of `400`. The per-subscription `result` field indicates whether that subscription succeeded or failed; see the `error` object for failure details. `400` is now reserved for requests that were rejected outright — a hard decline blocking retry until the payment method is updated, or a subscription that has exceeded its max retry limit.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.rebill({
    subscriptions: [{
            subscription: "subscription-id"
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.ChargeSubscriptionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="/src/api/resources/subscriptions/client/Client.ts">pause</a>({ ...params }) -> FastSpring.PauseSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Pauses a subscription with the given `subscription_id`.

The subscription pauses on the next billing cycle date and transitions to a "paused" status instead of charging the customer.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.pause({
    subscription_id: "1abc2DE_FGhIjKLm3NoPQR",
    pausePeriodCount: 2
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.PauseSubscriptionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="/src/api/resources/subscriptions/client/Client.ts">resume</a>({ ...params }) -> FastSpring.ResumeSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resumes a subscription that has been scheduled for a pause.

If you cancel an upcoming pause, FastSpring will immediately charge the customer and start a new billing cycle.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.resume({
    subscription_id: "1abc2DE_FGhIjKLm3NoPQR"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.ResumeSubscriptionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="/src/api/resources/subscriptions/client/Client.ts">convert</a>({ ...params }) -> FastSpring.ConvertExpiredTrialWithoutPaymentMethodResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a session that allows a buyer to reactivate a trial subscription and convert it to a paid subscription.

**Preconditions:**

- The subscription is a trial without any payment method added.
- The subscription was deactivated because the trial period ended without a payment method being added.
- The subscription conversion period is still active.
- Conversion is enabled for the subscription.
- The reactivation request is made within the allowed conversion period: Deactivation date + conversion days <= API call date.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.convert({
    subscription_id: "1abc2DE_FGhIjKLm3NoPQR"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.ConvertSubscriptionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="/src/api/resources/subscriptions/client/Client.ts">listHistory</a>({ ...params }) -> FastSpring.SubscriptionHistoryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns an array of subscription plan change history entries, detailing what changed, when the change occurred, and how it was modified.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.listHistory({
    subscription_id: "1abc2DE_FGhIjKLm3NoPQR"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.ListHistorySubscriptionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SubscriptionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Webhooks
<details><summary><code>client.webhooks.<a href="/src/api/resources/webhooks/client/Client.ts">updateKeySecret</a>({ ...params }) -> FastSpring.UpdateKeySecretWebhooksResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the HMAC secret for a webhook endpoint.


The HMAC secret is a key used to create an encrypted hash of the webhook payload, ensuring the integrity and authenticity of messages sent to your webhook URL.


Ensure your server can decrypt messages with the new HMAC key before
updating. Discard the old HMAC secret after the update is completed.


Visit our [Message Security](https://developer.fastspring.com/reference/message-security) section for more details on how to use this HMAC secret.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.webhooks.updateKeySecret({
    url: "https://example.com/webhook-endpoint",
    hmacSecret: "newHmacSecret123456789"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.UpdateKeySecretWebhooksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `WebhooksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Coupons Codes
<details><summary><code>client.coupons.codes.<a href="/src/api/resources/coupons/resources/codes/client/Client.ts">list</a>({ ...params }) -> FastSpring.CouponCodesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all codes associated with a coupon.

**Note:** Use this endpoint to retrieve the full list of codes for
coupons with more than 1,000 codes. The `GET /coupons/{coupon_id}`
endpoint returns a maximum of 1,000 codes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.coupons.codes.list({
    coupon_id: "summer-sale-2026"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.coupons.ListCodesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CodesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.coupons.codes.<a href="/src/api/resources/coupons/resources/codes/client/Client.ts">delete</a>({ ...params }) -> FastSpring.DeleteCodesSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes all codes for a coupon.

**Warning:** After this operation, the coupon will have no active
codes and cannot be applied at checkout until new codes are added
via `POST /coupons/{coupon_id}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.coupons.codes.delete({
    coupon_id: "summer-sale-2026"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.coupons.DeleteCodesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CodesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Data V1
<details><summary><code>client.data.v1.<a href="/src/api/resources/data/resources/v1/client/Client.ts">generateSubscriptionReport</a>({ ...params }) -> FastSpring.GenerateSubscriptionReportV1Response</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generates a subscription report.

You can apply filters on date range, country name, product name, and product path. For each filtered variable, you can define the columns you want to include in your report and how to group results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.data.v1.generateSubscriptionReport({
    filter: {
        startDate: "2026-10-01",
        endDate: "2026-10-31"
    },
    reportColumns: ["product_path", "subscribers", "mrr"],
    groupBy: ["product_path"],
    pageCount: 10,
    pageNumber: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.data.GenerateSubscriptionReportRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `V1Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.data.v1.<a href="/src/api/resources/data/resources/v1/client/Client.ts">generateRevenueReport</a>({ ...params }) -> FastSpring.GenerateRevenueReportV1Response</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generates a revenue report.

You can apply filters on date range, country name, product name, and product path. For each filtered variable, you can define the columns you want to include in your report and how to group results.  
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.data.v1.generateRevenueReport({
    filter: {
        startDate: "2026-10-01",
        endDate: "2026-10-31"
    },
    reportColumns: ["Product_Path", "Income_in_USD"],
    groupBy: ["Product_Path"],
    pageCount: 10,
    pageNumber: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.data.GenerateRevenueReportRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `V1Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Data V1 Jobs
<details><summary><code>client.data.v1.jobs.<a href="/src/api/resources/data/resources/v1/resources/jobs/client/Client.ts">list</a>() -> FastSpring.GetJobsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of all jobs and their status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.data.v1.jobs.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `JobsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.data.v1.jobs.<a href="/src/api/resources/data/resources/v1/resources/jobs/client/Client.ts">retrieve</a>({ ...params }) -> FastSpring.GetJobIdResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the details of an existing job with the given `job_id`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.data.v1.jobs.retrieve({
    job_id: "JOBABCDEFGHIJKLMNOPQRS1TUVWX"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.data.v1.RetrieveJobsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `JobsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Data V1 Util
<details><summary><code>client.data.v1.util.<a href="/src/api/resources/data/resources/v1/resources/util/client/Client.ts">resetCache</a>() -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resets the cache for data service endpoints.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.data.v1.util.resetCache();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `UtilClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Data V1 Downloads
<details><summary><code>client.data.v1.downloads.<a href="/src/api/resources/data/resources/v1/resources/downloads/client/Client.ts">retrieve</a>({ ...params }) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Downloads a report with the given `job_id`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.data.v1.downloads.retrieve({
    job_id: "job_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.data.v1.RetrieveDownloadsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DownloadsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Products Offers
<details><summary><code>client.products.offers.<a href="/src/api/resources/products/resources/offers/client/Client.ts">retrieve</a>({ ...params }) -> FastSpring.GetAllOffersforProductByOfferTypeSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves product offers based on a specific `product_path` and offer type.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.products.offers.retrieve({
    product_path: "basic-laptop"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.products.RetrieveOffersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OffersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.offers.<a href="/src/api/resources/products/resources/offers/client/Client.ts">createOrUpdate</a>({ ...params }) -> FastSpring.ProductOffersResponses</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates product offers or updates existing product offers.

You can configure product offers to enhance the customer shopping experience by suggesting complementary or alternative products.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.products.offers.createOrUpdate({
    product_path: "premium-laptop",
    products: [{
            product: "premium-keyboard",
            offers: [{
                    type: "cross-sell",
                    display: {
                        en: "Discover our complementary products to maximize your results."
                    },
                    items: ["wireless-mouse", "keyboard-cover"]
                }, {
                    type: "addon",
                    display: {
                        en: "Enhance your experience with additional features."
                    },
                    items: ["extra-storage"]
                }, {
                    type: "upsell",
                    display: {
                        en: "Upgrade to the premium version for more features."
                    },
                    items: ["premium-laptop"]
                }, {
                    type: "downsell",
                    display: {
                        en: "Switch to a more affordable version of the product."
                    },
                    items: ["basic-laptop"]
                }]
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.products.CreateorupdateProductOffersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OffersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Products Price
<details><summary><code>client.products.price.<a href="/src/api/resources/products/resources/price/client/Client.ts">list</a>({ ...params }) -> FastSpring.GetAllProductPriceSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all prices for all products, including product discount details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.products.price.list({
    country: "US",
    currency: "USD"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.products.ListPriceRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PriceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.price.<a href="/src/api/resources/products/resources/price/client/Client.ts">retrieve</a>({ ...params }) -> FastSpring.GetProductPriceSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves prices for a specific product with the given `product_path`, including product discount details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.products.price.retrieve({
    product_path: "basic-laptop",
    country: "US",
    currency: "USD"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.products.RetrievePriceRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PriceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Subscriptions Coterm
<details><summary><code>client.subscriptions.coterm.<a href="/src/api/resources/subscriptions/resources/coterm/client/Client.ts">create</a>({ ...params }) -> FastSpring.CoTermCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new co-term group for eligible subscriptions under the same account.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.coterm.create({
    accountId: "Mn7Op8Qr9St0Uv1Wx2Yz3A",
    coTermGroup: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.subscriptions.CreateCoTermGroupRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CotermClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.coterm.<a href="/src/api/resources/subscriptions/resources/coterm/client/Client.ts">retrieve</a>({ ...params }) -> FastSpring.CoTermDetailResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves details for a specific co-term group using its ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.coterm.retrieve({
    cotermGroupId: "X_yZ1a2Bc3De4Fg5Hi6JkL"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.subscriptions.RetrieveCotermRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CotermClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.coterm.<a href="/src/api/resources/subscriptions/resources/coterm/client/Client.ts">update</a>({ ...params }) -> FastSpring.CoTermUpdateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Add or remove subscriptions from an existing co-term group.

Use the `action` parameter to specify "ADD" or "REMOVE".
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.coterm.update({
    cotermGroupId: "X_yZ1a2Bc3De4Fg5Hi6JkL",
    action: "ADD",
    subscriptions: ["Fg2Hi3Jk4Lm5No6Pq7Rs8T"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.subscriptions.UpdateCoTermGroupRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CotermClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.coterm.<a href="/src/api/resources/subscriptions/resources/coterm/client/Client.ts">delete</a>({ ...params }) -> FastSpring.CoTermDeleteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Dissolves the co-term group. 

Subscriptions are ungrouped and their status is set to "Opted Out". This does not cancel the subscriptions, only the grouping.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.coterm.delete({
    cotermGroupId: "X_yZ1a2Bc3De4Fg5Hi6JkL"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.subscriptions.DeleteCotermRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CotermClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.coterm.<a href="/src/api/resources/subscriptions/resources/coterm/client/Client.ts">estimate</a>({ ...params }) -> FastSpring.CoTermEstimateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Calculates proration, tax, and next charge amounts for a co-term group without executing the changes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.coterm.estimate({
    cotermGroupId: "X_yZ1a2Bc3De4Fg5Hi6JkL"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.subscriptions.EstimateCotermRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CotermClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.coterm.<a href="/src/api/resources/subscriptions/resources/coterm/client/Client.ts">execute</a>({ ...params }) -> FastSpring.CoTermExecutionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Finalizes the co-term group and applies billing changes.

This operation generates an Order ID and returns the new aligned billing period dates for the group.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.coterm.execute({
    cotermGroupId: "X_yZ1a2Bc3De4Fg5Hi6JkL"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.subscriptions.ExecuteCotermRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CotermClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Subscriptions ProformaInvoice
<details><summary><code>client.subscriptions.proformaInvoice.<a href="/src/api/resources/subscriptions/resources/proformaInvoice/client/Client.ts">create</a>({ ...params }) -> FastSpring.ProformaCreateInvoiceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new proforma invoice that reflects changes you want to make to a subscription.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.proformaInvoice.create({
    subscription: "1abc2DE_FGhIjKLm3NoPQR",
    product: "subscription1monthly",
    prorate: false,
    quantity: 2
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.subscriptions.CreateProformaInvoiceRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProformaInvoiceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.proformaInvoice.<a href="/src/api/resources/subscriptions/resources/proformaInvoice/client/Client.ts">retrieve</a>({ ...params }) -> FastSpring.ProformaInvoiceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a proforma invoice for the given `subscription_id`.

The invoice FastSpring returns provides an estimate of charges for the upcoming billing period, without taking into account any proposed changes to the plan.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.proformaInvoice.retrieve({
    subscription_id: "1abc2DE_FGhIjKLm3NoPQR"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.subscriptions.RetrieveProformaInvoiceRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ProformaInvoiceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Subscriptions CancelSurvey
<details><summary><code>client.subscriptions.cancelSurvey.<a href="/src/api/resources/subscriptions/resources/cancelSurvey/client/Client.ts">retrieve</a>({ ...params }) -> FastSpring.RetrieveCancelSurveyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the cancel survey state for a specific `subscriptionId`.
- If the subscription is **active**, returns the full list of cancel reasons for display.

- If the subscription is **already canceled**, returns the selected reason, feedback, and language used during cancellation.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.cancelSurvey.retrieve({
    subscriptionId: "1abc2DE_FGhIjKLm3NoPQR"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.subscriptions.RetrieveCancelSurveyRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CancelSurveyClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Subscriptions CancelSurvey Response
<details><summary><code>client.subscriptions.cancelSurvey.response.<a href="/src/api/resources/subscriptions/resources/cancelSurvey/resources/response/client/Client.ts">create</a>({ ...params }) -> FastSpring.CreateResponseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates or updates a cancel survey for a subscription.

Either `reasonId` or `reasonName` can be provided, but `reasonId` takes precedence. 
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.cancelSurvey.response.create({
    subscription: "aBCDE12fGH3iJkL4mNOpqr",
    cancelSurvey: {
        reasonId: "1"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.subscriptions.cancelSurvey.CreateResponseRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ResponseClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.cancelSurvey.response.<a href="/src/api/resources/subscriptions/resources/cancelSurvey/resources/response/client/Client.ts">query</a>({ ...params }) -> FastSpring.QueryResponseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of cancel survey responses submitted within a specific date range.

Results can be filtered by `startDate`, `endDate`, and optionally by `productPath`.

Supports sorting by `creationTime` or `reasonId`, in ascending or descending order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.subscriptions.cancelSurvey.response.query({
    startDate: "2025-01-01T00:00:00Z",
    endDate: "2026-01-31T23:59:59Z",
    pagination: {
        limit: 30,
        offset: 0
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FastSpring.subscriptions.cancelSurvey.QueryResponseRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ResponseClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

