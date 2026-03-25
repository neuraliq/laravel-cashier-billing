---
name: laravel-cashier-billing
description: "Laravel Cashier for Stripe/Paddle subscription billing — plans, trials, invoices, payment methods, webhooks, and customer portal. Use when implementing subscriptions, one-time charges, metered billing, free trials, payment method management, invoice generation, webhook handling, or integrating Stripe/Paddle checkout. Triggers on tasks involving Cashier setup, subscription CRUD, plan changes, proration, grace periods, coupon codes, or any SaaS billing. Use PROACTIVELY whenever subscriptions, payments, Stripe, Paddle, billing, or SaaS pricing is mentioned."
compatible_agents:
  - Claude Code
  - Cursor
  - Windsurf
  - Copilot
tags:
  - laravel
  - cashier
  - stripe
  - paddle
  - billing
  - subscriptions
  - payments
  - saas
  - php
---

# Laravel Cashier (Stripe)

Manage subscriptions, invoices, and payments with Stripe through Cashier's expressive API.

## Setup

```bash
composer require laravel/cashier
php artisan vendor:publish --tag="cashier-migrations"
php artisan migrate
```

```env
STRIPE_KEY=pk_test_...
STRIPE_SECRET=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

```php
use Laravel\Cashier\Billable;

class User extends Authenticatable
{
    use Billable;
}
```

## Subscriptions

### Checkout Flow

```php
Route::get('/subscribe/{plan}', function (string $plan) {
    $priceId = match ($plan) {
        'basic' => 'price_basic_monthly',
        'pro' => 'price_pro_monthly',
        'enterprise' => 'price_enterprise_monthly',
    };

    return auth()->user()
        ->newSubscription('default', $priceId)
        ->trialDays(14)
        ->allowPromotionCodes()
        ->checkout([
            'success_url' => route('dashboard') . '?checkout=success',
            'cancel_url' => route('pricing'),
        ]);
})->middleware('auth');
```

### Managing Subscriptions

```php
$user = auth()->user();

// Check status
$user->subscribed('default');
$user->subscribedToPrice('price_pro');
$user->subscription('default')->onTrial();
$user->subscription('default')->canceled();
$user->subscription('default')->onGracePeriod();

// Change plan
$user->subscription('default')->swap('price_pro_monthly');

// Cancel
$user->subscription('default')->cancel();        // End of period
$user->subscription('default')->cancelNow();      // Immediate

// Resume during grace period
$user->subscription('default')->resume();

// Per-seat billing
$user->subscription('default')->updateQuantity(10);
$user->subscription('default')->incrementQuantity(5);
```

## Webhooks

```php
// routes/web.php (excluded from CSRF)
Route::post('/stripe/webhook', [\Laravel\Cashier\Http\Controllers\WebhookController::class, 'handleWebhook']);

// Custom webhook handler
namespace App\Listeners;

use Laravel\Cashier\Events\WebhookReceived;

class StripeEventListener
{
    public function handle(WebhookReceived $event): void
    {
        match ($event->payload['type'] ?? null) {
            'invoice.payment_failed' => $this->handlePaymentFailed($event->payload),
            'customer.subscription.deleted' => $this->handleCancellation($event->payload),
            default => null,
        };
    }
}
```

## Customer Portal & Invoices

```php
// Redirect to Stripe billing portal
Route::get('/billing', fn () =>
    auth()->user()->redirectToBillingPortal(route('dashboard'))
)->middleware('auth');

// List invoices
$invoices = $user->invoices();
$invoices = $user->invoicesIncludingPending();

// Download invoice PDF
Route::get('/invoice/{id}', function (string $id) {
    return auth()->user()->downloadInvoice($id, [
        'vendor' => 'Your Company',
        'product' => 'Pro Subscription',
    ]);
});
```

## Key Rules

1. Always use Stripe Checkout for new subscriptions — PCI compliant, less code, better UX
2. Always configure webhook endpoint — subscription state changes happen asynchronously
3. Always use `trialDays()` or `trialUntil()` — never manually track trials
4. Always use the Customer Portal for self-service billing — Stripe hosts it, you redirect
5. Always exclude webhook route from CSRF — add to `$except` in `VerifyCsrfToken`
6. Always use `subscribed()` middleware checks — never query Stripe API on every request
7. Use `onGracePeriod()` to maintain access after cancellation until period ends
8. Always use price IDs from Stripe Dashboard — never hardcode amounts in code
9. Always listen for `invoice.payment_failed` webhook — handle dunning and user communication
10. Test with Stripe CLI — `stripe listen --forward-to localhost:8000/stripe/webhook`
