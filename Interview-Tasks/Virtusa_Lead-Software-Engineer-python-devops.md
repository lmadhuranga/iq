# Virtusa – Lead Software Engineer

**Date:** 19 October 2026  
**Company:** Virtusa  
**JD title:** Lead Software Engineer  
**Platform:** VeriKlick  
**Topics:** Python, TDD, frontend, DevOps and collaboration.

> Five captured question summaries. Job title confirmed from the interview introduction screenshot. Answers are study suggestions based on the archive, not submitted answers.

## 1. Explain the Red–Green–Refactor cycle in TDD and why each phase matters.

🎤 **Interview answer:** Red: write a failing test. Green: implement the simplest passing code. Refactor: improve structure without changing behavior.

🧠 **Memory rule:** `Fail → pass → improve`

---

## 2. Implement a Python shopping cart with item addition, totals, discounts and TDD tests.

🎤 **Interview answer:** Write tests for empty carts, adding items, totals, discounts and invalid inputs before implementing the class.

```python
import unittest


class ShoppingCart:
    def __init__(self):
        self.items = []

    def add_item(self, name, price, quantity=1):
        if price < 0:
            raise ValueError("Price cannot be negative")
        if type(quantity) is not int or quantity <= 0:
            raise ValueError("Quantity must be a positive integer")
        self.items.append((name, price, quantity))

    def calculate_total(self):
        return sum(price * qty for _, price, qty in self.items)

    def apply_discount(self, discount_percent):
        if not 0 <= discount_percent <= 100:
            raise ValueError("Discount must be between 0 and 100")
        return self.calculate_total() * (1 - discount_percent / 100)


class TestShoppingCart(unittest.TestCase):
    def setUp(self):
        self.cart = ShoppingCart()

    def test_empty_cart(self):
        self.assertEqual(self.cart.calculate_total(), 0)

    def test_add_item(self):
        self.cart.add_item("Book", 10)
        self.assertEqual(self.cart.items, [("Book", 10, 1)])

    def test_calculate_total(self):
        self.cart.add_item("Book", 10, 2)
        self.cart.add_item("Pen", 5)
        self.assertEqual(self.cart.calculate_total(), 25)

    def test_apply_discount(self):
        self.cart.add_item("Book", 50, 2)
        self.assertAlmostEqual(self.cart.apply_discount(20), 80)
        self.assertEqual(self.cart.apply_discount(0), 100)
        self.assertEqual(self.cart.apply_discount(100), 0)

    def test_invalid_inputs(self):
        with self.assertRaises(ValueError):
            self.cart.add_item("Book", -10)
        with self.assertRaises(ValueError):
            self.cart.add_item("Book", 10, 0)
        with self.assertRaises(ValueError):
            self.cart.apply_discount(101)


if __name__ == "__main__":
    unittest.main()
```

Discount returns the discounted total without modifying the cart.

🧠 **Memory rule:** `Test first → implement → refactor`

---

## 3. Design a CI/CD pipeline for a Python web app with zero-downtime deployments.

🎤 **Interview answer:** Validate code, build an immutable Docker image, test in staging, deploy blue-green, verify readiness and switch traffic. Drain old instances, keep migrations backward-compatible and monitor for rollback.

🧠 **Memory rule:** `Validate → build → stage → switch → monitor`

---

## 4. How do you explain TDD business benefits to a product manager concerned about slower development?

🎤 **Interview answer:** Explain the upfront cost versus reduced rework, regressions and production defects. Run a pilot and compare lead time, escaped defects and rework.

🧠 **Memory rule:** `Upfront effort → less rework → measure`

---

## 5. How do you investigate a production API intermittently returning incorrect data?

🎤 **Interview answer:** Capture affected requests and mitigate impact. Trace logs, cache, database and downstream services. Check stale caches, replica lag and race conditions. Reproduce, fix, add regression tests and monitor rollout.

🧠 **Memory rule:** `Scope → mitigate → trace → reproduce → fix`

---

