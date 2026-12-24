# Software Testing 
Practice testing of saucedemo.com (a demo shopping site).

## Test Cases
| ID | Title | Precondition | Steps | Expected Result | Actual Result | Status |
|----|-------|--------------|-------|-----------------|---------------|--------|
| TC01 | Add a product to the cart | Logged in, cart is empty | 1. Open Products page<br>2. Click "Add to cart" on Sauce Labs Backpack<br>3. Click cart icon | Cart count shows 1 and backpack is in the cart | Cart count showed 1 and backpack was in the cart | Pass |
| TC02 | Login with a wrong password | User is logged out | 1. Open login page<br>2. Enter username "standard_user"<br>3. Enter password "wrong123"<br>4. Click Login | Error message appears and user stays on login page | "Epic sadface: Username and password do not match any user in this service" appeared and user stayed on login page | Pass |
| TC03 | Login with empty fields | User is logged out | 1. Open login page<br>2. Leave username and password empty<br>3. Click Login | Error message asks for the missing details | "Epic sadface: Username is required" appeared | Pass |

## Bug Reports
### BUG01: All products show a dog picture for problem_user
- Browser/Device: Chrome, Windows 11
- Precondition: User is on the login page
- Steps:
  1. Enter username "problem_user" and password "secret_sauce"
  2. Click Login
  3. Look at the product images
- Expected Result: Each product shows its own picture
- Actual Result: All products show the same dog picture
- Severity: Medium
- Priority: High
- Screenshot:<img width="1917" height="1028" alt="image" src="https://github.com/user-attachments/assets/d575b0fb-43bf-466b-8f0c-922543e09e8d" />

### BUG02: Sorting by price does not work for problem_user
- Browser/Device: Chrome, Windows 11
- Precondition: Logged in as "problem_user"
- Steps:
  1. Open the Products page
  2. Open the sort dropdown
  3. Select "Price (low to high)"
- Expected Result: Products are arranged from lowest to highest price
- Actual Result: The product order does not change
- Severity: Medium
- Priority: Medium
- Screenshot:<img width="1917" height="1023" alt="image" src="https://github.com/user-attachments/assets/940bef5c-0acc-4bae-93aa-5e070d44dccd" />


