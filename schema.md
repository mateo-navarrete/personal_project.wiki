# DB Schema

## users
column | data_type | details
-|-|-
id | integer | PRIMARY SERIAL
users_email | string | VARCHAR NOT NULL UNIQUE
users_name | string | VARCHAR NOT NULL UNIQUE

## ideas
column | data_type | details
-|-|-
id | integer | PRIMARY SERIAL
ideas_name | string | VARCHAR NOT NULL 

## thoughts
column | data_type | details
-|-|-
id | integer | PRIMARY SERIAL
thoughts_name | string | VARCHAR NOT NULL 
thoughts_body | string | TEXT NOT NULL 
date_modified | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP 
idea_id | integer | REFERENCE ideas(id) 
user_id | integer | REFERENCE users(id) 

## tags
column | data_type | details
-|-|-
id | integer | PRIMARY SERIAL
tags_name | string | VARCHAR NOT NULL

## taggedthoughts
column | data_type | details
-|-|-
id | integer | PRIMARY SERIAL
tag_id | integer | REFERENCE tags(id)
thought_id | integer | REFERENCE thoughts(id)
user_id | integer | REFERENCE users(id) 