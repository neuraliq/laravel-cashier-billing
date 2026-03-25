# Stripe Webhook Handling

## Webhook Route Setup

```php
// routes/web.php — must be excluded from CSRF
Route::post('/stripe/webhook', [WebhookController::class, 'handleWebhook']);

// app/Http/Middleware/VerifyCsrfToken.php
protected $except = ['/stripe/webhook'];
```

## Custom Webhook Listener

```php
namespace App\Listeners;

use Laravel\Cashier\Events\WebhookReceived;
use Laravel\Cashier\Events\WebhookHandled;

class StripeEventListener
{
    public function handle(WebhookReceived $event): void
    {
        $payload = $event->payload;

        match ($payload['type'] ?? null) {
            'invoice.payment_failed' => $this->handlePaymentFailed($payload),
            'invoice.payment_succeeded' => $this->handlePaymentSucceeded($payload),
            'customer.subscription.deleted' => $this->handleSubscriptionDeleted($payload),
            'customer.subscription.updated' => $this->handleSubscriptionUpdated($payload),
            'charge.refunded' => $this->handleRefund($payload),
            default => null,
        };
    }

    private function handlePaymentFailed(array $payload): void
    {
        $customerId = $payload['data']['object']['customer'];
        $user = User::where('stripe_id', $customerId)->first();

        if ($user) {
            $user->notify(new PaymentFailedNotification(
                amount: $payload['data']['object']['amount_due'] / 100,
                invoiceUrl: $payload['data']['object']['hosted_invoice_url'] ?? null,
            ));
        }
    }

    private function handleSubscriptionDeleted(array $payload): void
    {
        $customerId = $payload['data']['object']['customer'];
        $user = User::where('stripe_id', $customerId)->first();

        if ($user) {
            $user->update(['plan' => 'free']);
            $user->notify(new SubscriptionCancelledNotification());
        }
    }
}
```

## Register Listener

```php
// app/Providers/EventServiceProvider.php
protected $listen = [
    WebhookReceived::class => [
        StripeEventListener::class,
    ],
];
```

## Testing Webhooks Locally

```bash
# Install Stripe CLI
brew install stripe/stripe-cli/stripe

# Login
stripe login

# Forward webhooks to local
stripe listen --forward-to localhost:8000/stripe/webhook

# Trigger specific events
stripe trigger invoice.payment_failed
stripe trigger customer.subscription.deleted
```

## Webhook Verification

Cashier automatically verifies webhook signatures using `STRIPE_WEBHOOK_SECRET`. Always set this in production:

```env
STRIPE_WEBHOOK_SECRET=whsec_...
```

Generate via Stripe Dashboard > Developers > Webhooks > Add endpoint.
