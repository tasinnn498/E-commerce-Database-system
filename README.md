CREATE TABLE Customers (
    customer_id INT IDENTITY(1,1) PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(20),
    address VARCHAR(255)
);


CREATE TABLE Categories (
    category_id INT IDENTITY(1,1) PRIMARY KEY,
    category_name VARCHAR(100) NOT NULL,
    description VARCHAR(255)
);


CREATE TABLE Products (
    product_id INT IDENTITY(1,1) PRIMARY KEY,
    product_name VARCHAR(150) NOT NULL,
    category_id INT,
    price DECIMAL(10,2) NOT NULL,
    stock_quantity INT DEFAULT 0,
    description VARCHAR(255),

    FOREIGN KEY (category_id)
    REFERENCES Categories(category_id)
);



CREATE TABLE Orders (
    order_id INT IDENTITY(1,1)  PRIMARY KEY,
    customer_id INT NOT NULL,
    order_date DATE NOT NULL,
    total_amount DECIMAL(10,2) NOT NULL,
    order_status VARCHAR(30) DEFAULT 'Pending',

    FOREIGN KEY (customer_id)
    REFERENCES Customers(customer_id)
);



CREATE TABLE Order_Items (
    order_item_id INT IDENTITY(1,1) PRIMARY KEY,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,

    FOREIGN KEY (order_id)
    REFERENCES Orders(order_id),

    FOREIGN KEY (product_id)
    REFERENCES Products(product_id)
);



CREATE TABLE Payments (
    payment_id INT IDENTITY(1,1) PRIMARY KEY,
    order_id INT NOT NULL UNIQUE,
    payment_date DATE,
    payment_method VARCHAR(50),
    payment_status VARCHAR(30) DEFAULT 'Pending',

    FOREIGN KEY (order_id)
    REFERENCES Orders(order_id)
);


-- STEP 8: CREATE SHIPMENTS TABLE

CREATE TABLE Shipments (
    shipment_id INT IDENTITY(1,1) PRIMARY KEY,
    order_id INT NOT NULL UNIQUE,
    courier_name VARCHAR(100),
    tracking_number VARCHAR(100),
    shipment_status VARCHAR(30) DEFAULT 'Preparing',
    delivery_date DATE,

    FOREIGN KEY (order_id)
    REFERENCES Orders(order_id)
);




INSERT INTO Customers
(full_name, email, phone, address)
VALUES
('Rahim Ahmed', 'rahim@gmail.com', '01711111111', 'Dhaka'),
('Karim Hasan', 'karim@gmail.com', '01822222222', 'Chittagong'),
('Nusrat Jahan', 'nusrat@gmail.com', '01933333333', 'Sylhet'),
('Sakib Hossain', 'sakib@gmail.com', '01644444444', 'Rajshahi'),
('Ayesha Akter', 'ayesha@gmail.com', '01555555555', 'Khulna');




INSERT INTO Categories
(category_name, description)
VALUES
('Electronics', 'Electronic devices and accessories'),
('Clothing', 'Men and women clothing'),
('Accessories', 'Daily use accessories'),
('Home Appliances', 'Household electronic products'),
('Books', 'Educational and general books');




INSERT INTO Products
(product_name, category_id, price, stock_quantity, description)
VALUES
('Wireless Mouse', 1, 850, 50, 'Wireless computer mouse'),
('Keyboard', 1, 1200, 30, 'Mechanical keyboard'),
('T-Shirt', 2, 650, 100, 'Cotton T-shirt'),
('Smart Watch', 1, 2500, 20, 'Digital smart watch'),
('Backpack', 3, 1500, 40, 'Travel backpack'),
('Headphones', 1, 1800, 25, 'Wireless headphones'),
('Rice Cooker', 4, 3500, 15, 'Electric rice cooker'),
('Database Book', 5, 500, 60, 'Database learning book');




INSERT INTO Orders
(customer_id, order_date, total_amount, order_status)
VALUES
(1, '2026-12-01', 2050, 'Processing'),
(2, '2026-12-02', 2500, 'Shipped'),
(3, '2026-12-03', 1500, 'Pending'),
(4, '2026-12-04', 1800, 'Delivered'),
(5, '2026-12-05', 3500, 'Processing');




INSERT INTO Order_Items
(order_id, product_id, quantity, unit_price)
VALUES
(1, 1, 1, 850),
(1, 2, 1, 1200),
(2, 4, 1, 2500),
(3, 5, 1, 1500),
(4, 6, 1, 1800),
(5, 7, 1, 3500);




INSERT INTO Payments
(order_id, payment_date, payment_method, payment_status)
VALUES
(1, '2026-12-01', 'Bkash', 'Paid'),
(2, '2026-12-02', 'Card', 'Paid'),
(3, NULL, 'Cash on Delivery', 'Pending'),
(4, '2026-12-04', 'Nagad', 'Paid'),
(5, '2026-12-05', 'Bkash', 'Paid');




