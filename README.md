# SurfacePHP Editor

Native code editor and diff viewer. Install `surfacephp/editor` from a private Composer repository
and rebuild your native app. The package selects the NSH `editor`
feature through Composer metadata. It requires a feature-aware SurfacePHP SDK.

```php
use Surface\Editor\Editor;

Editor::view('code', 'echo 42;', language: 'php');
```

Use defaultValue for initial content and the change callback for edits. Editor::diff compares two strings.

Use the returned node in your SurfacePHP component tree.
