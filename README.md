# Gotify Webhooks Plugin

![Example Messages](images/example-messages.png)

### Installation

Select the latest version from the [package registry](https://code.leon.wtf/leon/-/packages/generic/gotify-postal-webhooks/versions) and download the latest `.so` file for your architecture. Alternatively build it yourself with `make build` (required Go and Docker). This uses Gotify's build tools to build against the latest version of Gotify, but it can be adjusted to use a specific tag or commit. The `.so` files are compiled to `build/gotify-postal-webhooks*.so`.

Then simply move the `.so` file to the Gotify plugin directory and restart Gotify.

### Usage

Activate the Plugin, then go to the plugin's details panel to retrieve the **Webhook URL**. You can also see how to configure your Postal instance details there. If configured, clicking messages redirects you to the Postal message dashboard.

The parsed payload is sent to the automatically created "Postal Webhooks" application channel along with all neccesairy information. The channel can be renamed.

### Current state

All Webhooks for Postal v3 as documented [here](https://docs.postalserver.io/developer/webhooks) are fully implemented. 
