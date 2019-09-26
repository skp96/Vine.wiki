## Users

|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|email|string|not null,indexed,unique|
|fname|string|not null|
|lname|string|not null|
|session_token|string|not null, indexed, unique|
|password_digest|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## Wine Bottles

|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|name|string|not null, indexed, unique|
|price|integer|not null, indexed|
|quantity|integer|not null|
|alcohol|integer|not null|
|type_wine|string|not null, indexed|
|pairing|string|not null, indexed|
|grape|string|not null, indexed|
|region|string|not null, indexed|
|regional_style|string|not null, indexed|
|country|string|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## Reviews

|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|user_id|integer|not null, foreign key, indexed|
|wine_id|integer|not null, foreign key, indexed|
|body|text|not null|
|rating|integer|not null, range(0-5)|
|created_at|datetime|not null|
|updated_at|datetime|not null|



## Comments 

|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|user_id|integer|not null, foreign key, indexed|
|review_id|integer|not null, foreign key, indexed|
|body|text|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## Likes

|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|user_id|integer|not null, foreign key, indexed|
|review_id|integer|not null, foreign key, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## Shopping Cart Items

|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|user_id|integer|not null, foreign key, indexed|
|wine_id|integer|not null, foreign key, indexed|
|quantity|integer|not null|
|created_at|integer|not null|
|updated_at|integer|not null|