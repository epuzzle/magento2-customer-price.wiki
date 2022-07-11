# Web API
| Route  | HTTP Method | Request Body | Description | Resource |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| /V1/customer-price/:itemId  | GET  || Getting Information about the customer price | EPuzzle_CustomerPrice::webapi |
| /V1/customer-price  | POST  |[CustomerPriceInterface](https://github.com/epuzzle/magento2-customer-price/blob/production/Api/Data/CustomerPriceInterface.php)| Saving new customer price | EPuzzle_CustomerPrice::webapi |
| /V1/customer-price/:itemId  | PUT  |[CustomerPriceInterface](https://github.com/epuzzle/magento2-customer-price/blob/production/Api/Data/CustomerPriceInterface.php)| Updating customer price | EPuzzle_CustomerPrice::webapi |
| /V1/customer-price/:itemId  | DELETE  || Deleting the customer price | EPuzzle_CustomerPrice::webapi |
| /V1/customer-price/search  | GET  |[CustomerPriceInterface[]](https://github.com/epuzzle/magento2-customer-price/blob/production/Api/Data/CustomerPriceInterface.php)| Getting a list of customer prices | EPuzzle_CustomerPrice::webapi |

# Postman
You can use this [postman schema](https://github.com/epuzzle/magento2-customer-price/wiki/Postman-Schema).