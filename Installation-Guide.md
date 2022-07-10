## Installation from GIT
1. Open Magento 2 project and go to the root directory.
2. Create a new folder (app/code/EPuzzle/CustomerPrice).
3. Go to the [repository](https://github.com/epuzzle/magento2-customer-price).
4. Clone the repository to the folder from point 2.
5. Run needed commands: `php bin/magento setup:upgrade && php bin/magento setup:di:compile` if you need please run these commands also: `php bin/magento module:enable EPuzzle_CustomerPrice`, `php bin/magento setup:static-content:deploy`
6. After installation please run the reindex command: `php bin/magento indexer:reindex`

## Installation as a composer package
1. Open Magento 2 project and go to the root directory.
2. `composer require epuzzle/magento2-customer-price`
3. Run needed commands: `php bin/magento setup:upgrade && php bin/magento setup:di:compile` if you need please run these commands also: `php bin/magento module:enable EPuzzle_CustomerPrice`, `php bin/magento setup:static-content:deploy`
4. After installation please run the reindex command: `php bin/magento indexer:reindex`