# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: .features-gen/features/checkout.feature.spec.js >> Checkout >> Guest checkout places an order
- Location: .features-gen/features/checkout.feature.spec.js:6:7

# Error details

```
Error: OpenCart rejected payment_method.save: "Payment method required!"
```

# Page snapshot

```yaml
- generic [active]:
  - generic [ref=f4e1]:
    - generic [ref=f4e2]:
      - generic [ref=f4e3]:
        - text: Payment method required!
        - button [ref=f4e5] [cursor=pointer]
      - generic [ref=f4e6]:
        - text: "Success: You have changed shipping method!"
        - button [ref=f4e8] [cursor=pointer]
      - generic [ref=f4e9]:
        - text: "Success: Your guest account information has been saved!"
        - button [ref=f4e11] [cursor=pointer]
    - navigation [ref=f4e12]:
      - generic [ref=f4e14]:
        - list [ref=f4e16]:
          - listitem [ref=f4e17]:
            - button [ref=f4e20] [cursor=pointer]:
              - strong [ref=f4e21]: $
              - text: Currency
          - listitem
        - list [ref=f4e24]:
          - listitem [ref=f4e25]:
            - link "123456789" [ref=f4e26] [cursor=pointer]:
              - /url: http://localhost:8080/index.php?route=information/contact&language=en-gb
          - listitem [ref=f4e28]:
            - button "My Account" [ref=f4e30] [cursor=pointer]
          - listitem [ref=f4e33]:
            - link "Wish List (0)" [ref=f4e34] [cursor=pointer]:
              - /url: http://localhost:8080/index.php?route=account/wishlist&language=en-gb
          - listitem [ref=f4e36]:
            - link "Shopping Cart" [ref=f4e37] [cursor=pointer]:
              - /url: http://localhost:8080/index.php?route=checkout/cart&language=en-gb
          - listitem [ref=f4e39]:
            - link "Checkout" [ref=f4e40] [cursor=pointer]:
              - /url: http://localhost:8080/index.php?route=checkout/checkout&language=en-gb
    - banner [ref=f4e42]:
      - generic [ref=f4e44]:
        - link [ref=f4e47] [cursor=pointer]:
          - /url: http://localhost:8080/index.php?route=common/home&language=en-gb
          - img "Your Store" [ref=f4e48]
        - generic [ref=f4e50]:
          - textbox "Search" [ref=f4e51]
          - button [ref=f4e52] [cursor=pointer]
        - button "1 item(s) - $131.20" [ref=f4e56] [cursor=pointer]
    - main [ref=f4e58]:
      - navigation [ref=f4e60]:
        - list [ref=f4e62]:
          - listitem [ref=f4e63]:
            - link "Desktops" [ref=f4e64] [cursor=pointer]:
              - /url: http://localhost:8080/index.php?route=product/category&language=en-gb&path=20
          - listitem [ref=f4e65]:
            - link "Laptops & Notebooks" [ref=f4e66] [cursor=pointer]:
              - /url: http://localhost:8080/index.php?route=product/category&language=en-gb&path=18
          - listitem [ref=f4e67]:
            - link "Components" [ref=f4e68] [cursor=pointer]:
              - /url: http://localhost:8080/index.php?route=product/category&language=en-gb&path=25
          - listitem [ref=f4e69]:
            - link "Tablets" [ref=f4e70] [cursor=pointer]:
              - /url: http://localhost:8080/index.php?route=product/category&language=en-gb&path=57
          - listitem [ref=f4e71]:
            - link "Software" [ref=f4e72] [cursor=pointer]:
              - /url: http://localhost:8080/index.php?route=product/category&language=en-gb&path=17
          - listitem [ref=f4e73]:
            - link "Phones & PDAs" [ref=f4e74] [cursor=pointer]:
              - /url: http://localhost:8080/index.php?route=product/category&language=en-gb&path=24
          - listitem [ref=f4e75]:
            - link "Cameras" [ref=f4e76] [cursor=pointer]:
              - /url: http://localhost:8080/index.php?route=product/category&language=en-gb&path=33
          - listitem [ref=f4e77]:
            - link "MP3 Players" [ref=f4e78] [cursor=pointer]:
              - /url: http://localhost:8080/index.php?route=product/category&language=en-gb&path=34
      - generic [ref=f4e79]:
        - list [ref=f4e80]:
          - listitem [ref=f4e81]:
            - link [ref=f4e82] [cursor=pointer]:
              - /url: http://localhost:8080/index.php?route=common/home&language=en-gb
          - listitem [ref=f4e84]:
            - link "Shopping Cart" [ref=f4e85] [cursor=pointer]:
              - /url: http://localhost:8080/index.php?route=checkout/cart&language=en-gb
          - listitem [ref=f4e86]:
            - link "Checkout" [ref=f4e87] [cursor=pointer]:
              - /url: http://localhost:8080/index.php?route=checkout/checkout&language=en-gb
        - generic [ref=f4e89]:
          - heading "Checkout" [level=1] [ref=f4e90]
          - generic [ref=f4e91]:
            - generic [ref=f4e94]:
              - paragraph [ref=f4e95]:
                - text: If you already have an account with us, please login at the
                - link [ref=f4e96] [cursor=pointer]:
                  - /url: http://localhost:8080/index.php?route=account/login&language=en-gb&redirect=http%3A%2F%2Flocalhost%3A8080%2Findex.php?route%3Dcheckout%2Fcheckout%26language%3Den-gb
                  - strong [ref=f4e97]: login page
                - text: .
              - group "Your Personal Details" [ref=f4e98]:
                - generic [ref=f4e101]:
                  - generic [ref=f4e102]:
                    - radio "Register Account" [ref=f4e103]
                    - generic [ref=f4e104]: Register Account
                  - generic [ref=f4e105]:
                    - radio "Guest Checkout" [checked] [ref=f4e106]
                    - generic [ref=f4e107]: Guest Checkout
                - generic [ref=f4e108]:
                  - generic [ref=f4e109]:
                    - generic [ref=f4e110]: "* First Name"
                    - textbox "* First Name" [ref=f4e111]:
                      - /placeholder: First Name
                      - text: Assunta
                  - generic [ref=f4e112]:
                    - generic [ref=f4e113]: "* Last Name"
                    - textbox "* Last Name" [ref=f4e114]:
                      - /placeholder: Last Name
                      - text: Schmidt
                  - generic [ref=f4e115]:
                    - generic [ref=f4e116]: "* E-Mail"
                    - textbox "* E-Mail" [ref=f4e117]:
                      - /placeholder: E-Mail
                      - text: qa.assunta.b13dyoqw@example.com
              - group "Shipping Address" [ref=f4e118]:
                - generic [ref=f4e120]:
                  - generic [ref=f4e121]:
                    - generic [ref=f4e122]: Company
                    - textbox "Company" [ref=f4e123]
                  - generic [ref=f4e124]:
                    - generic [ref=f4e125]: "* Address 1"
                    - textbox "* Address 1" [ref=f4e126]:
                      - /placeholder: Address 1
                      - text: 2 Swift Way
                  - generic [ref=f4e127]:
                    - generic [ref=f4e128]: Address 2
                    - textbox "Address 2" [ref=f4e129]
                  - generic [ref=f4e130]:
                    - generic [ref=f4e131]: "* City"
                    - textbox "* City" [ref=f4e132]:
                      - /placeholder: City
                      - text: Nolanwood
                  - generic [ref=f4e133]:
                    - generic [ref=f4e134]: "* Post Code"
                    - textbox "* Post Code" [ref=f4e135]:
                      - /placeholder: Post Code
                      - text: SW1A 1AA
                  - generic [ref=f4e136]:
                    - generic [ref=f4e137]: "* Country"
                    - combobox "* Country" [ref=f4e138]:
                      - option "--- Please Select ---"
                      - option "Aaland Islands"
                      - option "Afghanistan"
                      - option "Albania"
                      - option "Algeria"
                      - option "American Samoa"
                      - option "Andorra"
                      - option "Angola"
                      - option "Anguilla"
                      - option "Antarctica"
                      - option "Antigua and Barbuda"
                      - option "Argentina"
                      - option "Armenia"
                      - option "Aruba"
                      - option "Ascension Island (British)"
                      - option "Australia"
                      - option "Austria"
                      - option "Azerbaijan"
                      - option "Bahrain"
                      - option "Bangladesh"
                      - option "Barbados"
                      - option "Belarus"
                      - option "Belgium"
                      - option "Belize"
                      - option "Benin"
                      - option "Bermuda"
                      - option "Bhutan"
                      - option "Bolivia"
                      - option "Bonaire, Sint Eustatius and Saba"
                      - option "Bosnia and Herzegovina"
                      - option "Botswana"
                      - option "Bouvet Island"
                      - option "Brazil"
                      - option "British Indian Ocean Territory"
                      - option "Brunei"
                      - option "Bulgaria"
                      - option "Burkina Faso"
                      - option "Burundi"
                      - option "Cambodia"
                      - option "Cameroon"
                      - option "Canada"
                      - option "Canary Islands"
                      - option "Cape Verde"
                      - option "Cayman Islands"
                      - option "Central African Republic"
                      - option "Chad"
                      - option "Chile"
                      - option "China"
                      - option "Christmas Island"
                      - option "Cocos (Keeling) Islands"
                      - option "Colombia"
                      - option "Comoros"
                      - option "Congo"
                      - option "Cook Islands"
                      - option "Costa Rica"
                      - option "Cote D'Ivoire"
                      - option "Croatia"
                      - option "Cuba"
                      - option "Curacao"
                      - option "Cyprus"
                      - option "Czech Republic"
                      - option "Democratic Republic of the Congo"
                      - option "Denmark"
                      - option "Djibouti"
                      - option "Dominica"
                      - option "Dominican Republic"
                      - option "Ecuador"
                      - option "Egypt"
                      - option "El Salvador"
                      - option "Equatorial Guinea"
                      - option "Eritrea"
                      - option "Estonia"
                      - option "Eswatini"
                      - option "Ethiopia"
                      - option "Falkland Islands (Malvinas)"
                      - option "Faroe Islands"
                      - option "Fiji"
                      - option "Finland"
                      - option "France, Metropolitan"
                      - option "French Guiana"
                      - option "French Polynesia"
                      - option "French Southern Territories"
                      - option "Gabon"
                      - option "Georgia"
                      - option "Germany"
                      - option "Ghana"
                      - option "Gibraltar"
                      - option "Greece"
                      - option "Greenland"
                      - option "Grenada"
                      - option "Guadeloupe"
                      - option "Guam"
                      - option "Guatemala"
                      - option "Guernsey"
                      - option "Guinea"
                      - option "Guinea-Bissau"
                      - option "Guyana"
                      - option "Haiti"
                      - option "Heard and Mc Donald Islands"
                      - option "Honduras"
                      - option "Hong Kong"
                      - option "Hungary"
                      - option "Iceland"
                      - option "India"
                      - option "Indonesia"
                      - option "Iran (Islamic Republic of)"
                      - option "Iraq"
                      - option "Ireland"
                      - option "Isle of Man"
                      - option "Israel"
                      - option "Italy"
                      - option "Jamaica"
                      - option "Japan"
                      - option "Jersey"
                      - option "Jordan"
                      - option "Kazakhstan"
                      - option "Kenya"
                      - option "Kiribati"
                      - option "Kosovo, Republic of"
                      - option "Kuwait"
                      - option "Kyrgyzstan"
                      - option "Lao People's Democratic Republic (the)"
                      - option "Latvia"
                      - option "Lebanon"
                      - option "Lesotho"
                      - option "Liberia"
                      - option "Libya"
                      - option "Liechtenstein"
                      - option "Lithuania"
                      - option "Luxembourg"
                      - option "Macau"
                      - option "Madagascar"
                      - option "Malawi"
                      - option "Malaysia"
                      - option "Maldives"
                      - option "Mali"
                      - option "Malta"
                      - option "Marshall Islands"
                      - option "Martinique"
                      - option "Mauritania"
                      - option "Mauritius"
                      - option "Mayotte"
                      - option "Mexico"
                      - option "Micronesia, Federated States of"
                      - option "Moldova, Republic of"
                      - option "Monaco"
                      - option "Mongolia"
                      - option "Montenegro"
                      - option "Montserrat"
                      - option "Morocco"
                      - option "Mozambique"
                      - option "Myanmar"
                      - option "Namibia"
                      - option "Nauru"
                      - option "Nepal"
                      - option "Netherlands"
                      - option "Netherlands Antilles"
                      - option "New Caledonia"
                      - option "New Zealand"
                      - option "Nicaragua"
                      - option "Niger"
                      - option "Nigeria"
                      - option "Niue"
                      - option "Norfolk Island"
                      - option "North Korea"
                      - option "North Macedonia"
                      - option "Northern Mariana Islands"
                      - option "Norway"
                      - option "Occupied Palestinian Territory"
                      - option "Oman"
                      - option "Pakistan"
                      - option "Palau"
                      - option "Panama"
                      - option "Papua New Guinea"
                      - option "Paraguay"
                      - option "Peru"
                      - option "Philippines"
                      - option "Pitcairn"
                      - option "Poland"
                      - option "Portugal"
                      - option "Puerto Rico"
                      - option "Qatar"
                      - option "Republic of Türkiye"
                      - option "Reunion"
                      - option "Romania"
                      - option "Russian Federation (the)"
                      - option "Rwanda"
                      - option "Saint Kitts and Nevis"
                      - option "Saint Lucia"
                      - option "Saint Vincent and the Grenadines"
                      - option "Samoa"
                      - option "San Marino"
                      - option "Sao Tome and Principe"
                      - option "Saudi Arabia"
                      - option "Senegal"
                      - option "Serbia"
                      - option "Seychelles"
                      - option "Sierra Leone"
                      - option "Singapore"
                      - option "Slovak Republic"
                      - option "Slovenia"
                      - option "Solomon Islands"
                      - option "Somalia"
                      - option "South Africa"
                      - option "South Georgia & South Sandwich Islands"
                      - option "South Korea"
                      - option "South Sudan"
                      - option "Spain"
                      - option "Sri Lanka"
                      - option "St. Barthelemy"
                      - option "St. Helena"
                      - option "St. Martin (French part)"
                      - option "St. Pierre and Miquelon"
                      - option "Sudan"
                      - option "Suriname"
                      - option "Svalbard and Jan Mayen Islands"
                      - option "Sweden"
                      - option "Switzerland"
                      - option "Syrian Arab Republic"
                      - option "Taiwan"
                      - option "Tajikistan"
                      - option "Tanzania, United Republic of"
                      - option "Thailand"
                      - option "The Bahamas"
                      - option "The Gambia"
                      - option "Timor-Leste"
                      - option "Togo"
                      - option "Tokelau"
                      - option "Tonga"
                      - option "Trinidad and Tobago"
                      - option "Tristan da Cunha"
                      - option "Tunisia"
                      - option "Turkmenistan"
                      - option "Turks and Caicos Islands"
                      - option "Tuvalu"
                      - option "Uganda"
                      - option "Ukraine"
                      - option "United Arab Emirates"
                      - option "United Kingdom" [selected]
                      - option "United States"
                      - option "United States Minor Outlying Islands"
                      - option "Uruguay"
                      - option "Uzbekistan"
                      - option "Vanuatu"
                      - option "Vatican City State (Holy See)"
                      - option "Venezuela"
                      - option "Viet Nam"
                      - option "Virgin Islands (British)"
                      - option "Virgin Islands (U.S.)"
                      - option "Wallis and Futuna Islands"
                      - option "Western Sahara"
                      - option "Yemen"
                      - option "Zambia"
                      - option "Zimbabwe"
                  - generic [ref=f4e139]:
                    - generic [ref=f4e140]: "* Region / State"
                    - combobox "* Region / State" [ref=f4e141]:
                      - option "--- Please Select ---"
                      - option "Aberdeen" [selected]
                      - option "Aberdeenshire"
                      - option "Anglesey"
                      - option "Angus"
                      - option "Argyll and Bute"
                      - option "Bedfordshire"
                      - option "Berkshire"
                      - option "Blaenau Gwent"
                      - option "Bridgend"
                      - option "Bristol"
                      - option "Buckinghamshire"
                      - option "Caerphilly"
                      - option "Cambridgeshire"
                      - option "Cardiff"
                      - option "Carmarthenshire"
                      - option "Ceredigion"
                      - option "Cheshire"
                      - option "Clackmannanshire"
                      - option "Conwy"
                      - option "Cornwall"
                      - option "County Antrim"
                      - option "County Armagh"
                      - option "County Down"
                      - option "County Fermanagh"
                      - option "County Londonderry"
                      - option "County Tyrone"
                      - option "Cumbria"
                      - option "Denbighshire"
                      - option "Derbyshire"
                      - option "Devon"
                      - option "Dorset"
                      - option "Dumfries and Galloway"
                      - option "Dundee"
                      - option "Durham"
                      - option "East Ayrshire"
                      - option "East Dunbartonshire"
                      - option "East Lothian"
                      - option "East Renfrewshire"
                      - option "East Riding of Yorkshire"
                      - option "East Sussex"
                      - option "Edinburgh"
                      - option "Essex"
                      - option "Falkirk"
                      - option "Fife"
                      - option "Flintshire"
                      - option "Glasgow"
                      - option "Gloucestershire"
                      - option "Greater London"
                      - option "Greater Manchester"
                      - option "Gwynedd"
                      - option "Hampshire"
                      - option "Herefordshire"
                      - option "Hertfordshire"
                      - option "Highlands"
                      - option "Inverclyde"
                      - option "Isle of Wight"
                      - option "Kent"
                      - option "Lancashire"
                      - option "Leicestershire"
                      - option "Lincolnshire"
                      - option "Merseyside"
                      - option "Merthyr Tydfil"
                      - option "Midlothian"
                      - option "Monmouthshire"
                      - option "Moray"
                      - option "Neath Port Talbot"
                      - option "Newport"
                      - option "Norfolk"
                      - option "North Ayrshire"
                      - option "North Lanarkshire"
                      - option "North Yorkshire"
                      - option "Northamptonshire"
                      - option "Northumberland"
                      - option "Nottinghamshire"
                      - option "Orkney Islands"
                      - option "Oxfordshire"
                      - option "Pembrokeshire"
                      - option "Perth and Kinross"
                      - option "Powys"
                      - option "Renfrewshire"
                      - option "Rhondda Cynon Taff"
                      - option "Rutland"
                      - option "Scottish Borders"
                      - option "Shetland Islands"
                      - option "Shropshire"
                      - option "Somerset"
                      - option "South Ayrshire"
                      - option "South Lanarkshire"
                      - option "South Yorkshire"
                      - option "Staffordshire"
                      - option "Stirling"
                      - option "Suffolk"
                      - option "Surrey"
                      - option "Swansea"
                      - option "Torfaen"
                      - option "Tyne and Wear"
                      - option "Vale of Glamorgan"
                      - option "Warwickshire"
                      - option "West Dunbartonshire"
                      - option "West Lothian"
                      - option "West Midlands"
                      - option "West Sussex"
                      - option "West Yorkshire"
                      - option "Western Isles"
                      - option "Wiltshire"
                      - option "Worcestershire"
                      - option "Wrexham"
              - generic [ref=f4e142]: "*"
              - generic [ref=f4e144]:
                - generic [ref=f4e145]:
                  - generic [ref=f4e146]: I wish to subscribe to the Your Store newsletter.
                  - checkbox "I wish to subscribe to the Your Store newsletter." [ref=f4e147]
                - button "Continue" [ref=f4e148] [cursor=pointer]
            - generic [ref=f4e149]:
              - group "Shipping Method" [ref=f4e151]:
                - generic [ref=f4e153]:
                  - textbox "Choose shipping method..." [ref=f4e156]: Flat Shipping Rate - $8.00
                  - button "Choose" [ref=f4e157] [cursor=pointer]
              - generic [ref=f4e158]:
                - group "Payment Method" [ref=f4e159]:
                  - generic [ref=f4e161]:
                    - textbox "Choose payment method..." [ref=f4e164]
                    - button "Choose" [ref=f4e165] [cursor=pointer]
                - generic [ref=f4e166]:
                  - strong [ref=f4e168]: Add Comments About Your Order
                  - textbox "Add Comments About Your Order" [ref=f4e169]
                - generic [ref=f4e170]:
                  - generic [ref=f4e171]:
                    - text: I have read and agree to the
                    - link "Terms & Conditions" [ref=f4e172] [cursor=pointer]:
                      - /url: http://localhost:8080/index.php?route=information/information.info&language=en-gb&information_id=2
                  - checkbox "I have read and agree to the Terms & Conditions" [checked] [ref=f4e173]
              - generic [ref=f4e174]:
                - table [ref=f4e176]:
                  - rowgroup [ref=f4e177]:
                    - row [ref=f4e178]:
                      - columnheader "Product" [ref=f4e179]
                      - columnheader "Total" [ref=f4e180]
                  - rowgroup [ref=f4e181]:
                    - row [ref=f4e182]:
                      - cell [ref=f4e183]:
                        - text: 1x
                        - link "iPhone" [ref=f4e184] [cursor=pointer]:
                          - /url: http://localhost:8080/index.php?route=product/product&language=en-gb&product_id=40
                        - list [ref=f4e185]:
                          - listitem [ref=f4e186]: "- Model: product 11"
                      - cell "$123.20" [ref=f4e187]
                  - rowgroup [ref=f4e188]:
                    - row [ref=f4e189]:
                      - cell [ref=f4e190]:
                        - strong [ref=f4e191]: Sub-Total
                      - cell "$101.00" [ref=f4e192]
                    - row [ref=f4e193]:
                      - cell [ref=f4e194]:
                        - strong [ref=f4e195]: Flat Shipping Rate
                      - cell "$5.00" [ref=f4e196]
                    - row [ref=f4e197]:
                      - cell [ref=f4e198]:
                        - strong [ref=f4e199]: Eco Tax (-2.00)
                      - cell "$4.00" [ref=f4e200]
                    - row [ref=f4e201]:
                      - cell [ref=f4e202]:
                        - strong [ref=f4e203]: VAT (20%)
                      - cell "$21.20" [ref=f4e204]
                    - row [ref=f4e205]:
                      - cell [ref=f4e206]:
                        - strong [ref=f4e207]: Total
                      - cell "$131.20" [ref=f4e208]
                - generic [ref=f4e210]:
                  - button "Confirm Order" [disabled]
    - contentinfo [ref=f4e211]:
      - generic [ref=f4e212]:
        - generic [ref=f4e213]:
          - generic [ref=f4e214]:
            - heading "Information" [level=5] [ref=f4e215]
            - list [ref=f4e216]:
              - listitem [ref=f4e217]:
                - link "Terms & Conditions" [ref=f4e218] [cursor=pointer]:
                  - /url: http://localhost:8080/index.php?route=information/information&language=en-gb&information_id=2
              - listitem [ref=f4e219]:
                - link "Delivery Information" [ref=f4e220] [cursor=pointer]:
                  - /url: http://localhost:8080/index.php?route=information/information&language=en-gb&information_id=4
              - listitem [ref=f4e221]:
                - link "About Us" [ref=f4e222] [cursor=pointer]:
                  - /url: http://localhost:8080/index.php?route=information/information&language=en-gb&information_id=1
              - listitem [ref=f4e223]:
                - link "Privacy Policy" [ref=f4e224] [cursor=pointer]:
                  - /url: http://localhost:8080/index.php?route=information/information&language=en-gb&information_id=3
          - generic [ref=f4e225]:
            - heading "Customer Service" [level=5] [ref=f4e226]
            - list [ref=f4e227]:
              - listitem [ref=f4e228]:
                - link "Contact Us" [ref=f4e229] [cursor=pointer]:
                  - /url: http://localhost:8080/index.php?route=information/contact&language=en-gb
              - listitem [ref=f4e230]:
                - link "Returns" [ref=f4e231] [cursor=pointer]:
                  - /url: http://localhost:8080/index.php?route=account/returns.add&language=en-gb
              - listitem [ref=f4e232]:
                - link "Site Map" [ref=f4e233] [cursor=pointer]:
                  - /url: http://localhost:8080/index.php?route=information/sitemap&language=en-gb
          - generic [ref=f4e234]:
            - heading "Extras" [level=5] [ref=f4e235]
            - list [ref=f4e236]:
              - listitem [ref=f4e237]:
                - link "Brands" [ref=f4e238] [cursor=pointer]:
                  - /url: http://localhost:8080/index.php?route=product/manufacturer&language=en-gb
              - listitem [ref=f4e239]:
                - link "Affiliate" [ref=f4e240] [cursor=pointer]:
                  - /url: http://localhost:8080/index.php?route=account/affiliate&language=en-gb
              - listitem [ref=f4e241]:
                - link "Specials" [ref=f4e242] [cursor=pointer]:
                  - /url: http://localhost:8080/index.php?route=product/special&language=en-gb
          - generic [ref=f4e243]:
            - heading "My Account" [level=5] [ref=f4e244]
            - list [ref=f4e245]:
              - listitem [ref=f4e246]:
                - link "My Account" [ref=f4e247] [cursor=pointer]:
                  - /url: http://localhost:8080/index.php?route=account/account&language=en-gb
              - listitem [ref=f4e248]:
                - link "Order History" [ref=f4e249] [cursor=pointer]:
                  - /url: http://localhost:8080/index.php?route=account/order&language=en-gb
              - listitem [ref=f4e250]:
                - link "Wish List" [ref=f4e251] [cursor=pointer]:
                  - /url: http://localhost:8080/index.php?route=account/wishlist&language=en-gb
              - listitem [ref=f4e252]:
                - link "Newsletter" [ref=f4e253] [cursor=pointer]:
                  - /url: http://localhost:8080/index.php?route=account/newsletter&language=en-gb
        - separator [ref=f4e254]
        - paragraph [ref=f4e255]:
          - text: Powered By
          - link "OpenCart" [ref=f4e256] [cursor=pointer]:
            - /url: https://www.opencart.com
          - text: Your Store © 2026
  - dialog [ref=f4e257]:
    - generic [ref=f4e258]:
      - generic [ref=f4e259]:
        - heading "Payment method options" [level=5] [ref=f4e260]
        - button [ref=f4e262] [cursor=pointer]
      - generic [ref=f4e264]:
        - paragraph [ref=f4e265]: Please select the preferred payment method to use for this order.
        - paragraph [ref=f4e266]:
          - strong [ref=f4e267]: Cash On Delivery
        - generic [ref=f4e268]:
          - radio "Cash On Delivery" [checked] [ref=f4e269]
          - generic [ref=f4e270]: Cash On Delivery
        - button "Continue" [ref=f4e272] [cursor=pointer]
```

