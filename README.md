# Azure Architecture for a Small Shop System

## Problem
A small shop in Garissa records sales and stock in a notebook. This causes lost records, stock errors, and no backup if the book is damaged. The owner needs a simple, low-cost system to record products, sales, and stock levels, accessible from a phone or laptop.

## Proposed Solution
A cloud-based web application hosted on Microsoft Azure using managed Platform as a Service (PaaS) services, so the shop does not need to manage servers.

## Architecture Diagram

```mermaid
flowchart TD
    User[Shop Owner / Staff<br/>Phone or Laptop] -->|HTTPS| App[Azure App Service<br/>Web Application]
    App --> SQL[(Azure SQL Database<br/>Products, Sales, Stock)]
    App --> Storage[Azure Blob Storage<br/>Product Images & Receipts]
    App --> KV[Azure Key Vault<br/>Passwords & Secrets]
    Entra[Microsoft Entra ID<br/>User Login & MFA] --> App
    Monitor[Azure Monitor<br/>Logs & Alerts] --> App
    Backup[Automated Backup<br/>Azure SQL] --> SQL
