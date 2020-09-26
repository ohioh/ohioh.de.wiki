## Introduction:

https://whatpwacando.today/

### Install-Event:

### Activate-Event:

### Fetch-Event:

#### OHIOH-Strategy

We use  an combination to make sure of less Network-Traffic and maximal easy User-Experiance.
1.
2.
3.

#### Strategy: Cache with Network Fallback Page

If the ServiceWorker has to load something that is not yet available in the Cache [ because it wasn't loaded yet as an example] 
the serviceWorker will ask for Network connection. When this is not avaible it will redirect  to the fallbackPage.html to inform the User about.


#### Strategy: Cache only

This strategy helps in situation, where a relink or data change would brake the information by it self. Maybe when loading something from the database.
Then it is important to only use cache when Network is not available. On this way the data quality is secured.

#### Strategy: Network Only

This is the opposite to Cache only. This is how Homepage etc are working

#### Strategy: Network with Cache Fallback

This strategy request a page from the ServiceWorker in a situation where the Network is not available.
Then the serviceWorker will request this data from Cache. This is a very helpful strategy.

#### Strategy: Cache, then Network
This is a really useful strategy in a lot of cases. The idea is to get the content as fast and traffic saving as possible.
If and update is available on the available network this will update the content.
1.The page will directly request the cache and getting the content
2.At the same time the page request the ServiceWorker that request the network for new content for the page and the cache. If new content is available the serviceWorker push it to the  page too. The user has the best experience on this way
Important for Coders: This  process is in the requested *.js file and the serviceWorker

#### Version: Cache then  Network  (all data to dynamic Caching again) Strategy:


#### Version: Cache then  Network  (all data to dynamic Caching after compare) Strategy:

#### Implementation for separated files Step-by Step:
The important question to understand why we have do give this a look is "What is loaded first...the serviceworker or the wihed *.js file from the index.html?"

#### Kill a ServiceWorker


#### Dynamic Caching vs Caching Dynamic Content
This  both methods are not equal.
Dynamic Caching works by loading  he page, calling the ServiceWorker. This makes a request to Network and send it back to ServiceWorker. Now this new content is  stored in the Cache and is send  to the PAGE. This is a part of a Caching-Strategies.

### Caching Dynamic Content

Here the Page requests information from the ServiceWorker. But instead of using the Cache API, this uses the Indexed( or other DB) Key-Value-Object Database (in  Json). 
Works similar to the Network Then Cache Strategy  concatenated  with the DB.
Data changes frequently  is dynamic and the typical way to handle this is the JSON-Format.


### Background Sync  

What happens if the user has no internet and will  make a new request. Maybe for sending Research Data or getting newest information?
We built in a storage for the serviceworker like a "register Sync Task" as json file in DB (at the beginning in indexed DB) that waits for a Internet connection.
This is a "Sync"-Event in the ServiceWorker in the background of the application.

## Links&Videos:

https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel

## Installation & preparation:
## Usage:
## Contributing:
## Credits & Links:
## Partners:
## License:
