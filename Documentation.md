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
