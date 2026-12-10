# UC002 – Return Item Bought Online

| Field | Content |
|---|---|
| **Use Case ID** | UC002 |
| **Name** | Return item bought online |
| **Primary Actor** | Customer |
| **Supporting Actors** | Customer Service Agent, Shipping Company |
| **Trigger** | The customer selects "Return item" on the website for an order they received. |
| **Description** | Lets the customer return an item bought online, in store or by courier, and receive a refund according to the return policy. |
| **Preconditions** | 1. The customer is logged in to their account (UC006). 2. The customer has an online order that was delivered. |
| **Postconditions – success** | The return is recorded as "Approved", the item is back in stock, the refund was issued and the customer received an email confirmation. |
| **Postconditions – failure** | No return was recorded. The customer received a message with the reason and a referral to customer service. |
| **Includes** | UC022 – Issue refund |
| **Generalization** | UC020 (ordered by mistake) and UC021 (defective item) are specializations of UC002. |
| **Priority** | High |
| **Frequency of use** | 20–30 times a day |

## Normal flow

1. The customer selects "My orders".
2. The system displays the customer's recent orders.
3. The customer selects an order and the items to return.
4. The customer selects a return reason (ordered by mistake / defective / other) and a return method (in store / courier).
5. The system checks eligibility according to the return rules (BR1–BR3).
6. The system records the return and displays a return number.
7. The customer returns the item in store.
8. The store or warehouse receives the item, and the system updates inventory.
9. The system refunds the original payment method (include UC022).
10. The system emails the customer a return and refund confirmation.

## Alternative flows

- **4a. Defective item (UC021):** the customer attaches a photo and a description of the defect. Continue at step 5.
- **7a. Return by courier:** the system schedules a pickup with the shipping company and displays the pickup date. The customer hands the item to the courier. Continue at step 8.

## Exceptions

- **2E. Order system unavailable:** the system shows a temporary error message. The customer can try again later or return the item in store with the receipt. End.
- **5E. Item not eligible for return:** the system shows the reason and refers the customer to customer service. If an agent approves an exception, the agent enables the return and the flow continues at step 6. Otherwise, end without a return.
- **8E. Received item is damaged or worn:** the agent rejects the return, the return status becomes "Rejected" and the customer is notified.
- **9E. Refund fails at the clearing company:** the return stays in "Awaiting refund" status and is passed to an agent.

## Business rules

- **BR1:** returns are accepted up to 14 business days from delivery.
- **BR2:** only items bought online can be returned through this flow.
- **BR3:** the item was not worn and is not marked "non-returnable".
- **BR4:** refunds go to the original payment method.

## Special requirements

The return status is shown to the customer in the purchase history (UC017).
