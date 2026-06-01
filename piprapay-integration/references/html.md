# PipraPay — Plain HTML + JS (Frontend Demo)

> ⚠️ **Important**: This approach is for demos and local testing only. In production, the payment creation API call MUST go through your backend server to keep the API key secret. Never expose `PIPRAPAY_API_KEY` in frontend code.

---

## Full Demo Page

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>PipraPay Demo Checkout</title>
  <style>
    body { font-family: sans-serif; max-width: 480px; margin: 60px auto; padding: 0 20px; }
    input, button { display: block; width: 100%; margin-bottom: 12px; padding: 10px; font-size: 16px; }
    button { background: #E2136E; color: #fff; border: none; cursor: pointer; border-radius: 6px; }
    button:disabled { opacity: 0.6; }
    #status { margin-top: 16px; font-weight: bold; }
  </style>
</head>
<body>
  <h2>Checkout</h2>

  <input id="name"   type="text"  placeholder="Full Name"     value="Test User" />
  <input id="email"  type="email" placeholder="Email"         value="test@example.com" />
  <input id="mobile" type="text"  placeholder="Mobile (01...)" value="01300000000" />
  <input id="amount" type="number" placeholder="Amount (BDT)" value="100" />

  <button id="payBtn" onclick="startPayment()">Pay with PipraPay</button>
  <div id="status"></div>

  <script>
    // ⚠️ DEMO ONLY — Move this to your backend in production
    const API_KEY  = "YOUR_SANDBOX_API_KEY_HERE";
    const BASE_URL = "https://sandbox.piprapay.com/api";

    async function startPayment() {
      const btn = document.getElementById("payBtn");
      const status = document.getElementById("status");

      btn.disabled = true;
      status.textContent = "Creating payment...";

      const payload = {
        full_name:      document.getElementById("name").value,
        email_address:  document.getElementById("email").value,
        mobile_number:  document.getElementById("mobile").value,
        amount:         document.getElementById("amount").value,
        currency:       "BDT",
        metadata:       JSON.stringify({ order_id: "demo-001" }), // must be a string
        return_url:     window.location.origin + "/success.html",
        webhook_url:    "https://yoursite.com/webhook", // replace with real URL
      };

      try {
        const res = await fetch(`${BASE_URL}/checkout/redirect`, {
          method: "POST",
          headers: {
            "accept": "application/json",
            "content-type": "application/json",
            "MHS-PIPRAPAY-API-KEY": API_KEY,
          },
          body: JSON.stringify(payload),
        });

        const data = await res.json();

        if (res.ok && data.pp_url) {
          status.textContent = "Redirecting to payment page...";
          // Store pp_id for verification on return
          sessionStorage.setItem("pp_id", data.pp_id);
          window.location.href = data.pp_url;
        } else {
          status.textContent = "Error: " + JSON.stringify(data);
          btn.disabled = false;
        }
      } catch (err) {
        status.textContent = "Network error: " + err.message;
        btn.disabled = false;
      }
    }
  </script>
</body>
</html>
```

---

## success.html — Return URL Page (Demo)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Payment Status</title>
</head>
<body>
  <h2 id="message">Checking payment...</h2>

  <script>
    // ⚠️ DEMO ONLY — In production, verify on the server
    const API_KEY  = "YOUR_SANDBOX_API_KEY_HERE";
    const BASE_URL = "https://sandbox.piprapay.com/api";

    const ppId = new URLSearchParams(window.location.search).get("pp_id")
              || sessionStorage.getItem("pp_id");

    async function verifyPayment() {
      if (!ppId) {
        document.getElementById("message").textContent = "No payment ID found.";
        return;
      }

      const res = await fetch(`${BASE_URL}/verify-payment`, {
        method: "POST",
        headers: {
          "accept": "application/json",
          "content-type": "application/json",
          "MHS-PIPRAPAY-API-KEY": API_KEY,
        },
        body: JSON.stringify({ pp_id: ppId }),
      });

      const data = await res.json();
      const msg = document.getElementById("message");

      if (res.ok && data.status === "completed") {
        msg.textContent = `✅ Payment successful! TXN: ${data.transaction_id}`;
        sessionStorage.removeItem("pp_id");
      } else {
        msg.textContent = `❌ Payment not verified. Status: ${data.status ?? "unknown"}`;
      }
    }

    verifyPayment();
  </script>
</body>
</html>
```

---

## Production Pattern (Backend Proxy)

In production, replace the direct API call in the frontend with a call to your own backend:

**Frontend:**
```javascript
// Call YOUR backend, not PipraPay directly
const res = await fetch("/api/checkout", {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: JSON.stringify({ orderId: "123", amount: 500, customer }),
});
const { pp_url } = await res.json();
window.location.href = pp_url;
```

**Your backend** holds the API key and calls PipraPay. See `nodejs.md`, `nextjs.md`, or `php.md`.
