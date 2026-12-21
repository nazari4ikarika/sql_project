CREATE DATABASE IF NOT EXISTS mini_ops_db;
USE mini_ops_db;

-- Klienci
CREATE TABLE customers (
    customer_id INT AUTO_INCREMENT PRIMARY KEY,
    customer_name VARCHAR(120) NOT NULL,
    country VARCHAR(50) NOT NULL,
    payment_terms_days INT DEFAULT 30
);

-- Kartoteka towarów (część danych do testów)
CREATE TABLE items (
    item_id INT AUTO_INCREMENT PRIMARY KEY,
    sku VARCHAR(40) NOT NULL UNIQUE,
    item_name VARCHAR(120) NOT NULL,
    category VARCHAR(60),
    unit_price DECIMAL(10,2) NOT NULL,
    min_stock INT DEFAULT 0
);

-- Nagłówki zamówień
CREATE TABLE orders (
    order_id INT AUTO_INCREMENT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_date DATE NOT NULL,
    status ENUM('NEW', 'PARTIAL', 'SHIPPED', 'CANCELLED') DEFAULT 'NEW',
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

-- Pozycje na zamówieniu
CREATE TABLE order_items (
    order_item_id INT AUTO_INCREMENT PRIMARY KEY,
    order_id INT NOT NULL,
    item_id INT NOT NULL,
    qty_ordered INT NOT NULL,
    qty_shipped INT DEFAULT 0,
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (item_id) REFERENCES items(item_id)
);

-- Ruchy magazynowe (przyjęcia +, wydania -)
CREATE TABLE stock_movements (
    movement_id INT AUTO_INCREMENT PRIMARY KEY,
    item_id INT NOT NULL,
    movement_type ENUM('IN', 'OUT', 'ADJ') NOT NULL,
    qty INT NOT NULL,
    moved_at DATETIME NOT NULL,
    FOREIGN KEY (item_id) REFERENCES items(item_id)
);

-- Przykładowe dane
INSERT INTO customers (customer_name, country, payment_terms_days) VALUES
('Nordic Metal Sp. z o.o.', 'Poland', 30),
('Baltic Frames AB', 'Sweden', 45),
('Rhein Montage GmbH', 'Germany', 30);

INSERT INTO items (sku, item_name, category, unit_price, min_stock) VALUES
('SKU-1001', 'Śruba imbusowa M8x30 A2', 'Fasteners', 0.45, 500),
('SKU-1002', 'Nakrętka samokontrująca M8', 'Fasteners', 0.30, 800),
('SKU-2040', 'Kątownik montażowy 40x40', NULL, 4.20, 120),
('SKU-3099', 'Uszczelka gumowa DN50', 'Seals', 1.85, 200);

INSERT INTO orders (customer_id, order_date, status) VALUES
(1, '2026-12-02', 'PARTIAL'),
(2, '2026-12-05', 'NEW'),
(3, '2026-12-07', 'SHIPPED');

INSERT INTO order_items (order_id, item_id, qty_ordered, qty_shipped) VALUES
(1, 1, 1000, 600), -- zostało 400
(1, 2, 500, 500),
(2, 3, 200, 0),   -- jeszcze nie wysłane
(3, 4, 150, 150);

INSERT INTO stock_movements (item_id, movement_type, qty, moved_at) VALUES
(1, 'IN', 1200, '2026-12-01 08:00:00'),
(1, 'OUT', -600, '2026-12-03 11:30:00'),
(2, 'IN', 1000, '2026-12-01 08:15:00'),
(2, 'OUT', -500, '2026-12-03 11:35:00'),
(3, 'IN', 100, '2026-12-01 09:00:00'),
(4, 'IN', 180, '2026-12-01 09:10:00');
