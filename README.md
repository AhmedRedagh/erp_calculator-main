# erp_calculator

[![pub package](https://img.shields.io/pub/v/erp_calculator.svg?logo=dart)](https://pub.dev/packages/erp_calculator)
[![pub points](https://img.shields.io/pub/points/erp_calculator?logo=dart)](https://pub.dev/packages/erp_calculator/score)
[![likes](https://img.shields.io/pub/likes/erp_calculator?logo=dart)](https://pub.dev/packages/erp_calculator/score)
[![CI](https://github.com/AhmedRedagh/erp_calculator-main/actions/workflows/ci.yml/badge.svg)](https://github.com/AhmedRedagh/erp_calculator-main/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Live demo](https://img.shields.io/badge/demo-live-00d4aa.svg)](https://ahmedredagh.github.io/erp_calculator-main/)

`erp_calculator` is a pure Dart billing engine for ERP, POS, checkout, and invoicing flows.
It calculates taxes, discounts, and final totals with a step-by-step audit trail so the result is both accurate and explainable.

Built for Flutter and Dart apps that need deterministic invoicing logic.

## Features

- Supports `TaxMode.none`, `TaxMode.exclusive`, and `TaxMode.inclusive`
- Handles item-level and bill-level discounts
- Supports percentage and fixed discounts
- Recalculates net, tax, and gross totals automatically
- Returns a detailed audit trail for every calculation
- Works in Flutter, backend, CLI, and web apps

## Installation

Add the package to your `pubspec.yaml`:

```yaml
dependencies:
  erp_calculator: ^1.1.0
```

Then run:

```bash
dart pub get
```

## Quick start

```dart
import 'package:erp_calculator/erp_calculator.dart';

void main() {
  final result = BillingEngine.calculate(
    items: const [
      LineItem(
        id: 'sku-1',
        name: 'Laptop',
        unitPrice: 5000,
        qty: 1,
        taxMode: TaxMode.exclusive,
        taxRate: 14,
      ),
    ],
    billDiscounts: const [],
  );

  print(result.totalGross); // 5700.0
}
```

## Core concepts

Every line item has three money values:

| Term | Meaning |
| --- | --- |
| `net` | Price before tax |
| `tax` | Tax amount |
| `gross` | Final price the customer pays |

Rule:

```text
gross = net + tax
```

## Tax modes

### 1. Exclusive tax

Tax is added on top of the stated price.

```text
net   = price
tax   = net * rate
gross = net + tax
```

### 2. Inclusive tax

Tax is already included in the stated price.

```text
gross = price
net   = gross / (1 + rate)
tax   = gross - net
```

### 3. No tax

```text
net = gross = price
tax = 0
```

## Discounts

### Item-level discounts

Apply directly to one product or service line:

```dart
const item = LineItem(
  id: 'chair-1',
  name: 'Chair',
  unitPrice: 200,
  qty: 3,
  taxMode: TaxMode.exclusive,
  taxRate: 15,
  discountValue: 10,
  discountType: DiscountType.percentage,
  discountApplyOn: DiscountApplyOn.gross,
);
```

Supported options:

- Percentage or fixed amount
- Applied on `gross` or `net`

### Bill-level discounts

Applied after all line items are calculated:

```dart
const billDiscount = BillDiscount(
  id: 'promo-5',
  value: 5,
  type: DiscountType.percentage,
  applyOn: DiscountApplyOn.gross,
);
```

Bill discounts are distributed proportionally across lines and can be stacked sequentially.

## Full example

```dart
import 'package:erp_calculator/erp_calculator.dart';

void main() {
  final result = BillingEngine.calculate(
    items: const [
      LineItem(
        id: 'chair-1',
        name: 'Chair',
        unitPrice: 200,
        qty: 3,
        taxMode: TaxMode.exclusive,
        taxRate: 15,
        discountValue: 10,
        discountType: DiscountType.percentage,
        discountApplyOn: DiscountApplyOn.gross,
      ),
    ],
    billDiscounts: const [
      BillDiscount(
        id: 'promo-5',
        value: 5,
        type: DiscountType.percentage,
        applyOn: DiscountApplyOn.gross,
      ),
    ],
  );

  print(result.totalGross);
  print(result.totalSaved);
}
```

## Output

`BillResult` includes the final aggregated totals:

| Field | Description |
| --- | --- |
| `originalGross` | Tax-included total before any discount |
| `itemDiscountImpactOnGross` | Gross reduction from item discounts: `originalGross - subtotalGross` |
| `subtotalNet` | Net total after item discounts, before bill discounts |
| `subtotalTax` | Tax total after item discounts, before bill discounts |
| `subtotalGross` | Gross total after item discounts, before bill discounts |
| `billDiscountAmount` | Bill discount taken from its apply-on basis (pre-tax when applied on net) |
| `billDiscountImpactOnGross` | Gross reduction from bill discounts: `subtotalGross - totalGross` |
| `billDiscountDisplayPercentage` | Bill discount as a % of `subtotalNet` (excludes item discounts) |
| `billDiscountPercentageOfSubtotalGross` | Bill discount as a % of the bill after item discounts: `billDiscountAmount / subtotalGross × 100` |
| `totalNet` | Final net amount |
| `totalTax` | Final tax amount |
| `totalGross` | Final amount the customer pays |
| `totalSaved` | What the customer actually saves: `originalGross - totalGross` |
| `overallDiscountPercentage` | `totalSaved / originalGross × 100` |
| `lineResults` | Per-item breakdown |
| `billSteps` | Audit trail for bill-level discounts |

Each `LineItemResult` includes:

| Field | Description |
| --- | --- |
| `basePrice` | `unitPrice * qty` |
| `originalGross` | Tax-included line price before the item discount |
| `net` | Final net amount for the line |
| `tax` | Tax amount for the line |
| `gross` | Final line total |
| `discountAmount` | Discount taken from its apply-on basis (pre-tax when applied on net) |
| `discountImpactOnGross` | What the customer saves on the line: `originalGross - gross` |
| `steps` | Full audit trail |

## Audit trail

Each line result includes a `steps` list with:

- Calculation labels
- Exact formulas
- Final values

Example:

```text
100.00 * 15% = 15.00
```

This is useful for:

- Receipts
- Debugging
- Financial transparency

## When to use it

Use this package when you need deterministic pricing logic for:

- POS systems
- E-commerce checkouts
- ERP systems
- Invoice generators
- Accounting tools
- Quotation builders

Because the engine is stateless and side-effect free, it is safe to call from UI code, services, isolates, and tests.

## Example app

See [example/main.dart](example/main.dart) for a runnable Dart example and [example/lib/main.dart](example/lib/main.dart) for the Flutter demo app.
