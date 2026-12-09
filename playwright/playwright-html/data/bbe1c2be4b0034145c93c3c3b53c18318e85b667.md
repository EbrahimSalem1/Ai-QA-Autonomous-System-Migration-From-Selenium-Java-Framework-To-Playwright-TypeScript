# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: .features-gen/features/wishlist.feature.spec.js >> Wish list >> Remove a product from the wish list
- Location: .features-gen/features/wishlist.feature.spec.js:13:7

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: locator('#wishlist tbody tr').filter({ has: getByRole('link', { name: 'HTC Touch HD', exact: true }) })
Expected: visible
Timeout: 15000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" locator('#wishlist tbody tr').filter({ has: getByRole('link', { name: 'HTC Touch HD', exact: true }) }) with timeout 15000ms
  - waiting for locator('#wishlist tbody tr').filter({ has: getByRole('link', { name: 'HTC Touch HD', exact: true }) })

```

```yaml
- navigation:
  - list:
    - listitem:
      - button "$ Currency":
        - strong: $
        - text: Currency
    - listitem
  - list:
    - listitem:
      - link "123456789":
        - /url: http://localhost:8080/index.php?route=information/contact&language=en-gb
    - listitem:
      - button "My Account"
    - listitem:
      - link "Wish List (0)":
        - /url: http://localhost:8080/index.php?route=account/wishlist&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - listitem:
      - link "Shopping Cart":
        - /url: http://localhost:8080/index.php?route=checkout/cart&language=en-gb
    - listitem:
      - link "Checkout":
        - /url: http://localhost:8080/index.php?route=checkout/checkout&language=en-gb
- banner:
  - link "Your Store":
    - /url: http://localhost:8080/index.php?route=common/home&language=en-gb
    - img "Your Store"
  - textbox "Search"
  - button
  - button "0 item(s) - $0.00"
- main:
  - navigation:
    - list:
      - listitem:
        - link "Desktops":
          - /url: http://localhost:8080/index.php?route=product/category&language=en-gb&path=20
      - listitem:
        - link "Laptops & Notebooks":
          - /url: http://localhost:8080/index.php?route=product/category&language=en-gb&path=18
      - listitem:
        - link "Components":
          - /url: http://localhost:8080/index.php?route=product/category&language=en-gb&path=25
      - listitem:
        - link "Tablets":
          - /url: http://localhost:8080/index.php?route=product/category&language=en-gb&path=57
      - listitem:
        - link "Software":
          - /url: http://localhost:8080/index.php?route=product/category&language=en-gb&path=17
      - listitem:
        - link "Phones & PDAs":
          - /url: http://localhost:8080/index.php?route=product/category&language=en-gb&path=24
      - listitem:
        - link "Cameras":
          - /url: http://localhost:8080/index.php?route=product/category&language=en-gb&path=33
      - listitem:
        - link "MP3 Players":
          - /url: http://localhost:8080/index.php?route=product/category&language=en-gb&path=34
  - list:
    - listitem:
      - link:
        - /url: http://localhost:8080/index.php?route=common/home&language=en-gb
    - listitem:
      - link "Account":
        - /url: http://localhost:8080/index.php?route=account/account&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - listitem:
      - link "My Wishlist":
        - /url: http://localhost:8080/index.php?route=account/wishlist&language=en-gb&customer_token=560faac4640e50dd970b04248e
  - heading "My Wishlist" [level=1]
  - paragraph: Your wish list is empty.
  - link "Continue":
    - /url: http://localhost:8080/index.php?route=account/account&language=en-gb&customer_token=560faac4640e50dd970b04248e
  - complementary:
    - link "My Account":
      - /url: http://localhost:8080/index.php?route=account/account&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - link "Edit Account":
      - /url: http://localhost:8080/index.php?route=account/edit&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - link "Password":
      - /url: http://localhost:8080/index.php?route=account/password&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - link "Payment Methods":
      - /url: http://localhost:8080/index.php?route=account/payment_method&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - link "Address Book":
      - /url: http://localhost:8080/index.php?route=account/address&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - link "Wish List":
      - /url: http://localhost:8080/index.php?route=account/wishlist&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - link "Order History":
      - /url: http://localhost:8080/index.php?route=account/order&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - link "Downloads":
      - /url: http://localhost:8080/index.php?route=account/download&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - link "Subscriptions":
      - /url: http://localhost:8080/index.php?route=account/subscription&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - link "Reward Points":
      - /url: http://localhost:8080/index.php?route=account/reward&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - link "Returns":
      - /url: http://localhost:8080/index.php?route=account/returns&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - link "Transactions":
      - /url: http://localhost:8080/index.php?route=account/transaction&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - link "Newsletter":
      - /url: http://localhost:8080/index.php?route=account/newsletter&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - link "Logout":
      - /url: http://localhost:8080/index.php?route=account/logout&language=en-gb
