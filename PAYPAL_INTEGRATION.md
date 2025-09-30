# PayPal Integration for Laravel 12 — Step-by-Step (stable, sandbox → live)

Below is a **ready-to-paste** step-by-step guide you can put into your GitHub repo README.
It uses the **PayPal Orders API** via **Guzzle** (HTTP calls). This approach is stable, easy to test in sandbox, and avoids SDK deprecation / namespace issues. At the end I also add a short appendix showing how to use the `paypal/paypal-server-sdk` if you prefer the SDK.

---

# PayPal integration (Laravel 12) — quick guide

## Overview

This guide shows how to:

1. Create a PayPal order (server-side).
2. Redirect buyer to PayPal sandbox approval page.
3. Capture the order after buyer approval.
4. Handle success / cancel callbacks and store basic transaction info.

We use Guzzle to call PayPal REST endpoints:

* `POST /v1/oauth2/token` — get access token
* `POST /v2/checkout/orders` — create order
* `POST /v2/checkout/orders/{orderId}/capture` — capture order

---

## 1 — Prerequisites

* Laravel 12 app
* PHP 8.x, cURL extension
* Composer
* `guzzlehttp/guzzle` (installed below)
* PayPal Developer sandbox account (create buyer + business sandbox accounts)

---

## 2 — Install packages

```bash
composer require guzzlehttp/guzzle
```

(You do **not** need PayPal SDK to follow this guide — Guzzle + PayPal REST API is reliable.)

---

## 3 — Create PayPal sandbox app & credentials

