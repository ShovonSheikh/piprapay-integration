# PipraPay — Node.js (Express) Integration

## piprapay.js — Shared Client

```javascript
const BASE_URL = process.env.PIPRAPAY_BASE_URL || "https://sandbox.piprapay.com/api";
const API_KEY = process.env.PIPRAPAY_API_KEY;

async function piprapayRequest(endpoint, payload) {
  const res = await fetch(`${BASE_URL}${endpoint}`, {
    method: "POST",
    headers: {
      "accept": "application/json",
      "content-type": "application/json",
      "MHS-PIPRAPAY-API-KEY": API_KEY,
    },
    body: JSON.stringify(payload),
  });
  const data = await res.json();
  return { ok: res.ok, status: res.status, data };
}

async function createPayment({ fullName, email, mobile, amount, metadata, returnUrl, webhookUrl, currency = "BDT" }) {
  return piprapayRequest("/checkout/redirect", {
    full_name: fullName,
    email_address: email,
    mobile_number: mobile,
    amount: String(amount),
    currency,
    metadata: JSON.stringify(metadata), // must be a JSON string
    return_url: returnUrl,
    webhook_url: webhookUrl,
  });
}

async function verifyPayment(ppId) {
  return piprapayRequest("/verify-payment", { pp_id: ppId });
}

async function refundPayment(ppId) {
  return piprapayRequest("/refund-payment", { pp_id: ppId });
}

module.exports = { createPayment, verifyPayment, refundPayment };
```

---

## routes/checkout.js — Create Payment Session

```javascript
const express = require("express");
const { createPayment } = require("../piprapay");
const router = express.Router();

router.post("/", async (req, res) => {
  const { orderId, amount, customer } = req.body;

  const result = await createPayment({
    fullName: customer.name,
    email: customer.email,
    mobile: customer.mobile,
    amount,
    metadata: { order_id: String(orderId) },
    returnUrl: `${process.env.BASE_URL}/payment/success`,
    webhookUrl: `${process.env.BASE_URL}/webhooks/piprapay`,
  });

  if (!result.ok) {
    return res.status(500).json({ error: "Payment initiation failed" });
  }

  const { pp_id, pp_url } = result.data;

  // Save pp_id to DB here before returning
  // await Order.findByIdAndUpdate(orderId, { ppId: pp_id });

  res.json({ pp_url });
});

module.exports = router;
```

---

## routes/webhook.js — Webhook Handler

```javascript
const express = require("express");
const { verifyPayment } = require("../piprapay");
const router = express.Router();

router.post("/piprapay", async (req, res) => {
  // Always 200 immediately
  res.json({ status: "ok" });

  const { pp_id } = req.body;
  if (!pp_id) return;

  try {
    const result = await verifyPayment(pp_id);
    if (!result.ok || result.data.status !== "completed") return;

    const orderId = result.data.metadata?.order_id;

    // Idempotent DB update
    // await Order.findOneAndUpdate(
    //   { ppId: pp_id, status: { $ne: "paid" } },
    //   { status: "paid" }
    // );

    console.log(`Order ${orderId} paid. Transaction: ${result.data.transaction_id}`);
  } catch (err) {
    console.error("Webhook error:", err);
  }
});

module.exports = router;
```

---

## routes/verify.js — Server-side Verification for Return URL

```javascript
const express = require("express");
const { verifyPayment } = require("../piprapay");
const router = express.Router();

router.post("/", async (req, res) => {
  const { pp_id } = req.body;
  if (!pp_id) return res.status(400).json({ error: "pp_id required" });

  const result = await verifyPayment(pp_id);

  if (result.ok && result.data.status === "completed") {
    return res.json({ status: "completed", data: result.data });
  }

  res.status(400).json({ status: "unverified" });
});

module.exports = router;
```

---

## app.js — Wire It Up

```javascript
require("dotenv").config();
const express = require("express");
const app = express();

app.use(express.json());

app.use("/checkout", require("./routes/checkout"));
app.use("/webhooks", require("./routes/webhook"));
app.use("/verify", require("./routes/verify"));

app.listen(3000, () => console.log("Server running on port 3000"));
```

---

## .env

```
PIPRAPAY_API_KEY=your_sandbox_key
PIPRAPAY_BASE_URL=https://sandbox.piprapay.com/api
BASE_URL=https://yoursite.com
```
