E-commerce Database Management System


Overview

A comprehensive relational database system designed for managing an e-commerce platform. This database handles products, customers, orders, inventory, payments, and other essential e-commerce functionalities.

Database Schema Design

Tables Structure
Customers - Stores customer information and authentication details

Addresses - Manages customer shipping and billing addresses

Categories - Organizes products into hierarchical categories

Products - Contains product information and pricing

Product Inventory - Tracks stock levels and low stock alerts

Product Images - Stores product images with primary image flag

Orders - Manages customer orders and order status

Order Items - Links products to orders with quantities and prices

Payments - Processes payment transactions

Reviews - Handles customer product reviews and ratings

Wishlists - Tracks customer wishlisted products

Coupons - Manages discount codes and promotions

Order Coupons - Links coupons to specific orders

Relationships

One-to-Many: Customers to Addresses, Customers to Orders, Categories to Products

Many-to-Many: Orders to Products (via Order Items), Customers to Products (via Wishlists), Orders to Coupons

One-to-One: Products to Inventory, Orders to Payments

Key Constraints

Primary Keys on all tables

Foreign Keys to maintain referential integrity

Unique constraints on email, SKU, and other critical fields

Check constraints for valid values (prices, quantities, ratings)

Default values and timestamps for tracking creation and updates

Setup Instructions

Ensure MySQL Server is installed and running

Execute the provided SQL script:

bash
mysql -u [username] -p < ecommerce_db.sql
The script will:

Create the database ecommerce_db

Create all tables with proper constraints

Set up indexes for performance optimization

Example Queries

Get Customer Order History

sql
SELECT o.order_id, o.order_date, o.status, o.total_amount
FROM orders o
WHERE o.customer_id = [customer_id]
ORDER BY o.order_date DESC;

Check Low Stock Products

sql
SELECT p.name, p.sku, pi.quantity
FROM product_inventory pi
JOIN products p ON pi.product_id = p.product_id
WHERE pi.quantity <= pi.low_stock_threshold;

Calculate Monthly Sales

sql
SELECT 
    YEAR(order_date) AS year,
    MONTH(order_date) AS month,
    COUNT(*) AS order_count,
    SUM(total_amount) AS revenue
FROM orders
WHERE status = 'delivered'
GROUP BY YEAR(order_date), MONTH(order_date)
ORDER BY year, month;

Features
User Management: Complete customer registration and profile management

Product Catalog: Hierarchical categorization with inventory tracking

Order Processing: Full order lifecycle management

Payment Processing: Secure payment transaction handling

Review System: Customer feedback and rating system

Wishlist Functionality: Customer product saving capability

Promotion System: Discount codes and coupon management

Performance Considerations

The database includes optimized indexes on frequently queried columns:

Customer email addresses

Product categories

Order status and customer IDs

Review and wishlist relationships

Security Features
Password hashing (using bcrypt)

Payment information separation

Address validation through foreign keys

Unique constraints to prevent data duplication

Maintenance
Regular maintenance should include:

Monitoring inventory levels

Archiving old orders

Updating product information

Managing coupon expiration dates

Backing up customer and order data

Future Enhancements
Potential extensions to this schema could include:

Supplier management system

Shipping carrier integration

Advanced analytics tables

Customer loyalty programs

Return/refund management system

For questions or support regarding this database system, please contact your database administrator.