- contentinfo:
  - heading "Information" [level=5]
  - list:
    - listitem:
      - link "Terms & Conditions":
        - /url: http://localhost:8080/index.php?route=information/information&language=en-gb&information_id=2
    - listitem:
      - link "Delivery Information":
        - /url: http://localhost:8080/index.php?route=information/information&language=en-gb&information_id=4
    - listitem:
      - link "About Us":
        - /url: http://localhost:8080/index.php?route=information/information&language=en-gb&information_id=1
    - listitem:
      - link "Privacy Policy":
        - /url: http://localhost:8080/index.php?route=information/information&language=en-gb&information_id=3
  - heading "Customer Service" [level=5]
  - list:
    - listitem:
      - link "Contact Us":
        - /url: http://localhost:8080/index.php?route=information/contact&language=en-gb
    - listitem:
      - link "Returns":
        - /url: http://localhost:8080/index.php?route=account/returns.add&language=en-gb
    - listitem:
      - link "Site Map":
        - /url: http://localhost:8080/index.php?route=information/sitemap&language=en-gb
  - heading "Extras" [level=5]
  - list:
    - listitem:
      - link "Brands":
        - /url: http://localhost:8080/index.php?route=product/manufacturer&language=en-gb
    - listitem:
      - link "Affiliate":
        - /url: http://localhost:8080/index.php?route=account/affiliate&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - listitem:
      - link "Specials":
        - /url: http://localhost:8080/index.php?route=product/special&language=en-gb&customer_token=560faac4640e50dd970b04248e
  - heading "My Account" [level=5]
  - list:
    - listitem:
      - link "My Account":
        - /url: http://localhost:8080/index.php?route=account/account&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - listitem:
      - link "Order History":
        - /url: http://localhost:8080/index.php?route=account/order&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - listitem:
      - link "Wish List":
        - /url: http://localhost:8080/index.php?route=account/wishlist&language=en-gb&customer_token=560faac4640e50dd970b04248e
    - listitem:
      - link "Newsletter":
        - /url: http://localhost:8080/index.php?route=account/newsletter&language=en-gb&customer_token=560faac4640e50dd970b04248e
  - separator
  - paragraph:
    - text: Powered By
    - link "OpenCart":
      - /url: https://www.opencart.com
    - text: Your Store © 2026
```

# Test source

```ts
  1  | import { expect, Given, Then, When } from '../fixtures/fixtures';
  2  | 
  3  | /** The session comes from storageState (project "chromium-auth"); this step proves it is valid. */
  4  | Given('I am logged in', async ({ accountPage }) => {
  5  |   await accountPage.open();
  6  |   await expect(accountPage.heading, 'the @auth storage state should open My Account').toHaveText('My Account');
  7  | });
  8  | 
  9  | Given('I am not logged in', async ({ context, homePage }) => {
  10 |   await context.clearCookies();
  11 |   await homePage.open();
  12 | });
  13 | 
  14 | When('I add {string} to my wish list', async ({ shopper }, product: string) => {
  15 |   await shopper.addToWishList(product);
  16 | });
  17 | 
  18 | Given('{string} is in my wish list', async ({ shopper, wishlistPage }, product: string) => {
  19 |   await shopper.addToWishList(product);
  20 |   await wishlistPage.open();
> 21 |   await expect(wishlistPage.row(product)).toBeVisible();
     |                                           ^ Error: expect(locator).toBeVisible() failed
  22 | });
  23 | 
  24 | Then('my wish list contains {string}', async ({ wishlistPage }, product: string) => {
  25 |   await wishlistPage.open();
  26 |   await expect(wishlistPage.row(product)).toBeVisible();
  27 | });
  28 | 
  29 | When('I remove {string} from my wish list', async ({ wishlistPage }, product: string) => {
  30 |   await wishlistPage.open();
  31 |   await wishlistPage.remove(product);
  32 | });
  33 | 
  34 | Then('my wish list does not contain {string}', async ({ wishlistPage }, product: string) => {
  35 |   await wishlistPage.open();
  36 |   await expect(wishlistPage.row(product)).toHaveCount(0);
  37 | });
  38 | 
```