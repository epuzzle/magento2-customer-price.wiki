# Web API
| Route  | HTTP Method | Request Body | Description | Resource |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| /V1/customer-price/:itemId  | GET  || Getting Information about the customer price | EPuzzle_CustomerPrice::webapi |
| /V1/customer-price  | POST  |[CustomerPriceInterface](https://github.com/epuzzle/magento2-customer-price/blob/production/Api/Data/CustomerPriceInterface.php)| Saving new customer price | EPuzzle_CustomerPrice::webapi |
| /V1/customer-price/:itemId  | PUT  |[CustomerPriceInterface](https://github.com/epuzzle/magento2-customer-price/blob/production/Api/Data/CustomerPriceInterface.php)| Updating customer price | EPuzzle_CustomerPrice::webapi |
| /V1/customer-price/:itemId  | DELETE  || Deleting the customer price | EPuzzle_CustomerPrice::webapi |
| /V1/customer-price/search  | GET  |[CustomerPriceInterface[]](https://github.com/epuzzle/magento2-customer-price/blob/production/Api/Data/CustomerPriceInterface.php)| Getting a list of customer prices | EPuzzle_CustomerPrice::webapi |

# Postman
`
{
	"info": {
		"_postman_id": "4d14ebf1-ba86-476e-ac54-3896e2ac1472",
		"name": "Customer Prices",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
	},
	"item": [
		{
			"name": "Get By ID",
			"request": {
				"auth": {
					"type": "bearer",
					"bearer": [
						{
							"key": "token",
							"value": "1vc3r3ujn045htp0rdh94nk7la1euptw",
							"type": "string"
						}
					]
				},
				"method": "GET",
				"header": [],
				"url": {
					"raw": "http://m24ee.mg.loc/rest/V1/customer-price/:itemId",
					"protocol": "http",
					"host": [
						"m24ee",
						"mg",
						"loc"
					],
					"path": [
						"rest",
						"V1",
						"customer-price",
						":itemId"
					],
					"variable": [
						{
							"key": "itemId",
							"value": "8"
						}
					]
				}
			},
			"response": []
		},
		{
			"name": "Create",
			"request": {
				"auth": {
					"type": "bearer",
					"bearer": [
						{
							"key": "token",
							"value": "1vc3r3ujn045htp0rdh94nk7la1euptw",
							"type": "string"
						}
					]
				},
				"method": "POST",
				"header": [],
				"body": {
					"mode": "raw",
					"raw": "{\n    \"customerPrice\": {\n        \"product_id\": 1,\n        \"customer_id\": 201,\n        \"price\": 2,\n        \"qty\": 2,\n        \"website_id\": 1\n    }\n}",
					"options": {
						"raw": {
							"language": "json"
						}
					}
				},
				"url": {
					"raw": "http://m24ee.mg.loc/rest/V1/customer-price",
					"protocol": "http",
					"host": [
						"m24ee",
						"mg",
						"loc"
					],
					"path": [
						"rest",
						"V1",
						"customer-price"
					]
				}
			},
			"response": []
		},
		{
			"name": "Update",
			"request": {
				"auth": {
					"type": "bearer",
					"bearer": [
						{
							"key": "token",
							"value": "1vc3r3ujn045htp0rdh94nk7la1euptw",
							"type": "string"
						}
					]
				},
				"method": "PUT",
				"header": [],
				"body": {
					"mode": "raw",
					"raw": "{\n    \"customerPrice\": {\n        \"product_id\": 1,\n        \"customer_id\": 201,\n        \"price\": 1,\n        \"qty\": 2,\n        \"website_id\": 1\n    }\n}",
					"options": {
						"raw": {
							"language": "json"
						}
					}
				},
				"url": {
					"raw": "http://m24ee.mg.loc/rest/V1/customer-price/:itemId",
					"protocol": "http",
					"host": [
						"m24ee",
						"mg",
						"loc"
					],
					"path": [
						"rest",
						"V1",
						"customer-price",
						":itemId"
					],
					"variable": [
						{
							"key": "itemId",
							"value": "8"
						}
					]
				}
			},
			"response": []
		},
		{
			"name": "Delete by ID",
			"request": {
				"auth": {
					"type": "bearer",
					"bearer": [
						{
							"key": "token",
							"value": "1vc3r3ujn045htp0rdh94nk7la1euptw",
							"type": "string"
						}
					]
				},
				"method": "DELETE",
				"header": [],
				"url": {
					"raw": "http://m24ee.mg.loc/rest/V1/customer-price/:itemId",
					"protocol": "http",
					"host": [
						"m24ee",
						"mg",
						"loc"
					],
					"path": [
						"rest",
						"V1",
						"customer-price",
						":itemId"
					],
					"variable": [
						{
							"key": "itemId",
							"value": "8"
						}
					]
				}
			},
			"response": []
		},
		{
			"name": "Get List",
			"request": {
				"auth": {
					"type": "bearer",
					"bearer": [
						{
							"key": "token",
							"value": "1vc3r3ujn045htp0rdh94nk7la1euptw",
							"type": "string"
						}
					]
				},
				"method": "GET",
				"header": [],
				"url": {
					"raw": "http://m24ee.mg.loc/rest/V1/customer-price?searchCriteria=[]",
					"protocol": "http",
					"host": [
						"m24ee",
						"mg",
						"loc"
					],
					"path": [
						"rest",
						"V1",
						"customer-price"
					],
					"query": [
						{
							"key": "searchCriteria",
							"value": "[]"
						}
					]
				}
			},
			"response": []
		}
	]
}
`