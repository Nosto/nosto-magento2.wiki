
In order to get Phan up and running, you'll need to install some required PHP 7.0 modules. If you're on a Mac, the simplest way is to install them using Homebrew.

```
brew tap homebrew/homebrew-php
brew install php70-ast
brew install php70-pcntl
```

Once installed, simply reference the `ast.so` and `pcntl.so` shared libraries in your `php.ini`.

## indexer
After updating the MView.xml, you have to switch from "Update on save" to "Update by schedule" once to create the database triggers.