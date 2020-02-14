This is an automated email configuration discovery API. It performs more than 5 different configuration discovery methods simultaneously to support maximum count of email providers.
There are 3 different discover methods:
### Discover without validation
The simplest way to discover email configuration is calling [DiscoverEmailConfig](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#discoveremailconfig) method:
```php
$configs = $api->discoverEmailConfig(new DiscoverEmailConfigRequest(
    "example@gmail.com"));
```
This method performs email configuration discovery using all methods that do not require validation. All methods invoked in parallel and best result is returned to user.
`DiscoverEmailConfigRequest` contains one extra field - `fast_processing`. This field determines that there is no need in best possible result. If `fast_processing` is set to `true`, service will also run all discover methods in parallel and return first succesfull result without waiting for others:
```php
$configs = $api->discoverEmailConfig(new DiscoverEmailConfigRequest(
    "example@gmail.com", true));
```
`DiscoverEmailConfig` returns list of `EmailAccountConfig` objects. Use reference documentation to see list of available configuration fields: [EmailAccountConfig reference](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailAccountConfig.md)
`extra_info` field contains extra information like OWA or EWS urls, enable protocol instructions, etc.
For example, to print IMAP configuration for gmail to console:
```php
$imap = array_values(array_filter($configs->getValue(), function(EmailAccountConfig $var) {
    return $var->getProtocolType() == "IMAP";
}))[0];
echo $imap;
```
This code will print text like:
```
Aspose\Email\Model\EmailAccountConfig Object
(
    [container:protected] => Array
        (
            [display_name] => Google Mail
            [protocol_type] => IMAP
            [host] => imap.gmail.com
            [port] => 993
            [socket_type] => SSLAuto
            [authentication_types] => Array
                (
                    [0] => OAuth2
                    [1] => PasswordCleartext
                )
...
```

### Discover with validation
To discover email configuration with validation, use methods [DiscoverEmailConfigOauth](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#discoveremailconfigoauth) and [DiscoverEmailConfigPassword](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#discoveremailconfigpassword).
This methods use all algorithms from `DiscoverEmailConfig` and some extra. Also, discovered configuration will be validated, if it is possible. Service will try to connect to all discovered protocols using provided auth data.
#### Discover using password
To discover using password authentication [DiscoverEmailConfigPassword](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#discoveremailconfigpassword) method is used:
```php
$configs = $api->discoverEmailConfigPassword(new DiscoverEmailConfigPasswordRequest(
    new DiscoverEmailConfigPassword(
        "example@gmail.com", true, null, "example.password")));
```
You can also provide `login`, if it is not same as `address`.
#### Discover using OAuth 2.0
To discover using OAuth 2.0 use [DiscoverEmailConfigOauth](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#discoveremailconfigoauth) method:
```php
$configs = $api->discoverEmailConfigOauth(new DiscoverEmailConfigOauthRequest(
    new DiscoverEmailConfigOauth("example@gmail.com", true, null,
    "your client id", "your client secret", "your refresh token")));
```
You can provide `login`, if it is not same as `address`. You can also provide `request_url` (an url to obtain access token). For some servers `request_url` is discovered automatically.