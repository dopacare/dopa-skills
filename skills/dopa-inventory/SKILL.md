---
name: dopa-inventory
description: Read products, prices, stock levels, low-stock items and expiry dates for a clinic or pharmacy through the Dopa API. Read-only.
---

# Dopa Inventory

Use this skill for product and stock questions. Every endpoint is read-only.

Base URL: `https://dopa.care/endpoints/api/<endpoint>`, with the clinic's credential in the `X-API-Key` header. Check parameters against https://dopa.care/endpoints/api.

## Endpoints

| Endpoint | Method | Scope | Parameters |
|---|---|---|---|
| `get_products` | GET | `products:read` | `search`, `in_stock` (`all`, `yes`), `limit` (default 100, maximum 500) |
| `get_inventory_summary` | GET | `products:read` | `low_stock_threshold` (default 5, maximum 100), `limit` (default 20, maximum 100) |

`search` matches part of the Arabic, English or scientific name, or a full barcode.

## Workflow

1. Use `get_inventory_summary` for an overview: active items, units, out of stock, low stock and expiring soon.
2. Use `get_products` for the price, stock, barcode and expiry date of specific items.
3. Say when the data was read. Stock changes with every sale.

## Reading the data

- `low_stock` uses the threshold you send, not each product's own reorder level. State the threshold in the report.
- `low_stock_items` also includes items that are out of stock, and stops at `limit`.
- `expiring_soon` counts items that expire within 90 days. Items that have already expired are not in that number.
- A product has one `expiry` value. The API does not return batches.
- Stock covers the credential's branch only.

## Limits

The API cannot add products, adjust or transfer stock, or create purchase orders. Direct those requests to the Dopa application. Stock on hand does not show that a medicine is suitable for a patient or can be dispensed without a prescription.
