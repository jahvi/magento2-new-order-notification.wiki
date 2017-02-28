# Magento 2 New Order Notification

This extension lets you display a popup to your online customers when someone places an order. It uses the power of PusherJS to leverage the complexity of real time messaging and also using transitions to display a smooth animation that will draw the attention of your customers to the most recently purchased product.

## Installation

The easiest way to install the extension is through composer:

1. On the command line go to the website root and run `composer require jahvi/magento2-new-order-notification`
2. Enable extension by running `php bin/magento module:enable Jahvi_NewOrderNotification`
3. Upgrade database `php bin/magento setup:upgrade`
4. Deploy static assets if not in developer mode `php bin/magento setup:static-content:deploy`
5. Flush cache `php bin/magento cache:flush`

## Configuration

Before configuring the extension make sure to create a [FREE Pusher account](https://dashboard.pusher.com/accounts/sign_up), it is required for the module to work.

1. Go to Stores > Configuration > Sales > Checkout.
2. In the New Order Notification section, enter your app credentials from the Pusher dashboard (App ID, Key and Secret)
3. Enable extension.