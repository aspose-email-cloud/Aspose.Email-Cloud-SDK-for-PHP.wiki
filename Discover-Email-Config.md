This is an automated email configuration discovery API. It performs more than 5 different configuration discovery methods simultaneously to support the maximum count of email providers.
You can find an email server's configuration with these 3 different methods:
### Discover without validation
The simplest way to discover email configuration is calling [discoverEmailConfig](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#discoveremailconfig) method:
```php
$configs = $api->discoverEmailConfig(new DiscoverEmailConfigRequest(
    "example@gmail.com"));
```
This method performs email configuration discovery using all methods that do not require validation. All methods invoked in parallel and the best result is returned to the user.
`DiscoverEmailConfigRequest` contains one extra field - `fast_processing`. This field determines that there is no need for the best possible result. If `fast_processing` is set to `true`, service will also run all discover methods in parallel and return the first successful result without waiting for others:
```php
$configs = $api->discoverEmailConfig(new DiscoverEmailConfigRequest(
    "example@gmail.com", true));
```
`discoverEmailConfig` returns list of `EmailAccountConfig` objects. Use reference documentation to see list of available configuration fields: [EmailAccountConfig reference](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailAccountConfig.md)
`extra_info` field contains extra information like OWA or EWS urls, enable protocol instructions, etc.
For example, to print IMAP configuration for Gmail to console:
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
To discover email configuration with validation, use methods [discoverEmailConfigOauth](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#discoveremailconfigoauth) and [discoverEmailConfigPassword](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#discoveremailconfigpassword).
These methods use all algorithms from `discoverEmailConfig` and some extra. Also, the discovered configuration will be validated, if it is possible. Service will try to connect to all discovered protocols using provided auth data.
#### Discover using password
To discover email configuration using password authentication use [discoverEmailConfigPassword](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#discoveremailconfigpassword) method:
```php
$configs = $api->discoverEmailConfigPassword(new DiscoverEmailConfigPasswordRequest(
    new DiscoverEmailConfigPassword(
        "example@gmail.com", true, null, "example.password")));
```
You can also provide `login` if it is not same as `address`.
#### Discover using OAuth 2.0
To discover email configuration using OAuth 2.0 use [discoverEmailConfigOauth](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#discoveremailconfigoauth) method:
```php
$configs = $api->discoverEmailConfigOauth(new DiscoverEmailConfigOauthRequest(
    new DiscoverEmailConfigOauth("example@gmail.com", true, null,
    "your client id", "your client secret", "your refresh token")));
```
You can provide `login` if it is not same as `address`. You can also provide `request_url` (an URL to obtain an access token). For some servers `request_url` is discovered automatically.