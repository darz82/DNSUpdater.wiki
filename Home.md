Username is always DNSUpdate  
And password you enter is base64 encoded HMAC-SHA256 of SharedSecret.  
So basically if you use secret test123  
Then password you'll use this:  

```
$ ruby -r base64 -r openssl -e "puts Base64.urlsafe_encode64(OpenSSL::HMAC.digest('SHA256', 'test123', 'DNSUpdate'), padding: false)"
NuZ3zyuc_ageBumzQVrb4JSiurzUlHhCBJ8cVxnBtjg
```
Can see this in test https://github.com/darz82/DNSUpdater/blob/30ddb99453b7d2f107554678e0e83c75d2fc19a5/spec/updaters/http_spec.rb#L82