# Test source

```ts
  35  |     this.continueButton = page.locator('#button-register');
  36  |     this.guestDetailsSaved = page
  37  |       .locator('#alert .alert-success')
  38  |       .filter({ hasText: 'guest account information has been saved' });
  39  |     this.shippingMethodsButton = page.locator('#button-shipping-methods');
  40  |     this.shippingModal = page.locator('#modal-shipping');
  41  |     this.selectedShippingMethod = page.locator('#input-shipping-method');
  42  |     this.paymentMethodsButton = page.locator('#button-payment-methods');
  43  |     this.paymentModal = page.locator('#modal-payment');
  44  |     this.selectedPaymentMethod = page.locator('#input-payment-method');
  45  |     this.agreeTerms = page.locator('#input-checkout-agree');
  46  |     // Rendered disabled (without an id) until shipping, payment and terms are complete, then as #button-confirm.
  47  |     this.confirmButton = page.locator('#checkout-confirm').getByRole('button', { name: 'Confirm Order' });
  48  |   }
  49  | 
  50  |   async open(): Promise<void> {
  51  |     await this.openRoute('checkout/checkout');
  52  |   }
  53  | 
  54  |   async checkoutAsGuest(customer: Customer, address: Address): Promise<void> {
  55  |     await this.guestOption.check();
  56  |     await this.firstName.fill(customer.firstName);
  57  |     await this.lastName.fill(customer.lastName);
  58  |     await this.email.fill(customer.email);
  59  |     if (await this.telephone.isVisible()) {
  60  |       await this.telephone.fill(customer.telephone);
  61  |     }
  62  |     // Payment address is a store setting; shipping address appears when the cart needs shipping.
  63  |     await this.fillAddressIfShown('payment', customer, address);
  64  |     await this.fillAddressIfShown('shipping', customer, address);
  65  |     await this.continueButton.click();
  66  |     await this.guestDetailsSaved.waitFor();
  67  |     await this.settle();
  68  |   }
  69  | 
  70  |   /**
  71  |    * After every save OpenCart reloads the other checkout sections in parallel. Its database session is not
  72  |    * locked, so starting the next save while those reloads are in flight can lose session data. Waiting for
  73  |    * the network to go quiet is the documented exception to the "no networkidle" rule for this page.
  74  |    */
  75  |   private async settle(): Promise<void> {
  76  |     // eslint-disable-next-line playwright/no-networkidle -- see the comment above: OpenCart session race
  77  |     await this.page.waitForLoadState('networkidle');
  78  |   }
  79  | 
  80  |   private async fillAddressIfShown(type: AddressType, customer: Customer, address: Address): Promise<void> {
  81  |     const field = (name: string): Locator => this.page.locator(`#input-${type}-${name}`);
  82  |     if (!(await field('address-1').isVisible())) {
  83  |       return;
  84  |     }
  85  |     if (await field('firstname').isVisible()) {
  86  |       await field('firstname').fill(customer.firstName);
  87  |       await field('lastname').fill(customer.lastName);
  88  |     }
  89  |     await field('address-1').fill(address.address1);
  90  |     await field('city').fill(address.city);
  91  |     await field('postcode').fill(address.postcode);
  92  |     await field('country').selectOption({ label: address.country });
  93  |     // Regions are loaded by AJAX after the country changes: wait for real options, then pick the first.
  94  |     const zone = field('zone');
  95  |     await zone.locator('option[value]:not([value=""])').first().waitFor({ state: 'attached' });
  96  |     const firstZone = await zone.locator('option[value]:not([value=""])').first().getAttribute('value');
  97  |     await zone.selectOption(firstZone ?? '');
  98  |   }
  99  | 
  100 |   async chooseShippingMethod(name: string): Promise<void> {
  101 |     await this.shippingMethodsButton.click();
  102 |     await this.chooseInModal(this.shippingModal, name, '#button-shipping-method');
  103 |     await this.waitForValue('#input-shipping-method');
  104 |   }
  105 | 
  106 |   async choosePaymentMethod(name: string): Promise<void> {
  107 |     await this.paymentMethodsButton.click();
  108 |     await this.chooseInModal(this.paymentModal, name, '#button-payment-method');
  109 |     await this.waitForValue('#input-payment-method');
  110 |   }
  111 | 
  112 |   /** The chosen method is written into a read-only input by jQuery (`.val()`), so poll the DOM property. */
  113 |   private async waitForValue(selector: string): Promise<void> {
  114 |     await this.page.waitForFunction(
  115 |       (sel) => ((document.querySelector(sel) as HTMLInputElement | null)?.value ?? '') !== '',
  116 |       selector,
  117 |     );
  118 |   }
  119 | 
  120 |   /**
  121 |    * The options are fetched by AJAX into a Bootstrap modal: wait for the option itself, then submit and
  122 |    * wait for the save response (requests are queued by OpenCart's AJAX chain, so a click alone is not enough).
  123 |    */
  124 |   private async chooseInModal(modal: Locator, optionLabel: string, continueSelector: string): Promise<void> {
  125 |     const option = modal.getByLabel(optionLabel, { exact: false });
  126 |     await option.waitFor();
  127 |     await option.check({ force: true });
  128 |     const saveRoute = continueSelector.includes('shipping') ? 'shipping_method.save' : 'payment_method.save';
  129 |     const [response] = await Promise.all([
  130 |       this.page.waitForResponse((r) => r.url().includes(saveRoute) && r.request().method() === 'POST'),
  131 |       modal.locator(continueSelector).click(),
  132 |     ]);
  133 |     const body = (await response.json().catch(() => ({}))) as { error?: unknown };
  134 |     if (body.error) {
> 135 |       throw new Error(`OpenCart rejected ${saveRoute}: ${JSON.stringify(body.error)}`);
      |             ^ Error: OpenCart rejected payment_method.save: "Payment method required!"
  136 |     }
  137 |     await modal.waitFor({ state: 'hidden' });
  138 |     await this.settle();
  139 |   }
  140 | 
  141 |   /** Shown only when the store assigns a Terms page to checkout (demo.opencart.com and the CI store do). */
  142 |   async agreeToTerms(): Promise<void> {
  143 |     await Promise.all([
  144 |       this.page.waitForResponse((r) => r.url().includes('payment_method.agree')),
  145 |       this.agreeTerms.setChecked(true, { force: true }),
  146 |     ]);
  147 |     await this.settle();
  148 |   }
  149 | 
  150 |   async confirmOrder(): Promise<void> {
  151 |     await this.confirmButton.click();
  152 |   }
  153 | }
  154 | 
```