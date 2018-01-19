## https://sde-item-search-ws.herokuapp.com/search
  `GET ` `[keyword, count(optional)] ` Returns list of items that contains the given keywords.

Success Response:

Code: `200 `
Content: 
```json
[ 
 {
  "itemId" : "101",
  "type" : "activity",
  "name" : "Normodotati - Individuale promozionale € 10",
  "city" : "Toscana",
  "topic" : "Cycling",
  "from" : "2019-07-06T22:00:00Z",
  "to" : "2019-07-07T21:59:59Z",
  "rating" : "null",
  "address" : "null"
 }, {
  "itemId" : "103",
  "type" : "activity",
  "name" : "Diversamente Abili - Iscrizione individuale con accompagnatore € 10",
  "city" : "Toscana",
  "topic" : "Cycling",
  "from" : "2019-07-06T22:00:00Z",
  "to" : "2019-07-07T21:59:59Z",
  "rating" : "null",
  "address" : "null"
 }, {
  "itemId" : "107",
  "type" : "activity",
  "name" : "Normodotati - Iscrizione di squadra € 15",
  "city" : "Toscana",
  "topic" : "Cycling",
  "from" : "2019-07-06T22:00:00Z",
  "to" : "2019-07-07T21:59:59Z",
  "rating" : "null",
  "address" : "null"
 }
]
```