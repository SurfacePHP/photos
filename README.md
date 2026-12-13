# SurfacePHP Photos

Native photo library access and picker. Install `surfacephp/photos` from a private Composer repository
and rebuild your native app. The package selects the NSH `photos`
feature through Composer metadata. It requires a feature-aware SurfacePHP SDK.

```php
use Surface\Photos\Photos;

Photos::recent($then, limit: 20);
```

Check access and requestAccess before listing assets. Use pickerAvailable before mounting the picker. Library access depends on platform support.

Asynchronous calls return a request ID. `$then` receives the result and a nullable error string.
