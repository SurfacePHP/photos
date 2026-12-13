# SurfacePHP Photos

Native photo library access and picker. Install `surfacephp/photos` from a private Composer repository
and rebuild your native app. The package selects the NSH `photos` and `files`
features through Composer metadata. It requires a feature-aware SurfacePHP SDK.

```php
use Surface\Photos\Photos;

Photos::pick($then, limit: 1, maxDimension: 1280, quality: 0.85);
```

`pick()` opens the system image chooser. It returns a list of images with
`name`, `mime`, `width`, `height`, `size`, `status` and `base64`; cancellation
returns an empty list. On Android this does not require broad media access.
`pickerAvailable()` refers only to the embedded `PhotosPicker` view (iOS 17+).
Check `access()` and `requestAccess()` before listing assets with `recent()`.

Asynchronous calls return a request ID. `$then` receives the result and a nullable error string.
