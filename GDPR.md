Shopify has a number of required webhooks that need to be provided to handle: 

- customer/redact
- customer/data_request
- shop/redact

Three api functions have been created to handle these:

/api/webhooks/customer/redact
/api/webhooks/customer/data_request
/api/webhooks/shop/redact

### Customers
By default there is no customer data stored, so the customer ones need to be amended if you are storing customer date

### Shop
The shop hook fires 48 hours post uninstall, this will in the current config simply remove the db document of that store if you want to retain legal data etc this will need amending. 