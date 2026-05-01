#### Author: Parker Mullenax
---
# Pantry Page

## Purpose
The Pantry Page allows users to manage a personalized list of food items by entering product UPCs.
These items are used to identify and display recall information relevant to the user.

Items stored in the pantry are cross-referenced with recall data to highlight potentially unsafe products.

---
## Layout

### Pantry Input
* **UPC Input Field:** Allows the user to enter a numeric UPC code for a product.
* **Add Button:** Submits the entered UPC and adds the corresponding product to the user's pantry inventory.
<p>
<img width="380" height="46" alt="Screenshot 2026-05-01 140906" src="https://github.com/user-attachments/assets/782d99fe-ad8a-466d-a7f6-ca5a0fed6c6d" />
</p>

### Pantry Items
* **Product Cards:** Displays each item currently stored in the user's pantry.
* **Product Name:** The header on each card displays the name of the product.
* **Brand Name:** The brand associated with the product.
* **UPC Code:** Displays the UPC code used to identify the product.
* **Remove Button:** On the top right corner of each product card, the red removal button allows the user to remove that item from their pantry.
<p>
<img width="689" height="288" alt="Screenshot 2026-05-01 141706" src="https://github.com/user-attachments/assets/d327f7ca-052a-46b9-b948-320616156dae" />
</p>

### Recalled Items
When a pantry item is associated with a recall, the product card shows additional information.
* **Recall Alert Button:** Indicates that a pantry item is associated with a recall and is used to expand the card and show information related to the recall.
* **Recall Details:** When a pantry item is associated with a recall, it shows the following information:
  * Recall Date - The date and time of the recall
  * Company - The company responsible for the recall
  * Classification - Severity level of the recall
  * Description - Reason for the recall
  * People Affected - Number of reported cases
  * Deaths - Number of reported deaths
<p>
<img width="553" height="187" alt="Screenshot 2026-05-01 142843" src="https://github.com/user-attachments/assets/0694a03b-dc93-4480-836b-59a034ed1076" />
</p>
<p>
<img width="553" height="428" alt="Screenshot 2026-05-01 143039" src="https://github.com/user-attachments/assets/0ea00db2-32f4-4d68-82a9-b9e79b9eb578" />
</p>

---

## Navigation
* Users can access this page from the main navigation bar after logging in.
* From this page, users can navigate to the Home Page, Pantry Page, and Settings Page from the main navigation bar.
* Users will be able to log out from the main navigation bar on this page.

## Related Tasks
* [ ] [Adding Products to Inventory](How-to-Adding-Products-to-Inventory)
* [ ] [Removing Products from Inventory](How-to-Removing-Products-from-Inventory)
* [ ] [Searching for Products](How-to-Search-for-Products)
* [ ] [Filter Products in Your Inventory](Filter-Products-in-Your-Inventory)