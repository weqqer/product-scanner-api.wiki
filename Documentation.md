## Setup

You can set up the program in 2 steps after cloning it:

**First step**: After cloning, you need to create a database and set up the environmental variables (base: .env-own.example):
- App URL
- Database connection
- Current sales tax, price currency and price signal (change if needed)

**Second step**: do a database migration with seeding (`php artisan migrate:fresh --seed`)

After that, you are able the use the API, store your own products, etc.
The 'How to use' information is stored in the resources/view, it will show the onepage website on your own domain.