INSERT INTO Shipments
(order_id, courier_name, tracking_number,
shipment_status, delivery_date)
VALUES
(1, 'Pathao', 'TRK1001', 'Preparing', NULL),
(2, 'Steadfast', 'TRK1002', 'Shipped', NULL),
(3, 'RedX', 'TRK1003', 'Preparing', NULL),
(4, 'Pathao', 'TRK1004', 'Delivered', '2026-12-06'),
(5, 'Steadfast', 'TRK1005', 'Preparing', NULL);



SELECT * FROM Customers;




SELECT * FROM Products;




SELECT * FROM Categories;



SELECT * FROM Orders;




SELECT * FROM Payments;



SELECT * FROM Shipments;


SELECT * FROM Products
WHERE price > 1000;


SELECT product_name, stock_quantity
FROM Products
WHERE stock_quantity < 30;



SELECT * FROM Orders
WHERE order_status = 'Pending';



SELECT * FROM Payments
WHERE payment_status = 'Paid';



SELECT *
FROM Products
WHERE category_id = 1;


-- = HIGHEST PRICE

SELECT * FROM Products
ORDER BY price ASC;


SELECT * FROM Products
ORDER BY price DESC;


SELECT * FROM Orders
ORDER BY order_date DESC;



SELECT
    Orders.order_id,
    Customers.full_name,
    Orders.order_date,
    Orders.total_amount,
    Orders.order_status
FROM Orders
JOIN Customers
ON Orders.customer_id = Customers.customer_id;

SELECT
    Products.product_name,
    Categories.category_name,
    Products.price,
    Products.stock_quantity
FROM Products
JOIN Categories
ON Products.category_id = Categories.category_id;


SELECT
    Order_Items.order_id,
    Products.product_name,
    Order_Items.quantity,
    Order_Items.unit_price
FROM Order_Items
JOIN Products
ON Order_Items.product_id = Products.product_id;


SELECT
    Customers.full_name,
    Orders.order_id,
    Payments.payment_method,
    Payments.payment_status
FROM Payments
JOIN Orders
ON Payments.order_id = Orders.order_id
JOIN Customers
ON Orders.customer_id = Customers.customer_id;

SELECT
    Orders.order_id,
    Customers.full_name,
    Shipments.courier_name,
    Shipments.tracking_number,
    Shipments.shipment_status
FROM Shipments
JOIN Orders
ON Shipments.order_id = Orders.order_id
JOIN Customers
ON Orders.customer_id = Customers.customer_id;



SELECT COUNT(*) AS Total_Customers
FROM Customers;


SELECT COUNT(*) AS Total_Products
FROM Products;


SELECT SUM(total_amount) AS Total_Sales
FROM Orders
WHERE order_status != 'Cancelled';


SELECT AVG(price) AS Average_Price
FROM Products;

SELECT TOP 1 product_name, price
FROM Products
ORDER BY price DESC;

SELECT TOP 1 product_name, price
FROM Products
ORDER BY price ASC;

SELECT order_status, COUNT(*) AS Total_Orders
FROM Orders
GROUP BY order_status;


SELECT
    Categories.category_name,
    COUNT(Products.product_id) AS Total_Products
FROM Categories
LEFT JOIN Products
ON Categories.category_id = Products.category_id
GROUP BY Categories.category_id, Categories.category_name;


UPDATE Customers
SET phone = '01799999999'
WHERE customer_id = 1;


UPDATE Products
SET price = 900
WHERE product_id = 1;


UPDATE Orders
SET order_status = 'Shipped'
WHERE order_id = 1;


UPDATE Payments
SET payment_status = 'Paid'
WHERE order_id = 3;




INSERT INTO Customers
(full_name, email, phone, address)
VALUES
('Tanvir Ahmed', 'tanvir@gmail.com', '01777777777', 'Dhaka');




INSERT INTO Products
(product_name, category_id, price, stock_quantity, description)
VALUES
('Gaming Mouse', 1, 2200, 35, 'RGB gaming mouse');




SELECT TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_TYPE = 'BASE TABLE' ;




EXEC sp_columns Customers;
EXEC sp_columns Categories;
EXEC sp_columns Products;
EXEC sp_columns Orders;
EXEC sp_columns Order_Items;
EXEC sp_columns Payments;
EXEC sp_columns Shipments;



SELECT * FROM Customers;
SELECT * FROM Categories;
SELECT * FROM Products;
SELECT * FROM Orders;
SELECT * FROM Order_Items;
SELECT * FROM Payments;
SELECT * FROM Shipments;
