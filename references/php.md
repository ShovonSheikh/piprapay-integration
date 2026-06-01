# PipraPay — PHP Integration

## Shared Helper: piprapay.php

```php
<?php
define('PIPRAPAY_BASE_URL', 'https://sandbox.piprapay.com/api');
define('PIPRAPAY_API_KEY', $_ENV['PIPRAPAY_API_KEY'] ?? getenv('PIPRAPAY_API_KEY'));

function piprapay_request(string $endpoint, array $payload): array {
    $ch = curl_init(PIPRAPAY_BASE_URL . $endpoint);
    curl_setopt_array($ch, [
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_POST           => true,
        CURLOPT_POSTFIELDS     => json_encode($payload),
        CURLOPT_HTTPHEADER     => [
            'accept: application/json',
            'content-type: application/json',
            'MHS-PIPRAPAY-API-KEY: ' . PIPRAPAY_API_KEY,
        ],
    ]);
    $response = curl_exec($ch);
    $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
    curl_close($ch);

    return [
        'ok'   => $httpCode === 200,
        'code' => $httpCode,
        'data' => json_decode($response, true),
    ];
}

function piprapay_create(array $params): array {
    return piprapay_request('/checkout/redirect', [
        'full_name'     => $params['full_name'],
        'email_address' => $params['email_address'],
        'mobile_number' => $params['mobile_number'],
        'amount'        => (string)$params['amount'],
        'currency'      => $params['currency'] ?? 'BDT',
        'metadata'      => json_encode($params['metadata']), // must be a JSON string
        'return_url'    => $params['return_url'],
        'webhook_url'   => $params['webhook_url'],
    ]);
}

function piprapay_verify(string $pp_id): array {
    return piprapay_request('/verify-payment', ['pp_id' => $pp_id]);
}

function piprapay_refund(string $pp_id): array {
    return piprapay_request('/refund-payment', ['pp_id' => $pp_id]);
}
```

---

## checkout.php — Create Payment & Redirect

```php
<?php
require 'piprapay.php';
session_start();

// Get order info (from POST, session, or DB)
$order_id  = $_POST['order_id'] ?? '1';
$amount    = $_POST['amount']   ?? '100';
$full_name = $_POST['full_name'];
$email     = $_POST['email'];
$mobile    = $_POST['mobile'];

$result = piprapay_create([
    'full_name'     => $full_name,
    'email_address' => $email,
    'mobile_number' => $mobile,
    'amount'        => $amount,
    'metadata'      => ['order_id' => $order_id],
    'return_url'    => 'https://yoursite.com/payment-success.php',
    'webhook_url'   => 'https://yoursite.com/webhook.php',
]);

if ($result['ok']) {
    // IMPORTANT: Save pp_id before redirecting
    $pp_id = $result['data']['pp_id'];
    $pp_url = $result['data']['pp_url'];

    // Save to DB: UPDATE orders SET pp_id='$pp_id' WHERE id='$order_id'
    // e.g. $pdo->prepare(...)->execute([$pp_id, $order_id]);

    header('Location: ' . $pp_url);
    exit;
} else {
    echo 'Payment initiation failed. Please try again.';
}
```

---

## payment-success.php — Return URL Handler

```php
<?php
require 'piprapay.php';

// PipraPay may append ?pp_id=... to the return URL
$pp_id = $_GET['pp_id'] ?? null;

if (!$pp_id) {
    echo 'Invalid return. No payment ID.';
    exit;
}

$result = piprapay_verify($pp_id);

if ($result['ok'] && $result['data']['status'] === 'completed') {
    $order_id = $result['data']['metadata']['order_id'] ?? null;

    // TODO: Mark order as paid in your DB
    // UPDATE orders SET status='paid' WHERE pp_id='$pp_id'

    echo 'Payment successful! Order #' . htmlspecialchars($order_id) . ' confirmed.';
} else {
    echo 'Payment could not be verified. Contact support.';
}
```

---

## webhook.php — Webhook Handler

```php
<?php
require 'piprapay.php';

// Respond 200 immediately
http_response_code(200);
header('Content-Type: application/json');

$raw  = file_get_contents('php://input');
$data = json_decode($raw, true);

if (!$data || empty($data['pp_id'])) {
    echo json_encode(['status' => 'error', 'message' => 'Invalid payload']);
    exit;
}

$pp_id = $data['pp_id'];

// Re-verify with PipraPay — don't trust webhook payload alone
$result = piprapay_verify($pp_id);

if ($result['ok'] && $result['data']['status'] === 'completed') {
    $order_id = $result['data']['metadata']['order_id'] ?? null;

    // Idempotent fulfillment — only update if not already paid
    // UPDATE orders SET status='paid' WHERE pp_id='$pp_id' AND status != 'paid'

    error_log("PipraPay: Order $order_id paid. pp_id=$pp_id");
}

echo json_encode(['status' => 'ok']);
```

---

## refund.php — Trigger a Refund

```php
<?php
require 'piprapay.php';

$pp_id = $_POST['pp_id'] ?? null;

if (!$pp_id) {
    echo json_encode(['error' => 'pp_id required']);
    exit;
}

$result = piprapay_refund($pp_id);

if ($result['ok']) {
    echo json_encode(['success' => true, 'data' => $result['data']]);
} else {
    echo json_encode(['success' => false, 'code' => $result['code']]);
}
```

---

## .env / Config

```
PIPRAPAY_API_KEY=your_sandbox_key_here
```

Load with `phpdotenv` or set via server config. Never hardcode the key.
