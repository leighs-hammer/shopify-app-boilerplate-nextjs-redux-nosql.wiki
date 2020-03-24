As the Shopify admin API( graphQL ) needs to be queried from the backend securely and not surface the token to any frontends in the flow. 

This is achieved by using a server side function `/pages/api/query` which will handle all interactions with the Shopify Api. 

Two hooks are also available: useQuery & useMutation 
These follow a similar pattern to the apollo equivalents, however simply querying out backend securely which routes the query to the API and back. Includes helpers like fetching statuses, cursors & fetch more for pagination. 

An indepth guide on using these will be added in time. 