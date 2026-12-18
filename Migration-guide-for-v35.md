# Migration guide for v35

This version of the SDK uses API version `2026-12-16.endive`. If the format of this API version looks new to you, see our new [API release process](https://stripe.com/blog/introducing-stripes-new-api-release-process).

Please review our API changelog for [`2026-12-16.endive`](https://docs.stripe.com/changelog#2026-12-16.endive) to understand all the breaking changes to the Stripe API, the reasons behind them and potential alternatives.

The Java SDK specific [changelog for v35](https://github.com/stripe/stripe-java/blob/master/CHANGELOG.md#35-0-0) lists the exact Java classes, fields, removals, and generated type changes.

## Instance methods reuse the API key, account, and context of the original request

This affects code that retrieves or creates a resource with per-request `RequestOptions` and then calls an instance method on it, such as `customer.delete()` or `customer.update(params)`.

Before v35, an instance method called without options used the client's default API key, Stripe account, and Stripe context. To keep the API key, Stripe account, and Stripe context from the original call, you had to pass the same options again. As of v35, a resource keeps the API key, Stripe account, and Stripe context of the request that returned it, and its instance methods use them.

```java
RequestOptions accountOptions = RequestOptions.builder()
    .setApiKey(connectedAccountApiKey)
    .setStripeAccount(connectedAccountId)
    .build();
Customer customer = client.v1().customers().retrieve(customerId, accountOptions);

// Before: this deleted with the client's API key, so you had to write customer.delete(accountOptions)
// After: this deletes with the API key and Stripe account from the retrieve call
customer.delete();
```

If you passed options to an instance method only to repeat the original API key or Stripe account, you can remove them. Also check for the opposite case. If your code relies on an instance method using the client's defaults after a call with per-request options, that method now uses the per-request values instead.

Options you pass to an instance method override the retained values. Resources don't retain other request options, such as the idempotency key and base URL. These apply only to the call you pass them to. To use a different client's configuration, call the service method on that client instead of the instance method.

## Model getters no longer expose SDK request state

This affects code that reads request state from a returned model and code that serializes models with Jackson or Gson. As of v35, Jackson output omits SDK request state. Gson output still includes a v1 collection's filters and search query, but not its request options or credentials.

### v1 collections

If you call `getRequestOptions()` or `getRequestParams()` on a returned v1 list or search result, replace the calls with `paginationRequestOptions()` and `paginationRequestParams()`:

```java
// Before
RequestOptions options = customers.getRequestOptions();
Map<String, Object> params = customers.getRequestParams();

// After
RequestOptions options = customers.paginationRequestOptions();
Map<String, Object> params = customers.paginationRequestParams();
```

### v2 collections

`getRequestOptions()` is removed from `v2.StripeCollection`, and `getRequestParams()` is removed from `v2.StripeSearchResult`. There's no replacement. Keep your own references to the options and parameters you pass to the list or search call, or use `autoPagingIterable()` to iterate through the pages.

### EphemeralKey

To read the original response JSON from an `EphemeralKey`, replace `getRawJson()` with `rawJson()`:

```java
// Before
String json = ephemeralKey.getRawJson();

// After
String json = ephemeralKey.rawJson();
```

### Event

v35 removes `getResponseGetter()` from `Event.Data` and `v2.core.Event` because it exposed SDK internals. There's no replacement.
