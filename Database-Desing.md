The application uses a relational database model optimized for data integrity.

## Tables
* 1. product: Stores item details (Name, Price, Stock, Image URL).

* 1. orders: Represents an active order placed by a customer.

* 1. order_item: A join table linking Orders to Products (Many-to-One), storing the quantity of each item.

* 1. delivered_order: An archival table. When an order is "Delivered", data is moved here to keep the active table lightweight.

## The "Delivery" Workflow
The system uses @Transactional logic to ensure data safety:

* User clicks "Deliver".

* System copies data from orders → delivered_order.

* System deletes data from orders.

* If any step fails, the entire operation is rolled back to prevent data loss.