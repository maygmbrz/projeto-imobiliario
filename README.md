# Real Estate Data Management & REST API

A relational database and RESTful API solution developed to structure, query, and analyze property and payment records for a real estate management company. Developed as an academic project for the Systems Analysis and Development degree at **Universidade do Vale do Itajaí (UNIVALI)**.

**Video Walkthrough** 
Watch a complete demonstration of the application running locally and its main features on YouTube: https://youtu.be/MWSFRFZ3BzM

*(Note: The full project report included in this repository is written in Portuguese.)*

## Database & SQL Highlights
* **Relational Modeling:** Structured MySQL database organizing property types, properties, and historical payment series.
* **Analytical SQL Queries:** Implemented relational `JOIN` queries, aggregations, and grouping logic to extract financial and sales metrics directly from the database.

## Key API Endpoints (HTTP GET)
Built with **Node.js**, **Express**, and **MySQL**, returning structured JSON payloads to support analytical dashboards and charts:
* **Total Payments by Property:** Aggregates payment amounts per individual real estate unit.
* **Sales Volume by Period:** Summarizes total sales grouped by month and year.
* **Sales Share by Property Type:** Calculates the quantitative percentage distribution across property categories.

## Documentation & Testing
* **OpenAPI 3.0.3 & Swagger:** All REST endpoints are specified under the OpenAPI standard and validated through interactive Swagger UI testing.
* **Project Report:** See the attached `.pdf` file in this repository for the full architectural documentation, database modeling, and query outputs.
