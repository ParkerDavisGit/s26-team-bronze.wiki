Author: Jackie
***

# Troubleshooting: Product Not Found

If a product is not found when entering a UPC, it may not exist in the application’s local database. The system is designed to handle this by checking external data sources.

## Steps

### 1. Verify the UPC
Ensure the UPC was entered correctly without any missing or extra digits.

### 2. Try again
Re-enter the UPC and attempt to add the product again.

### 3. Check external data retrieval
If the product is not found in the local database, the system will attempt to retrieve product information from external APIs.

### 4. Wait for results
If the external API returns data, the product will be added to the pantry with available details.

### 5. If the product is still not found
The product may not exist in the external data sources or may not yet be supported by the system.

## Notes
* Product data is primarily stored in the application database, but external APIs are used as a fallback when data is missing.
* This feature is still in development and API integration may not always return results.
* In some cases, products may appear with limited information (e.g., unknown brand).