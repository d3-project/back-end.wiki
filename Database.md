Schema - ecommerce

List of tables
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
     * orders
     * prod_owner