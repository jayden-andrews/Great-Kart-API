# Great Kart Inventory API

## Overview

This project is a **Spring Boot RESTful API** designed for managing the inventory of an e-commerce platform.  
The API provides endpoints that allow clients to **create, retrieve, update, and delete product records** stored in the application's database.

This service would typically be used by the backend of an online store or an administrative dashboard to manage available products.

---

# Application Structure

The application is organized using **Spring Boot controllers** that handle HTTP requests and map them to the appropriate business logic.

Two controllers are defined in the application:

- `HomeController`
- `ProductController`

---

# Home Controller

The **HomeController** provides a simple endpoint that serves as a basic landing page for the application.

### Endpoint

    GET /home

### Method

`welcome()`

### Description

When a user navigates to:

    http://localhost:8080/home

The API returns a simple message:

    Hi, Welcome to the video!

This endpoint primarily serves as a basic test to confirm that the application is running successfully.

---

# Product Controller

The **ProductController** exposes several REST endpoints used to manage products stored in the database.

These endpoints allow clients to perform **CRUD operations** on product data.

---

# GET Endpoints

### Get All Products

    GET /products

**Method**

`getAllProducts()`

**Description**

Returns a list of all products currently stored in the database.

---

### Get Product By ID

    GET /products/{id}

**Method**

`searchProduct(Long id)`

**Description**

Returns the product with the specified `id` if it exists in the database.

---

### Search Product By Name

    GET /search-product

**Method**

`searchByName(String name)`

**Description**

Returns a product matching the provided `name` parameter if it exists in the database.

Example request:

    /search-product?name=Laptop

---

# POST Endpoints

### Add a Product

    POST /products

**Method**

`addProduct(Product product)`

**Description**

Creates a new product and saves it to the database.

The product information is provided in the request body.

---

# PATCH Endpoints

### Update a Product

    PATCH /products

**Method**

`updateProduct(Product product)`

**Description**

Updates an existing product in the database.

If a product with the same `id` already exists, it will be replaced with the updated product data provided in the request body.

---

# DELETE Endpoints

### Delete a Product

    DELETE /products/{id}

**Method**

`delete(Long id)`

**Description**

Deletes the product with the specified `id` from the database if it exists.

---

# Summary

This API provides a simple backend service for managing product inventory in an e-commerce application. Using standard RESTful conventions, clients can easily interact with the system to:

- Retrieve product data
- Add new products
- Update existing products
- Remove products from the inventory