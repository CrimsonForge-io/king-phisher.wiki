King Phisher version 1.3.0 introduced a plugin system to allow users to load
additional functionality into the King Phisher client. Plugins are available
from the [king-phisher-plugins] repository.

### Installing Plugins
To install a plugin, place the file into the
`$HOME/.config/king-phisher/plugins` folder. After the plugin has been copied,
open the `Tools > Plugin Manager` window to enable it. Some plugins may have
compatibility constraints such as:
 * Minimum version of King Phisher
 * Additional Python packages

Plugins which do not have their compatibility requirements met will not be
able to be loaded. The specific requirements which are present and missing
can be seen within the "Plugin Information" section of the manager window.

### Writing Plugins
To get started with writing a plugin, please see the [developer documentation].

[developer documentation]: http://king-phisher.readthedocs.io/en/latest/plugins.html
[king-phisher-plugins]: https://github.com/securestate/king-phisher-plugins