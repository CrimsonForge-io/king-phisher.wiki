Welcome to the King Phisher wiki!

# Overview
King Phisher is a tool for testing and promoting user awareness by simulating
real world phishing attacks. It features an easy to use, yet very flexible
architecture allowing full control over both emails and server content.
King Phisher can be used to run campaigns ranging from simple awareness
training to more complicated scenarios in which user aware content is served
for harvesting credentials.

King Phisher is only to be used for legal applications when the explicit
permission of the targeted organization has been obtained.

## Documentation [![Documentation Status](https://readthedocs.org/projects/king-phisher/badge/?version=latest&style=flat-square)](http://king-phisher.readthedocs.org/en/latest)
The intention of this wiki is to hold documentation useful for the users of King Phisher. Advanced users looking to modify the source code should look through the technical documentation available on [ReadTheDocs](https://king-phisher.readthedocs.org/en/latest/). Furthermore the documentation contained within this wiki is for the latest, often upcoming release of King Phisher. As such, some features may be documented and discussed within the wiki that are not yet available on the master branch. To beta test new features, please use git to check out the **dev** branch.

## Why Use King Phisher
### Easy Setup
King Phisher uses a SQLite database making it easier and faster to setup with no
dependencies on other services. Additionally King Phisher uses the packaged web
server that comes standard with Python making configuring a separate instance
unnecessary.

### Open Source
The Python programming language makes it possible to modify the King Phisher
source code to suite the specific needs of the user. Alternatively end users
not interested in modifying the source code are welcome to
[open an issue](https://github.com/securestate/king-phisher/issues) and request
a feature. Users are able to run campaigns are large as they like, as often as
they like.

### No Web Interface
No web interface makes it more difficult for prying eyes to identify that the
King Phisher server is being used for social engineering.
