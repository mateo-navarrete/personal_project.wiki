```
{
  "user": {
    "id": 1234567890,
    "users_email": "mateonavarrete@pursuit.org",
    "users_name": "Mateo Navarrete"
  },
  "ideas": {
    "12345": {
           "id": 12345,
           "ideas_name": "My first idea"
          },
    "54321": {
           "id": 54321,
           "ideas_name": "My next idea"
          }
  },
  "thoughts": {
    "98765": {
           "date_modified": "1/1/19",
           "id": 98765,
           "idea_id": 12345,
           "tags" : [ { "tagId" : 1 }, { "tagId" : 2 } ],
           "thoughts_name": "My thought",
           "thoughts_body": "280 max count of characters would go here."
          },
    "87654": {
           "date_modified": "1/9/19",
           "id": 87654,
           "idea_id": 12345,
           "tags" : [ { "tagId" : 2 }, { "tagId" : 3 }, { "tagId" : 4 } ],
           "thoughts_name": "My other thought",
           "thoughts_body": "280 max count of characters would go here."
          },
    "76543": {
           "date_modified": "2/1/19",
           "id": 76543,
           "idea_id": 54321,
           "tags" : [ { "tagId" : 1 } ],
           "thoughts_name": "My thought about this",
           "thoughts_body": "280 max count of characters would go here."
          }
    },
  "tags" : {
    "1" : { "tags_name" : "js" },
    "2" : { "tags_name" : "kittens" },
    "3" : { "tags_name" : "bling" },
    "4" : { "tags_name" : "noice" }
  }
}
```