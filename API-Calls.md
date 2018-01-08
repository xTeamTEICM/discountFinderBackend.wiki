Template
------------------------------------------->
METHOD /LINK/{param}
Headers
Key		Value
Body
Key		Value
------------------------------------------->
POST /api/register
Headers
Content-Type	application/json
Accept		application/json
Body
firstName	string
lastName	string
eMail		string/email
password	string
------------------------------------------->
POST /api/login
Headers
Content-Type	application/json
Accept		application/json
Body
username	string
password	string
------------------------------------------->
POST /api/refresh
Headers
Content-Type	application/json
Accept		application/json
Body
refresh_token	string
------------------------------------------->
POST /api/logout
Headers
Content-Type	application/json
Accept		application/json
Authorization   string
------------------------------------------->
GET /api/user
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
------------------------------------------->
GET /api/category
Headers
Content-Type	application/json
Accept		application/json
------------------------------------------->
GET /api/category/{id}
Headers
Content-Type	application/json
Accept		application/json
------------------------------------------->
POST /api/category
Headers
Content-Type	application/json
Accept		application/json
Body
title		string
------------------------------------------->
PUT /api/category/{id}
Headers
Content-Type	application/json
Accept		application/json
Body
title		string
------------------------------------------->
DELETE /api/category/{id}
Headers
Content-Type	application/json
Accept		application/json
------------------------------------------->
GET /api/shop
Headers
Content-Type	application/json
Accept		application/json
------------------------------------------->
GET /api/shop/{id}
Headers
Content-Type	application/json
Accept		application/json
------------------------------------------->
GET /api/user/shop
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
------------------------------------------->
GET /api/user/shop/{id}
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
------------------------------------------->
GET /api/user/shop/{id}/discounts
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
------------------------------------------->
POST /api/shop
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
Body
brandName	string
logPos		numeric
latPos		numeric
------------------------------------------->
PUT /api/shop/{id}
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
Body
brandName	string
logPos		numeric
latPos		numeric
------------------------------------------->
DELETE /api/shop/{id}
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
------------------------------------------->
GET /api/discount
Headers
Content-Type	application/json
Accept		application/json
---
GET /api/discount/{id}
Headers
Content-Type	application/json
Accept		application/json
------------------------------------------->
POST /api/discount
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
Body
shopId		numeric
category	numeric
originalPrice	numeric
currentPrice	numeric
description	string
imageTitle	string
imageBase	string
------------------------------------------->
PUT /api/discount/{id}
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
Body
shopId		numeric
category	numeric
originalPrice	numeric
currentPrice	numeric
description	string
------------------------------------------->
DELETE /api/discount/{id}
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
------------------------------------------->
GET /api/requestedDiscount
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
------------------------------------------->
GET /api/requestedDiscount/{id}
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
------------------------------------------->
POST /api/requestedDiscount
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
Body
category	numeric
price		numeric
tags		string
------------------------------------------->
PUT /api/requestedDiscount/{id}
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
Body
category	numeric
price		numeric
tags		string
------------------------------------------->
DELETE /api/requestedDiscount/{id}
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
------------------------------------------->
GET /api/discount/find/{distance}
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
------------------------------------------->
GET /api/discount/top/{distance}
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
------------------------------------------->
PUT /api/user/deviceToken
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
Body
deviceToken	string
------------------------------------------->
PUT /api/user/deviceLocation
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
Body
logPos		string
latPos		string
------------------------------------------->
GET /api/user/deviceLocation
Headers
Content-Type	application/json
Accept		application/json
Authorization	string
------------------------------------------->