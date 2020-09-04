Username is always DNSUpdate  
And password you enter is base64 encoded HMAC-SHA256 of SharedSecret.  
So basically if you use secret test123  
Then password you'll use this:  

```
$ ruby -r base64 -r openssl -e "puts Base64.urlsafe_encode64(OpenSSL::HMAC.digest('SHA256', 'test123', 'DNSUpdate'), padding: false)"
NuZ3zyuc_ageBumzQVrb4JSiurzUlHhCBJ8cVxnBtjg
```
Can see this in test https://github.com/davispuh/DNSUpdater/blob/master/spec/updaters/http_spec.rb#L82