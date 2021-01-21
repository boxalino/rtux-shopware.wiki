The following requirements have to be met for a RealTimeUserExperience project:

1. Shopware 6.3
   * There are no restrictions towards the Shopware6 version/patch in use, as long as the rest of the composer dependencies are met
     * Up to **tag ** ***2.4.0*** - the Shopware 6.3.2.X can be used;
     * For newer Shopware6 versions use **tag ~2.5.0** (the Sorting strategy will be different (Shopware6 framework change))
   * The Boxalino codebase does not alter or update any of the Shopware6 components;
   * There are minor template changes between different Shopware6 versions; these are managed by the integration team in the integration layer.


2. [PHP 7.2 at least](https://github.com/boxalino/rtux-shopware/blob/master/composer.json#L26)
   * PHP 7.2 will reach [end of life](https://www.php.net/supported-versions.php) at the end of November 2020; for this reasons, please use a PHP version of 7.2 or more.
   * According to [public benchmarks](https://www.phoronix.com/scan.php?page=news_item&px=PHP-7.2-Beta-1), PHP 7.2 runs 13% faster than 7.1 and 20% faster than 7.0 and it’s 250% faster than PHP 5.6
   * For older PHP versions: upgrading to 7.2 ensures the latest security updates are supported continuously by the community.

3. PHP Settings:
   * memory_limit : 1GB - same as the Shopware 6 PHP memory_limit requirements; howether, this needs to be addressed during the exporter setup.

4. Other repositories
   * [rtux-api-php](https://github.com/boxalino/rtux-api-php)
   * the Symfony libraries (for service contracts, dependency injection, etc) as seen on the [RealTimeUserExperienceApi list](https://github.com/boxalino/rtux-api-php/blob/master/composer.json#L23)
