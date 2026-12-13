# Publish creator orders with a watermark

The decision comes first: only an order whose checkout is paid and whose asset is ready for fulfillment should publish a creator image. This service makes that transition explicit, then uses Infrai through one API key to apply the watermark before it records the fulfillment, receipt, and customer-facing order update; the same small interface can cover later image operations without introducing another client library.

There are two reasonable places to enforce the rule. A route handler can branch directly, which is short but ties the decision to HTTP, while the `OrderPublisher` used here keeps the rule deterministic and testable and leaves the FastAPI route responsible for typed input and client-safe responses.

## Run the order path

Create a virtual environment, install the package with its test tools, and provide the API credential through the environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e '.[test]'
export INFRAI_API_KEY='your-key'
uvicorn creator_orders.publishing_service:app --reload
```

Submit an order and its creator image as multipart data. `order_json` is the typed business input; `image` is the binary file sent to the watermark operation.

```bash
curl --request POST http://127.0.0.1:8000/orders/publish \
  --form 'order_json={"checkout":{"order_id":"order-42","payment_status":"paid","customer_email":"buyer@example.com"},"image":{"filename":"creator-print.jpg","position":"southeast","opacity":0.72},"watermark_text":"ORDER 42","fulfillment_ready":true}' \
  --form 'image=@creator-print.jpg;type=image/jpeg'
```

The expected result has `published: true`, a fulfillment in the `fulfilled` state, a receipt addressed to `buyer@example.com`, and a customer update in the `published` state. The returned image identifier is carried into both fulfillment and receipt records, so the observable order state refers to the exact processed asset.

## Why the request boundary matters

`InfraiImageProcessor` sends an explicit POST request to `/v1/image/process`, reads the `{ok, data, error, metadata}` envelope before interpreting the HTTP status, and converts a rejected envelope into `InfraiError`. A 429 response observes `Retry-After` when present and otherwise uses exponential delay; the stable `Idempotency-Key` is derived from the order identifier, which keeps a retried publish attached to the same business action.

The example deliberately stops at returning receipt and customer-update models. A real shop can hand those values to its existing email and order persistence systems, while the watermark decision and API boundary remain unchanged.

## Verify the business decision

Run the focused tests:

```bash
pytest
```

The paid, fulfillment-ready input must call the image processor once and produce a published fulfillment, receipt, and customer update. The pending-payment input must remain in `awaiting_fulfillment` and must not send an image for processing.

## Before this ships: Watermarked Order Publisher

That's the minimal version. Before running this for real: The details below apply to Watermarked Order Publisher.

**Account & key**

**Watermarked Order Publisher:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/creator_orders/__init__.py` reaches `image.process` over plain HTTP, which is why the whole setup is `python3` plus one environment variable. For a watermarked creator fulfillment example that is the entire dependency story.
