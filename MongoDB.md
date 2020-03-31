Out of the box this will connect to MongoDB Atlas ( https://www.mongodb.com/cloud/atlas ) 

Simply creating an account, whitelisting access ( all IP's unfortunately as we do not what IP the app deployed to now.sh will come from ) 

load you connection string to you `.env` => `MONGO_DB_CONNECTION_STRING` this will be used for connection to the database. 

Setting the `APP_NAME_KEY` for local development, and using `now secrets add APP_NAME_KEY_SOMETHING` then referencing this in the now.json will allow you to create two databases one for staging and one for production on the same cluster. 

You can also set the `dbRoot` in `/_config/config.ts` this works in conjuntion with the above: 

EG : 
```
Atlas
|- > APP_NAME_KEY
|--- -> dbRoot
|------ -> store document containing the shopifyApiToken post install
```
This is just an example to get you started you can restructure this and add initial data using the provided functions as you choose. 

Once the install process has run the following document will be stored by default

```
{
  _id: "SHOPWHATEVER.myshopify.com",
  shopifyApiToken: "Permanent shopify access token",
  shopifyApiTokenError: false,     // will be true if the shopify token fails to be created
  callAuthenticityKey:"SOME-UUID-NON-EXPIRING", // this key is used as a cross function authenticity handler
}
```

## Bring your own DB
It is also relatively easy to swap the DB for any other NoSQL options, firebase firestore is another good option, or DynamoDB choose what you want and adapt, if you build something why not PR something back to support the project? Yoiu will need to tie this into the install & core query functions functions.

- Install : Wiki doc to be created 
- Query: Wiki Doc to be created


