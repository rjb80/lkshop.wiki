
cart_items
cart_item_no pk int seq 
product_no pk int 
cart_no pk int
order_no pk int
cart_item_count int
cart_item_state int
cart_item_price int


carts
cart_no pk int  seq
user_no int 


orders
order_no pk int seq 
order_state int
order_address  varchar(200)
order_total_price decimal(8)
created_at timestamp
user_no

products
product_no pk int  seq 
category_no int
product_name varchar(100)
product_content  text 
product_simple_content  text 
product_price decimal(8)
product_deadline timestamp
product_amount int 
product_stock int 

users
user_no pk int  seq 
user_email  varchar(100)
user_role  varchar(50)
user_grade   varchar(100)
user_nickname  varchar(100)
user_birth  timestamp 
user_gender  tinyint(1)
user_address   varchar(200)
user_phone  varchar(500)
user_valid tinyint(1) -- 사용자 활성상태

accounts 
accout_no pk int seq 
user_no int
account_money decimal(8)
account_point decimal(8)

reviews
review_no pk int seq 
user_no int 
product_no int 
review_title 
review_content 
review_created_at timestamp
review_modified_at timestamp
review_rate decimal(2)

categories
category_no pk int seq 
category_name varchar(50)
category_img varchar(1000)

product_imgs
product_img_no pk int seq 
product_no int 
product_img_origin_name varchar(200)
product_img_new_name varchar(200)

