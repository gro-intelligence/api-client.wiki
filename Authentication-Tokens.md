To work with the Gro API, you need an authentication token. This token needs to be sent along with every request made to the API. This is typically done by using one of the included Client classes (`Client`, `GroClient`, `BatchClient`, or `CropModel`): you provide your access token when creating the object, and then every API request made thereafter automatically includes the token. See the [sample scripts](https://github.com/gro-intelligence/api-client/blob/0d1aa2bccaa25a033e39712c62363fd89e69eea1/api/client/samples/quick_start.py#L11) for examples.

# Contents

1. [Retrieving a Token](#1-retrieving-a-token)
    1. [Using the Gro Web Application](#11-using-the-gro-web-application-preferred)
    2. [Using the gro_client Command Line Interface](#12-using-the-gro_client-command-line-interface)
    3. [Using the get_access_token() Function](#13-using-the-get_access_token-function)
2. [Expiring/Regenerating Tokens](#2-expiringregenerating-tokens)

# 1. Retrieving a Token

Note that your account needs to be activated for API access before you will be able to retrieve a token. See https://gro-intelligence.com/products/gro-api for more info regarding unlocking API access for your account.

Once you have API access enabled for your account, you may retrieve your token in any of the following ways:

1. [Using the Gro Web Application (preferred)](#11-using-the-gro-web-application-preferred)
2. [Using the Gro Command Line Interface](#12-using-the-gro_client-command-line-interface)
3. [Using the get_access_token() Function](#13-using-the-get_access_token-function)

## 1.1. Using the Gro Web Application (preferred)

1. Log in to your Gro account at http://app.gro-intelligence.com and open your Account menu using the button on the bottom left of the Gro dashboard (see image below).

![User profile button](user-profile-annotated.png)

2. In the Account menu, select the API tab (see below).

![API tab button](profile-tab-annotated.png)

3. Select the text of the token and copy it to your clipboard, or use the "copy to clipboard" button (see below).

![Copy token to clipboard](api-tab-annotated.png)

## 1.2. Using the gro_client Command Line Interface

**Limitation:** The Gro Command Line Interface cannot retrieve tokens for users using OAuth authentication. If this applies to you, please [use the Gro web application](#11-using-the-gro-web-application-preferred) instead.

When you install the Gro API Client via pip, the `gro_client` command line interface is automatically added to your PATH. This is a convenience tool for doing basic operations on the command line without needing to write a full Python script. One of its uses is it can retrieve your authentication token and print that token out to the console. To do so, execute the command below on your command line, substituting email@example.com for the email address associated with your Gro web application account:

```sh
gro_client --user_email=email@example.com --print_token
```

You should then be prompted for a password. Note that this password prompt does not display any user input on the command line, so it may appear as though you are not typing anything. This is intended. Simply type your password and press Enter.

If the password is accepted, your access token is printed to the console.

## 1.3. Using the `get_access_token()` Function

**Limitation:** The `get_access_token()` function cannot retrieve tokens for users using OAuth authentication. If this applies to you, please [use the Gro web application](#11-using-the-gro-web-application-preferred) instead.

If you would like to programmatically retrieve your active token, you may use the `get_access_token()` function in the API Client library. See below:

```python
from api.client.lib import get_access_token
API_HOST = 'api.gro-intelligence.com'
EMAIL = 'example@example.com'
PASSWORD = 'password123'
ACCESS_TOKEN = get_access_token(API_HOST, EMAIL, PASSWORD)
```

It is generally bad practice to put login credentials directly in code as in this example, but the `get_access_token()` function may be useful for productionization purposes, making the application more robust to tokens expiring (see the next section).

## 2. Expiring/Regenerating Tokens

There are two ways you can invalidate your current authorization token and create a new one, both of which are performed through the Gro web application:

1. Changing your password, or
2. Using the "Regenerate Token" button in the API section of your Account menu (see instructions below)

If you have your authentication token saved, performing either of these two actions will cause any applications using the old token to cease being able to contact the Gro API. You will need to follow the instructions in [Section 1](#1-retrieving-a-token) to retrieve your new token and update any such applications accordingly.

To regenerate your authentication token, open the API tab in your Account menu as in [Section 1.1](#11-using-the-gro-web-application-preferred), but instead of copying the authentication token, press the "Regenerate Token" button (see below). A prompt will appear to warn that any applications using the old token will need to be updated and to confirm your intent.

![Regenerate token](regenerate-token.png)