## Setup

You can set up the program in 2 steps after cloning it:

**First step**: After cloning, you need to create a database and set up the environmental variables (base: .env-own.example):
- App URL
- Database connection
- Current sales tax, price currency and price signal (change if needed)

**Second step**: do a database migration with seeding (`php artisan migrate:fresh --seed`)

After that, you are able the use the API, store your own products, etc.
The 'How to use' information is stored in the resources/view, it will show the onepage website on your own domain.

## How to use documentation

The API has a built in documentation about itself, which you can access from your domain (after installing the program). It is a onepage website, and provides all the information you need to use the API.

The website is created manually: in routes/web.php the program bonds the view, after that it's independent from the Laravel.

## Routing, Controllers, Traits

Beside the one web.php route handling (how to use documentation), all the routes are handled in routes/api.php by 2 controllers:
- ScanController
- ProductController

There is a 3rd controller: DiscountController, which is only used from the ScanController.

For the API error and response handling there is a trait: \App\Traits\Api, which is used by ScanController and ProductController.

## Database, Models

### Database tables
- **api_users**: List of API users who has access to the API (with the api_key).
- **products**: List of available products.
- **discounts**: List of available discounts.
- **scan_sessions**: Basically the carts. After starting a scanning, a session is created into this table. This session rows are bonded to an API user, and are the parents of the scan_scanned_products and scan_applied_discounts. 
- **scan_scanned_products**: The list of products that are scanned. Rows are children of an scan_session row. The scanned product item can exists on its own, but it is bonded to a product by the field product_id.
- **scan_applied_discounts**: The list of discounts that were applied on the scan. Rows are children of an scan_session row. The applied discount item can exists on its own, but it is bonded to a discountby the field discount_id.

### Models
- All database tables have one model (same name in singular). 
- All models are using SoftDeletes.

The **ScanSession** model uses 2 accessors: getTotalNetAttribute() and getTotalGrossAttribute(), and it also has 2 'hasMany' relationships: products() and discounts().

The **ScanScannedProduct** and **ScanAppliedDiscount** models have an accessor: getSumNetAttribute().

The models are always handled in the matching controller or trait:
- ScanController: ScanSession, ScanScannedProduct, ScanAppliedDiscount
- ProductController: Product
- DiscountController: Discount
- Traits\Api: ApiUser

## Traits\Api's methods and properties
**protected $apiUser**: After the successful api_key based authentication the ApiUser collection is stored into this property.

**protected $errorList**: The error message list what the API calls uses - the texts are stored by the messages' keys.

**checkApiKey(Request $request)**: Authenticates the API user by api_key. The return value is NULL if the authentication is successful othervise it is a string with the error message's key.

**getErrorText($key = NULL)**: Returns the text of an error message. If the key doesn't exists, the return value is NULL.

**responseWithSuccess($array = [])**: Returns a JSON response from the given array.

**responseWithError($errorKey)**: Returns a JSON response with the given error message.

**responseWithUnexpectedError()**: Returns a JSON response with the 'UNEXPECTED' error message.

## ProductController's methods and properties

**getListOfAvailableProducts(Request $request)**: API call handler: after checking the API user, returns the items from the products table.

**getLastCheckedProduct()**: Access the value of the $lastCheckedProduct property.

**setLastCheckedProduct($product = NULL)**: Sets the value of the $lastCheckedProduct property.

**checkProductByEan(Request $request)**: This method is used when a user tries to scan a products. Validates if the product exists (from the products table). If the product is found, it is stored into the $lastCheckedProduct property. Returns the error key or NULL.

**protected $lastCheckedProduct**: It stores the last checked and found product by method 'checkProductByEan()'.

## DiscountController's methods and properties

**getDiscountListByPromotedProductIds($idList = [])**: This method gets and returns the available discounts based on the given id list. The id list filters the discounts table by the promoted_product_id field: which products do have discounts available?

**checkIfDiscountIsApplicable(Discount $discount, $productIdsAndQuantities = [])**: This method calculates how many times the given discount is applicable on the scanning session (cart).
- The second parameter is an array where the keys are the product ids and the values are the quantities in the cart. If the array is empty, the return value will be 0.
- The calculator first checks the quantity of the promoted product (the product which has a discount) [promoted_product_id] and the condition product (the product which quantity in the cart will be checked) [condition_product_id].
- These first checking defines, how many times you can apply the discount at most. E.g. there are 2 Product B and 1 Product E in the cart -> you can only apply a volume price by the lower value, which is 1.
- After that the program calculates by the condition product (condition_product_id; condition_product_quantity) how many times the discount could be used. E.g. there are 2 Product B in the cart, which means you could give 2 free Product E (2 discounts).
- Finally, the program checks that which is the lower: the maximum applies or the condition product applies, and the lower one will be the return value. E.g. there are 2 Product B and 1 Product E in the cart. The user could get 2 free Product E, but there is only one Product B, which means that there will bew only 1 discount applied.

## ScanController's methods and properties

### Scanning session
**public $scanSession**: If the program receives the scan_token during the API call, and we check it, and it exists and belongs to the API user, the ScanSession collection is stored into this property.

**checkScanToken(Request $request)**: Checks if request has a scan_token input, and validates it (exists, belongs to the given API user). If everything is accepted, it stores the ScanSession collection into $scanSession property. The method returns NULL on success or error message key on fail.

### Scanning session's price and discount calculation
**getProductIdListBySession()**: Returns the scanned product ids from the current scanning session.

**refreshSessionPricesAndDiscounts()**: This method is called after:
- scanning a product
- getting details of an unended scanning session
- ending a session
It doesn't have an own process, only groups (and calls) 2 methods: `applyDiscountsOnSession()` and `calculateSumFieldsOnSession()`.

**applyDiscountsOnSession()**: This method is only used by `refreshSessionPricesAndDiscounts()`.
- It gets the available discounts (`DiscountController@getDiscountListByPromotedProductIds`) and loops them trough to check if the discount is applicable and if it is, how many times (`DiscountController@checkIfDiscountIsApplicable`).
- If one discount is applicable: if a row with the applied discount exists, the object will be that collection, if not, a new ScanAppliedDiscount object is created. After that the updates will be set on the object.
- If the discount is not applicable, the previous applies will be deleted. (_This method will be more important if a scanned product will be deletable!_)

**calculateSumFieldsOnSession()**: This method is only used by `refreshSessionPricesAndDiscounts()`.
- Loops through the scanned products and sums the total price.
- Loops through the applied discounts and sums the total value.
- Updates this 2 field (sum_products_net and sum_discounts_net).

### API call handlers
**sessionStart(Request $request)**: After checking the API user, creates a new scanning session row.

**scanProduct(Request $request)**: After checking the API user, the scanning session and that the session wasn't ended previously, tries to add the product to the session (before that it validates the product by EAN number - `ProductController@checkProductByEan` and `ProductController@getLastCheckedProduct`). 

**sessionEnd(Request $request)**: After checking the API user, the scanning session and that the session wasn't ended previously, ends the scanning session and refreshes the prices and discounts (`self@refreshSessionPricesAndDiscounts()`).

**sessionDetails(Request $request)**: After checking the API user and the scanning session returns the details of the session. If the session isn't ended, refreshes the prices and discounts before returning the details (`self@refreshSessionPricesAndDiscounts()`).

