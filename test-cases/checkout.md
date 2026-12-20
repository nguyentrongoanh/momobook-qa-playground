# Test cases — Checkout

## TC-010: Chọn gói Birthday Basic
- Input: pick package Birthday Basic ()
- Expected: cart total = $50 USD

## TC-011: Thanh toán qua Visa
- Input: card=4242 4242 4242 4242
- Expected: payment status = success


## Note
- All packages support 10% coupon code SAVE10.

## TC-012: Thanh toán qua MasterCard
- Input: card=5555... valid
- Expected: payment status = success

## TC-013: Apply coupon SAVE10
- Input: enter code SAVE10 tại step Review
- Expected: discount 10% applied, total recalculated

## Refund policy
- Refund within 24h of booking, no fee.

## TC-014: Hủy booking trong 24h
- Input: cancel booking lúc +12h sau khi đặt
- Expected: refund 100%

## UI copy fix
- Button text: "Thanh Toán" (not "Thanh Toáne")
