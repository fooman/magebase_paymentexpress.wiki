### Enable all logging/debugging in the Magento Back-end

system wide logging under System > Configuration > Developer > Enable Logging  
extension specific under System > Configuration > Payment Methods > MageBase DPS (enable for PxPay and PxPost accordingly) 

This will create entries in the database table magebase_dps_debug for all communication with the DPS servers. You will also get a new log file under var/log starting with magebasedps.

Please supply these when asking for support. !!! ATTENTION these contain your dps username and password (credit card data should already be filtered) - blank these out before posting them publicly!!! 

### Error Messages

`Unable to Connect to ssl://sec.paymentexpress.com:443. Error #0: php_network_getaddresses: getaddrinfo failed: Temporary failure in name resolution`

This error indicates that your server can't connect to the payment express servers. This is an issue on the networking layer and your system admin or webhost needs to address this.


MageBaseDps failed with exception - see exception.log

And the following entry in var/log/exception.log  
`Can't retrieve result from GET variable result. Check your server configuration.`

One possible culprit is a too strict setting for php suhosin. Change your suhosin.ini to include the last line. The other lines are helpful when saving large amounts of data from the Magento back-end

```
suhosin.request.max_vars        = 1500
suhosin.post.max_vars           = 1500
suhosin.get.max_value_length    = 4096
```
