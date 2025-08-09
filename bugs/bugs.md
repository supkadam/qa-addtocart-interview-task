# 🐞 Bug Reports Collection

---

## Bug ID: BG001

### 📝 Title
Subtotal price is rounded off instead of showing the actual amount with decimals

### 🛠️ Steps to Reproduce
1. Add a product, for example priced at $22.9, to the cart  
2. Observe the cart subtotal

### ✅ Expected Result
The subtotal price should display the exact amount with decimals, i.e., $22.9.

### ❌ Actual Result
The subtotal price is rounded and displayed as $23(in this case) instead of the actual value. This leads to showing inaccurate billing amount on cart page.

### 🖥️ Environment
Staging - Chrome(v138)

### ⚠️ Severity
High

### 📸 Screenshots / Logs
![alt text](/bugs/resources/image.png)

---

## Bug ID: BG002

### 📝 Title
Cart icon count does not reflect when adding multiple quantities of the same product

### 🛠️ Steps to Reproduce
1. Add a product to the cart
2. Navigate to cart detail page 
3. Increase the quantity of product to 3
4. Verify that the cart count in the header updates after increasing the quantity

### ✅ Expected Result
The cart icon count should reflect the total quantity added (e.g., 3).

### ❌ Actual Result
The cart icon count shows only 1, regardless of the selected quantity.

### 🖥️ Environment
Staging - Chrome(v138)

### ⚠️ Severity
High

### 📸 Screenshots / Logs
![alt text](/bugs/resources/evidencevideo3.gif)

---

## Bug ID: BG003

### 📝 Title
Cart updates in one tab are not reflected in other tabs, even after navigating to another page and returning back to the cart page.

### 🛠️ Steps to Reproduce
1. Open the application in Tab A and Tab B.  
2. In Tab A, add items to the cart.  
3. Switch to Tab B and navigate away from the cart page(go to any other page).  
4. Return to the cart page in Tab B.  
5. Notice that the cart count and items are outdated, not showing the changes from Tab A.

### ✅ Expected Result
The cart state should stay same across all open tabs. If you add or remove items in one tab, the changes should show up in other tabs after navigating and returning to the cart page.

### ❌ Actual Result
Changes to the cart only show in the tab where they were made. Other tabs don’t reflect the change, even if you move between different sections/pages.

### 🖥️ Environment
Staging - Chrome(v138)

### ⚠️ Severity
High

### 📸 Screenshots / Logs
![alt text](/bugs/resources/evidence2.gif)
---

## Bug ID: BG004

### 📝 Title
No confirmation message displayed when adding product to cart from Product Details page

### 🛠️ Steps to Reproduce
1. Navigate to the Product Info page of any available product.  
2. Click the "Add to Cart" button.

### ✅ Expected Result
A confirmation message e.g. “Add to cart successfully” should be displayed.

### ❌ Actual Result
No confirmation message is shown after clicking “Add to Cart”

### 🖥️ Environment
Staging - Chrome(v138)

### ⚠️ Severity
Medium

### 📸 Screenshots / Logs

---

## Bug ID: BG005

### 📝 Title
Broken or missing images in "You May Like" section on Product Info page

### 🛠️ Steps to Reproduce
1. Navigate to the Product Info page of any available product.  
2. Scroll down to the “You May Like” section

### ✅ Expected Result
All recommended product images should display properly.

### ❌ Actual Result
All product images in the “You May Like” section are broken or not visible at all

### 🖥️ Environment
Staging - Chrome(v138)

### ⚠️ Severity
High

### 📸 Screenshots / Logs
![alt text](/bugs/resources/image-2.png)
