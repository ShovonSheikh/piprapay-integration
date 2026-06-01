# PipraPay — Next.js Integration

## File Structure

```
app/
  checkout/
    route.ts          ← creates payment session
  payment/
    success/page.tsx  ← return URL page
  api/
    webhooks/
      piprapay/route.ts ← webhook handler
lib/
  piprapay.ts         ← shared client
```

---

## lib/piprapay.ts — Shared API Client

```typescript
const BASE_URL = process.env.PIPRAPAY_BASE_URL ?? "https://sandbox.piprapay.com/api";
const API_KEY = process.env.PIPRAPAY_API_KEY!;

const headers = {
  "accept": "application/json",
  "content-type": "application/json",
  "MHS-PIPRAPAY-API-KEY": API_KEY,
};

export async function createPayment(params: {
  fullName: string;
  email: string;
  mobile: string;
  amount: string;
  currency?: string;
  metadata: Record<string, string>;
  returnUrl: string;
  webhookUrl: string;
}) {
  const res = await fetch(`${BASE_URL}/checkout/redirect`, {
    method: "POST",
    headers,
    body: JSON.stringify({
      full_name: params.fullName,
      email_address: params.email,
      mobile_number: params.mobile,
      amount: params.amount,
      currency: params.currency ?? "BDT",
      metadata: JSON.stringify(params.metadata), // must be a JSON string
      return_url: params.returnUrl,
      webhook_url: params.webhookUrl,
    }),
  });
  if (!res.ok) throw new Error(`PipraPay create failed: ${res.status}`);
  return res.json() as Promise<{ pp_id: string; pp_url: string }>;
}

export async function verifyPayment(ppId: string) {
  const res = await fetch(`${BASE_URL}/verify-payment`, {
    method: "POST",
    headers,
    body: JSON.stringify({ pp_id: ppId }),
  });
  if (!res.ok) throw new Error(`PipraPay verify failed: ${res.status}`);
  return res.json();
}

export async function refundPayment(ppId: string) {
  const res = await fetch(`${BASE_URL}/refund-payment`, {
    method: "POST",
    headers,
    body: JSON.stringify({ pp_id: ppId }),
  });
  return { ok: res.ok, data: await res.json() };
}
```

---

## app/checkout/route.ts — Create Payment Session

```typescript
import { NextRequest, NextResponse } from "next/server";
import { createPayment } from "@/lib/piprapay";
// import your DB here e.g. import { db } from "@/lib/db";

export async function POST(req: NextRequest) {
  const body = await req.json();
  const { orderId, amount, customer } = body;

  try {
    const payment = await createPayment({
      fullName: customer.name,
      email: customer.email,
      mobile: customer.mobile,
      amount: String(amount),
      metadata: { order_id: orderId },
      returnUrl: `${process.env.NEXT_PUBLIC_BASE_URL}/payment/success`,
      webhookUrl: `${process.env.NEXT_PUBLIC_BASE_URL}/api/webhooks/piprapay`,
    });

    // IMPORTANT: save pp_id to your DB here so you can verify later
    // await db.order.update({ where: { id: orderId }, data: { ppId: payment.pp_id } });

    return NextResponse.json({ pp_url: payment.pp_url });
  } catch (err) {
    console.error(err);
    return NextResponse.json({ error: "Payment creation failed" }, { status: 500 });
  }
}
```

---

## app/payment/success/page.tsx — Return URL Page

```typescript
"use client";
import { useSearchParams } from "next/navigation";
import { useEffect, useState } from "react";

export default function PaymentSuccessPage() {
  const params = useSearchParams();
  const ppId = params.get("pp_id"); // PipraPay may append this — verify server-side
  const [status, setStatus] = useState<"loading" | "ok" | "failed">("loading");

  useEffect(() => {
    if (!ppId) return;

    // Verify server-side — never trust client-side params alone
    fetch("/api/verify", {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: JSON.stringify({ pp_id: ppId }),
    })
      .then((r) => r.json())
      .then((d) => setStatus(d.status === "completed" ? "ok" : "failed"))
      .catch(() => setStatus("failed"));
  }, [ppId]);

  if (status === "loading") return <p>Verifying payment...</p>;
  if (status === "ok") return <p>Payment successful! Thank you.</p>;
  return <p>Payment could not be verified. Contact support.</p>;
}
```

---

## app/api/webhooks/piprapay/route.ts — Webhook Handler

```typescript
import { NextRequest, NextResponse } from "next/server";
import { verifyPayment } from "@/lib/piprapay";
// import your DB here

export async function POST(req: NextRequest) {
  const body = await req.json();
  const { pp_id, status } = body;

  // Respond 200 immediately so PipraPay doesn't retry
  // Then verify independently
  if (!pp_id) return NextResponse.json({ status: "error" }, { status: 400 });

  try {
    const verified = await verifyPayment(pp_id);

    if (verified.status === "completed") {
      const orderId = verified.metadata?.order_id;

      // TODO: fulfill order — make this idempotent!
      // await db.order.update({ where: { ppId: pp_id }, data: { status: "paid" } });
      console.log(`Order ${orderId} paid via ${verified.gateway}`);
    }
  } catch (err) {
    console.error("Webhook verify error:", err);
  }

  return NextResponse.json({ status: "ok" });
}
```

---

## .env.local

```
PIPRAPAY_API_KEY=your_sandbox_key_here
PIPRAPAY_BASE_URL=https://sandbox.piprapay.com/api
NEXT_PUBLIC_BASE_URL=https://yoursite.com
```

---

## Client-side Checkout Button

```typescript
async function handleCheckout() {
  const res = await fetch("/checkout", {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify({ orderId: "123", amount: 500, customer }),
  });
  const { pp_url } = await res.json();
  window.location.href = pp_url; // redirect to PipraPay
}
```
