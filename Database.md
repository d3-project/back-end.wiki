Schema - ecommerce

#### List of tables
* user_details
  * user_id (Integer | primary key | auto increment | Not null)
  * fst_name (varchar 50)
  * lst_name (varchar 50)
  * email_id 
  * mobile_num (BigInt 15) 
  * is_corp_usr (Number 1)
  * lst_log_in (Date)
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
  * product_id (Integer | coming from products)
  * category_id (Integer | coming from category)
  * user_id (Integer | coming from user table)
  * order_status (varchar | 50)
* prod_owner