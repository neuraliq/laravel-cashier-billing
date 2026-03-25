# Metered & Usage-Based Billing

## Metered Subscriptions

```php
// Subscribe without immediate charge — billed at end of period
$user->newSubscription('default', 'price_metered_api_calls')
    ->meteredPrice('price_metered_api_calls')
    ->create($paymentMethodId);
```

## Reporting Usage

```php
// Report usage for current billing period
$user->subscription('default')->reportUsage(quantity: 150);

// Report with timestamp
$user->subscription('default')->reportUsage(
    quantity: 50,
    timestamp: now()->subHour(),
);

// Report for specific metered price (multi-meter)
$user->subscription('default')->reportUsageFor(
    'price_metered_api_calls',
    quantity: 100,
);
```

## Usage Tracking Middleware

```php
namespace App\Http\Middleware;

class TrackApiUsage
{
    public function handle(Request $request, Closure $next)
    {
        $response = $next($request);

        if ($request->user()?->subscribed('default')) {
            $request->user()->subscription('default')->reportUsage();
        }

        return $response;
    }
}
```

## One-Time Charges

```php
// Simple charge
$user->charge(1500, $paymentMethodId); // $15.00

// Charge with invoice (generates downloadable receipt)
$user->invoicePrice('price_one_time_setup', 1, [
    'description' => 'Setup fee',
]);

// Tab (accumulate charges, invoice later)
$user->tab('Setup Fee', 1500);
$user->tab('Premium Support', 5000);
$user->invoice(); // Sends combined invoice
```

## Checking Usage

```php
$usage = $user->subscription('default')->usageRecords();

// Current period usage
$currentUsage = $user->subscription('default')
    ->usageRecordsFor('price_metered_api_calls');
```
