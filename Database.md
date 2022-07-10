# Database
### jeysmook_customer_price table
| Field  | Data Type | Description |
| ------------- | ------------- | ------------- |
| item_id  | smallint  | Item ID (primary key) |
| product_id  | int  | Product ID (Foreign key catalog_product_entity.entity_id) |
| customer_id  | int  | Customer ID (Foreign key customer_entity.entity_id) |
| price  | decimal(12, 4)  | Price Amount |
| qty  | decimal(12, 4)  | Quantity |
| website_id  | smallint  | Website ID (Foreign key store_website.website_id) |
| created_at  | timestamp  | Creation Time |
| updated_at  | timestamp  | Last Updated Time |
