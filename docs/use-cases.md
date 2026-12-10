# Use Case List

## Actors

**People:** Customer, Sales Associate, Cashier, Warehouse Employee, Warehouse Lead, Store Manager, Customer Service Agent, IT Team, Marketing Team, Zara Management.

**External parties:** Credit Clearing Company, Shipping Company, Supplier, Finance System (ERP).

The actor **Employee** is a parent actor. All employee types inherit UC019 and UC034 from it.
Internal subsystems (inventory, orders, CRM, HR) are part of the system and are therefore not actors.

## Use cases

| ID | Name | Primary actor | Secondary actors | Relationships |
|---|---|---|---|---|
| UC001 | Pack customer order | Warehouse Employee | – | |
| UC002 | Return item bought online | Customer | Customer Service Agent, Shipping Company | include UC022; parent of UC020, UC021 |
| UC003 | Place online order | Customer | – | include UC005, UC004 |
| UC004 | Update inventory | (included only) | – | included in UC003, UC008, UC027 |
| UC005 | Process credit card payment | (included only) | Credit Clearing Company | included in UC003; extends UC008 |
| UC006 | Log in to website | Customer | – | |
| UC007 | Update customer details | Customer | – | |
| UC008 | Purchase product in store | Customer | Cashier | include UC004 |
| UC009 | Generate inventory shortage report | Warehouse Lead | – | |
| UC010 | Register new website user | Customer | – | extends UC006 |
| UC011 | Track order status | Customer | – | |
| UC012 | Save favorite item | Customer | – | |
| UC013 | Redeem birthday benefit | (extension) | – | extends UC003, UC008 |
| UC014 | Filter and search products | Customer | – | |
| UC015 | Check product availability in store | Sales Associate | – | |
| UC016 | Send customers new collection update | Marketing Team | – | |
| UC017 | View purchase history | Customer | – | |
| UC018 | Order missing stock from supplier | Warehouse Lead | Supplier | extends UC009 |
| UC019 | Clock in / clock out | Employee | – | |
| UC020 | Return item ordered by mistake | Customer | Customer Service Agent | specialization of UC002 |
| UC021 | Return defective item | Customer | Customer Service Agent | specialization of UC002 |
| UC022 | Issue refund | Customer Service Agent | – | included in UC002, UC050; extends UC028 |
| UC023 | Plan weekly work schedule | Store Manager | – | |
| UC024 | Generate daily sales report | Store Manager | – | |
| UC025 | Generate store inventory report | Store Manager | – | |
| UC026 | Onboard new employee | Store Manager | – | |
| UC027 | Receive / unload stock | Warehouse Lead | Supplier | include UC004 |
| UC028 | Report billing error | Customer | – | |
| UC029 | Check club membership | (extension) | – | extends UC008 |
| UC030 | Open / close register shift | Cashier | – | |
| UC031 | Daily top-selling items report | Store Manager | – | |
| UC032 | Cashier activity report | Store Manager | – | |
| UC033 | Calculate employee salary | Store Manager | Finance System (ERP) | |
| UC034 | Report payslip error | Employee | – | |
| UC035 | Add product review | Customer | – | |
| UC036 | Report website issue | Customer | IT Team | |
| UC037 | Return defective stock to supplier | Warehouse Lead | Supplier | |
| UC038 | Report payment system outage | Cashier | IT Team | |
| UC039 | Add / update permissions | IT Team | – | |
| UC040 | Deliver shipment to customer | Shipping Company | – | |
| UC041 | Create advertising campaign | Marketing Team | Zara Management | |
| UC042 | Join the loyalty club | Customer | – | |
| UC043 | Customer satisfaction survey | Customer Service Agent | – | |
| UC044 | Periodic sales analysis | Zara Management | Finance System (ERP) | |
| UC045 | Store and staff review | Zara Management | Store Manager | |
| UC046 | Shift lead approval for restricted action | Cashier | Store Manager | |
| UC047 | Plan sales promotion event | Marketing Team | – | |
| UC048 | Update product catalog and prices | Zara Management | – | |
| UC049 | Transfer stock between branches | Warehouse Lead | – | |
| UC050 | Cancel online order | Customer | – | include UC022 |
