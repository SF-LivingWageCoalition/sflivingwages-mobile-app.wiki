## Introduction

As of plugin version 3.6.9 [(See the docs)](https://simplejwtlogin.com/docs/3.0.0)

Following are the pertinent settings that allow the app to communicate with the backend plugin. All other settings not listed should be left disabled, unchecked, blank, or otherwise unused.

Each of the sections below represents a separate settings page within the plugin dashboard.

## General

Route Namespace

- Base URL used for all Simple JWT Login endpoints: `simple-jwt-login/v1/`

JWT Verification Settings

- Where is your JWT secret stored?: `Plugin Settings (recommended)`
- JWT Algorith: `H256`
- JWT Verification Key: `(set this secret)`

Where should the plugin look for the JWT?

- Header: `Authorization` `(On)`

## Login

Allow Auto-Login

- Allow users to automatically log in using a JWT token via URL or header: `No`

JWT Login Configuration

- How to Identify User: `Log in by WordPress User ID`
- JWT parameter key | JWT payload data id (key name where the option is saved): `id`

## Register User

Allow User Registration

- Allow new users to register via JWT API endpoints: `No`
  - (is handled by WooCommerce)

## Delete User

Allow Delete

- Allow users to delete their accounts via JWT API endpoints: `No`
  - (is handled by WooCommerce)

## Reset Password

Allow Password Reset

- Allow users to reset their passwords via JWT API endpoints: `Yes`

Require Authentication Code for Password Reset

- If enabled, an additional authentication code must be provided for password reset requests: `Yes`

Password Reset Flow

- Choose how the password reset process is handled: `Send the default WordPress reset password email`

## Authentication

Allow JWT Authentication

- Allow users to authenticate and receive JWT tokens via API endpoints: `Yes`

Require Authentication Code for JWT Generation

- If enabled, an additional authentication code must be provided to generate JWT tokens: `Yes`

JWT Payload Configuration

- Select which user data to include in the JWT payload:
  `"email" : "useremail@domain.com"`
  `"exp" : "1796346075"`
  `"iat" : "1796342475"`
  `"id" : "123"`
  `"username" : "WordPresUser_login"`

JWT Expiration Time

- Specify the length of time (in minutes) that the token will be valid for: `60`

JWT Refresh Window

- Specify the length of time (in minutes) that the token can be refreshed within: `20160`

JWT Issuer (iss)

- The payload issuer when a new JWT is generated: `https://www.my-site.com`

## Auth Codes

Authorization Codes

- Config > Auth Code URL Key: `AUTH_KEY`

Auth Codes

- Authentication Key: `(set this secret)`
- WordPress new user Role: `customer`

## Protect Endpoints

- Protect endpoints enabled: `Yes`
- Action: `Apply only on Specific REST endpoints`
- Protected endpoints: `POST` `Exact match` `/wp-json/wp/v2/violations`
