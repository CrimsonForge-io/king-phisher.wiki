King Phisher version 1.3.0 introduced a plugin system to allow users to load
additional functionality into the King Phisher client. Plugins are available
from the [king-phisher-plugins] repository.

### Installing Plugins
To install a plugin, copy the file into the `$HOME/.config/king-phisher/plugins`
folder. The folder needs to be created if it does not already exist. After the
plugin has been copied, open the `Tools > Plugin Manager` window to enable it.

![The Plugin Manager Window](https://raw.githubusercontent.com/securestate/king-phisher/screenshots/plugin-manager.png)

Some plugins may have compatibility constraints such as:
 * Minimum version of King Phisher
 * Additional Python packages

Plugins which do not have their compatibility requirements met will not be
able to be used. The specific requirements which are present and missing
can be seen by clicking the "Compatible:" link within the "Plugin Information"
section of the manager window.

### Writing Plugins
To get started with writing a plugin, please see the [developer documentation].

[developer documentation]: https://king-phisher.readthedocs.io/en/latest/plugins/index.html
[king-phisher-plugins]: https://github.com/securestate/king-phisher-plugins