1. Go to [https://developer.paypal.com](https://developer.paypal.com) → *Dashboard → My Apps & Credentials*.
2. Under **Sandbox** create an **App**.
3. Copy **Client ID** and **Secret**.

Add to `.env`:

```env
PAYPAL_CLIENT_ID=your_sandbox_client_id
PAYPAL_CLIENT_SECRET=your_sandbox_client_secret
PAYPAL_MODE=sandbox      # or 'live' when ready
PAYPAL_API=https://api-m.sandbox.paypal.com   # for sandbox
# For live use: https://api-m.paypal.com
```

---

## 4 — Create a PayPal service (Guzzle-based)

Create `app/Services/PayPalService.php` and paste:

```php
<?php

namespace App\Services;

use GuzzleHttp\Client;
use Illuminate\Support\Facades\Log;

class PayPalService
{
    protected Client $http;
    protected string $apiBase;
    protected string $clientId;
    protected string $clientSecret;

    public function __construct()
    {
        $this->apiBase = config('services.paypal.api', env('PAYPAL_API', 'https://api-m.sandbox.paypal.com'));
        $this->clientId = config('services.paypal.client_id', env('PAYPAL_CLIENT_ID'));
        $this->clientSecret = config('services.paypal.client_secret', env('PAYPAL_CLIENT_SECRET'));

        $this->http = new Client([
            'base_uri' => $this->apiBase,
            'timeout'  => 15,
        ]);
    }

    /** Get OAuth access token (client_credentials) */
    public function getAccessToken(): ?string
    {
        try {
            $response = $this->http->post('/v1/oauth2/token', [
                'auth' => [$this->clientId, $this->clientSecret],
                'form_params' => [
                    'grant_type' => 'client_credentials',
                ],
            ]);

            $body = json_decode((string) $response->getBody(), true);
            return $body['access_token'] ?? null;
        } catch (\Throwable $e) {
            Log::error('PayPal getAccessToken error: ' . $e->getMessage());
            return null;
        }
    }

    /**
     * Create an order
     * @param float|string $amount
     * @param string $currency
     * @param string $returnUrl
     * @param string $cancelUrl
     * @return array|null
     */
    public function createOrder($amount, $currency, string $returnUrl, string $cancelUrl): ?array
    {
        $token = $this->getAccessToken();
        if (!$token) {
            Log::error('PayPal createOrder: no access token');
            return null;
        }

        try {
            $response = $this->http->post('/v2/checkout/orders', [
                'headers' => [
                    'Authorization' => "Bearer {$token}",
                    'Content-Type'  => 'application/json'
                ],
                'json' => [
                    'intent' => 'CAPTURE',
                    'purchase_units' => [
                        [
                            'amount' => [
                                'currency_code' => $currency,
                                'value' => number_format($amount, 2, '.', ''),
                            ],
                        ],
                    ],
                    'application_context' => [
                        'return_url' => $returnUrl,
                        'cancel_url' => $cancelUrl,
                    ],
                ],
            ]);

            return json_decode((string) $response->getBody(), true);
        } catch (\Throwable $e) {
            Log::error('PayPal createOrder error: ' . $e->getMessage());
            return null;
        }
    }

    /**
     * Capture an order
     * @param string $orderId
     * @return array|null
     */
    public function captureOrder(string $orderId): ?array
    {
        $token = $this->getAccessToken();
        if (!$token) {
            Log::error('PayPal captureOrder: no access token');
            return null;
        }

        try {
            $response = $this->http->post("/v2/checkout/orders/{$orderId}/capture", [
                'headers' => [
                    'Authorization' => "Bearer {$token}",
                    'Content-Type'  => 'application/json'
                ],
            ]);

            return json_decode((string) $response->getBody(), true);
        } catch (\Throwable $e) {
            Log::error('PayPal captureOrder error: ' . $e->getMessage());
            return null;
        }
    }
}
```

---

## 5 — Add config entry

In `config/services.php` add:

```php
'paypal' => [
    'client_id' => env('PAYPAL_CLIENT_ID'),
    'client_secret' => env('PAYPAL_CLIENT_SECRET'),
    'api' => env('PAYPAL_API', 'https://api-m.sandbox.paypal.com'),
],
```

---

## 6 — Create routes

Add to `routes/web.php`:

```php
use App\Http\Controllers\PaymentController;

Route::post('/payment/{method}', [PaymentController::class, 'process'])->name('payment.process');
Route::get('/paypal/success', [PaymentController::class, 'paypalSuccess'])->name('paypal.success');
Route::get('/paypal/cancel', [PaymentController::class, 'paypalCancel'])->name('paypal.cancel');
```

(You likely already have these; confirm with `php artisan route:list`.)

---

## 7 — PaymentController (server-side flow)

Create or update `app/Http/Controllers/PaymentController.php`:

```php
<?php

namespace App\Http\Controllers;

use App\Services\PayPalService;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Log;

class PaymentController extends Controller
{
    public function process(Request $request, $method, PayPalService $paypal)
    {
        switch (strtolower($method)) {
            case 'paypal':
                return $this->handlePaypal($request, $paypal);

            // mpesa / cash handlers here...
            case 'cash':
                session()->forget('cart');
                return redirect()->route('checkout')->with('success', 'Order placed with Cash on Delivery.');

            default:
                return redirect()->back()->with('error', 'Invalid payment method.');
        }
    }

    private function handlePaypal(Request $request, PayPalService $paypal)
    {
        $cart = session('cart', []);
        $total = array_sum(array_map(fn($item) => $item['price'] * $item['quantity'], $cart));

        if ($total <= 0) {
            return redirect()->route('cart.index')->with('error', 'Your cart is empty.');
        }

        $order = $paypal->createOrder($total, 'USD', route('paypal.success'), route('paypal.cancel'));

        if (!$order || !isset($order['links'])) {
            return redirect()->route('cart.index')->with('error', 'Unable to initiate PayPal checkout.');
        }

        // find approval URL
        foreach ($order['links'] as $link) {
            if ($link['rel'] === 'approve') {
                return redirect()->away($link['href']);
            }
        }

        return redirect()->route('cart.index')->with('error', 'Approval link not found in PayPal response.');
    }

    public function paypalSuccess(Request $request, PayPalService $paypal)
    {
        // PayPal returns ?token=ORDERID
        $orderId = $request->query('token');

        if (!$orderId) {
            return redirect()->route('cart.index')->with('error', 'Missing PayPal order id.');
        }

        $capture = $paypal->captureOrder($orderId);

        if ($capture && isset($capture['status']) && in_array($capture['status'], ['COMPLETED', 'COMPLETED_WITH_SYNC_STATUS'])) {
            // store transaction record if you want...
            session()->forget('cart');
            Log::info('PayPal capture result', $capture);
            return redirect()->route('checkout')->with('success', 'PayPal payment completed. Thank you!');
        }

        Log::error('PayPal capture failed', (array) $capture);
        return redirect()->route('cart.index')->with('error', 'Payment not completed.');
    }

    public function paypalCancel()
    {
        return redirect()->route('cart.index')->with('error', 'You cancelled the PayPal payment.');
    }
}
```

> Note: The `PayPalService` is injected by Laravel because it's instantiable. If you added constructor dependencies, bind them via service container or type-hint directly like above.

---

## 8 — Blade button (checkout page)

Example button that posts to the route:

```blade
<form method="POST" action="{{ route('payment.process', ['method' => 'paypal']) }}">
    @csrf
    <button type="submit"
        class="w-full px-6 py-3 bg-blue-600 text-white rounded-lg hover:bg-blue-700">
        Pay with PayPal
    </button>
</form>
```

(You already used this — make sure you pass `'method' => 'paypal'`.)

---

## 9 — Test the flow (sandbox)

1. Ensure `.env` has sandbox client id / secret and `PAYPAL_API` points to `https://api-m.sandbox.paypal.com`.
2. Add an item to cart and go to checkout.
3. Click **Pay with PayPal**.
4. You should be redirected to PayPal sandbox approval page.
5. Login with the **sandbox buyer account** (not your normal PayPal).
6. Approve payment → PayPal redirects back to `paypal.success?token=...`.
7. Your app should call capture and show success message and clear cart.

If you don't get redirected, check `storage/logs/laravel.log` for errors.

---

## 10 — Troubleshooting checklist

* Check `storage/logs/laravel.log` for `PayPal createOrder/captureOrder` messages.
* Confirm `.env` values exactly match sandbox app credentials.
* Use `USD` in sandbox for stable tests. (Some currencies are restricted.)
* If PayPal returns 401/`invalid_client`, your client ID/secret are wrong or you used live credentials for sandbox.
* If PayPal approval page never appears, confirm `order['links']` contains an `approve` link.
* If redirect fails in local dev — PayPal will still redirect to `http://localhost/...` (works in many cases); if you see any CORS/network blocking, try using a public tunnel (ngrok) for testing.

---

## 11 — (Optional) Store transaction record

Create migration for `paypal_transactions` to log `order_id`, `status`, `raw_response` so you can reconcile later.

```bash
php artisan make:migration create_paypal_transactions_table --create=paypal_transactions
```

Migration example:

```php
Schema::create('paypal_transactions', function (Blueprint $table) {
    $table->id();
    $table->string('order_id')->unique();
    $table->string('status')->nullable();
    $table->json('raw_response')->nullable();
    $table->timestamps();
});
```

In `paypalSuccess()` you can save:

```php
\App\Models\PaypalTransaction::create([
    'order_id' => $orderId,
    'status' => $capture['status'] ?? 'UNKNOWN',
    'raw_response' => json_encode($capture),
]);
```

---

## 12 — Going live

* Replace `.env` with live credentials:

  ```env
  PAYPAL_API=https://api-m.paypal.com
  PAYPAL_CLIENT_ID=live_client_id
  PAYPAL_CLIENT_SECRET=live_secret
  ```
* Test thoroughly with small amounts.
* Use secure, HTTPS URLs in production.
* Implement webhook verification for asynchronous events (optional but recommended).

---

## Appendix A — If you prefer the official PayPal Server SDK

PayPal has a server SDK, but it has different initialization (client builder). If you want to use it instead of raw HTTP:

```bash
composer require paypal/paypal-server-sdk
```

Usage is more verbose — it uses the SDK client builder and controller classes. See:

* [https://github.com/paypal/PayPal-PHP-Server-SDK](https://github.com/paypal/PayPal-PHP-Server-SDK)
* [https://developer.paypal.com/serversdk/php/getting-started/how-to-get-started/](https://developer.paypal.com/serversdk/php/getting-started/how-to-get-started/)

> Note: SDK versions and namespaces change less often than examples on the web — always check the package README and the PayPal developer docs for the exact class names and initialization.

---

## Appendix B — Example README snippet you can include in your GitHub repo

```md
# PayPal (Orders API) integration — Laravel 12

This repo includes a PayPal integration using Guzzle and the PayPal Orders API.
- Create order → redirect user to PayPal
- Capture order after approval
- Sandbox-ready (.env credentials required)

See `app/Services/PayPalService.php` and `app/Http/Controllers/PaymentController.php` for implementation.
```

---


