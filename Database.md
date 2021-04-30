Schema - ecommerce

#### List of tables
* user_details
  * user_id (Integer | primary key | auto increment | Not null)
  * fst_name (varchar 50)
  * lst_name (varchar 50)
  * email_id 
  * mobile_num (BigInt 15) 
  * is_corp_usr (Number 1)
  * lst_logged_in (Date)
  * usr_ctd_dt(Date)
* category
  * category_id (Integer | primary key | auto increment | Not null)
  * category_name (varchar 50)
  * category_type ( varchar 50)
* products
  * product_id (Integer | primary key | auto increment | Not null)
  * product_name (varchar 50)
  * prod_avl_flg (number 1)
  * prod_avl_count (Integer)
  * prod_enbl_date (Date)
  * category_id (Integer  | coming from category table)
  * prod_owner_id (Integer | coming from product owner table) 
* orders
  * order_id (Integer | primary key | auto increment | Not null)
  * order_type (varchar 50)
  * category_id (Integer | coming from category)
  * user_id (Integer | coming from user table)
  * order_status (varchar | 50)
  * order_ctd_dt (date)
  * lst_update_dt (date)
* prod_owner
  * owner_id (Integer | primary key | auto increment | Not null)
  * owner_name (varchar 50)
  * company_name (varchar 100)
  * mobile_number (bigInt 15)
  * address1 (varchar 150)
  * address2 (varchar 100)
  * street (varchar 50)
  * city (varchar 50)
  * state (varchar 50)
  * country (varchar 50)
  * zip (varchar 50)
  * owner_ctd_date (date)
  * lst_logged_in (date)
* ordered_products
  * product_id (Integer | comimg from products table | Unique key)
  * product_name (varchar 50 | coming from products table)
  * order_id (Integer | coming from order table | dublicate allowed)
  * order_ctd_dt (date)
  * lst_update_dt (date)