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
- Screenshot:<img <img width="1600" height="765" alt="image" src="https://github.com/user-attachments/assets/482b43e7-7392-4392-8a75-5a1d461c7a4e" />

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
- Screenshot:<img <img width="1600" height="770" alt="image" src="https://github.com/user-attachments/assets/79f90f01-7cf7-4def-a823-97526a1f5803" />


### BUG03: Some products cannot be added to the cart for problem_user
- Browser/Device: Chrome, Windows 11
- Precondition: Logged in as "problem_user"
- Steps:
  1. Open the Products page
  2. Click "Add to cart" on Sauce Labs Bolt T-Shirt
  3. Click "Add to cart" on Sauce Labs Fleece Jacket
- Expected Result: Both products are added and the cart count increases
- Actual Result: The products are not added
- Severity: High
- Priority: High
- Screenshot:<img width="1915" height="975" alt="image" src="https://github.com/user-attachments/assets/30df2f6c-1cc9-4600-985f-86c3c1fa19cc" />


### BUG04: "Remove" button does not work for problem_user
- Browser/Device: Chrome, Windows 11
- Precondition: Logged in as "problem_user", Sauce Labs Backpack is added to the cart
- Steps:
  1. Open the Products page
  2. Click "Remove" on Sauce Labs Backpack
- Expected Result: Product is removed and the cart count decreases
- Actual Result: Product stays in the cart and the count does not change
- Severity: High
- Priority: High
- Screenshot:<img width="1915" height="975" alt="image" src="https://github.com/user-attachments/assets/aef1042b-5409-49fe-b36b-7415d0223904" />

## OUTCOMES
- Manual, functional, and exploratory testing on a demo e-commerce flow
- Writing clear test cases (preconditions, steps, expected vs. actual results)
- Reporting bugs with reproducible steps, cropped screenshots, severity, and priority

## Note
`saucedemo.com` is a public demo site built for testing practice. The `problem_user` account intentionally contains defects used here for bug reporting practice.


