# Azure Architecture for a Small Shop System

## Problem
A small shop in Garissa records sales and stock in a notebook. This causes lost records, stock errors, and no backup if the book is damaged. The owner needs a simple, low-cost system to record products, sales, and stock levels, accessible from a phone or laptop.

## Proposed Solution
A cloud-based web application hosted on Microsoft Azure using managed Platform as a Service (PaaS) services, so the shop does not need to manage servers.

## Architecture Diagram
```mermaid
flowchart TD
    User[Shop Owner and Staff] --> App[Azure App Service]
    App --> SQL[Azure SQL Database]
    App --> Storage[Azure Blob Storage]
    App --> KV[Azure Key Vault]
    Entra[Microsoft Entra ID] --> App
    Monitor[Azure Monitor] --> App
    ```
