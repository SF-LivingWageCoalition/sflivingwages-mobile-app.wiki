# Authentication

The mobile app will allow users to authenticate using WordPress REST APIs

## Authenticaion Requirements

Use Cases:

- Registration
- Login
- Bidding on Auctions
- Purchasing (optional)
- Adding pins to Violations Map

We will want to check auth when user places bid or purchases item. (On the website, registration is optional and the user can purchase as a guest without registration.)

Note that website registration is currently handled by WooCommerce and new users are created with ‘Customer’ role. (https://www.livingwage-sf.org/my-account/)

Standard WP registration is available (https://www.livingwage-sf.org/wp-login.php?action=register) but no auth flow is present on the website.

We need to investigate how we will use auth within the app and if the ‘Customer’ role can be given the appropriate permissions (i.e. for Violations Map feature)

## Authentication Methods

### Simple-JWT-Login

We will use this plugin to provide general authentication via JWT (JSON Web Tokens)

Plugin page: https://wordpress.org/plugins/simple-jwt-login/

Website: https://simplejwtlogin.com/

### WooCommerce

WooCommerce handles user registration on the website and creates new users with the role of 'Customer'

Plugin page: https://wordpress.org/plugins/woocommerce/

Website: https://woocommerce.com/

WooCommerce REST API Introduction: https://woocommerce.com/document/woocommerce-rest-api/

WooCommerce REST API Overview: https://developer.woocommerce.com/docs/apis/

WooCommerce REST API Docs: https://woocommerce.github.io/woocommerce-rest-api-docs/
