# Back-End Design-Document 


## eCommerce app development
[72 ecommerce features](https://www.webalive.com.au/ecommerce-website-features/)

#### Features List 
1. Customer login
1. Shopping
1. Categories list
1. Products list
1. Wish list
1. Orders list 

***

* **Database**
  * list of tables
    * user table
      * username
      * Admin
      * Customers
    * category
      * category id (000-999)
      * categoryName 
      * categoryType
    * products
      * productid
      * productname
      * productAddedDate
      * productAvailableCount
      * isProductAvailable
      * productOwnerName
      * productOwnerId
      * category_id

    * Owners
      * ownerid
      * ownerName

***

  * list of endpoints
