The King Phisher server hosts HTML content from the directory configured as the web_root. It tracks users and associates them with campaigns by monitoring request parameters and using cookies.

Dynamic content is supported through the powerful Jinja2 template engine. For more information on writing dynamic HTML pages for use with King Phisher, see the [Templates](Templates) wiki page.

## Configuring Landing Pages
Landing pages are HTML pages which are presented to users when they are enticed to click a link from a message. The content of these pages can be anything from informing the user of the phishing attempt and educating them to presenting the user with a fake login page in an attempt to harvest credentials.

The [King Phisher Templates](https://github.com/securestate/king-phisher-templates/tree/master/Website_Templates) repo contains a variety of example landing pages. The examples are a good place to get started with seeing how
content should be created.

### Adding The King Phisher JS Hook
When creating a new landing page, the King Phisher javascript resource ```/kp.js``` should be included in the html head tags. This resource is used to facilitate injecting dynamic javascript (such as BeEF hooks) into pages that are served to victims. This resource can be included with a simple script tag such as ```<script src="/kp.js" type="text/javascript"></script>```. In the case of landing pages created using King Phisher's integrated [page cloning](Web-Cloning) functionality, the ```/kp.js``` script will automatically be spliced into the resulting HTML.

### Pages For Harvesting Credentials
King Phisher can be used to harvest credentials as part of a social engineering attack when a user visits the page. The login page needs to be written in such a way that a "username" and a "password" parameter are sent to any resource on the King Phisher server via either a GET or POST request. The server will then record the values of these parameters in the campaign database.

### Pages For Exploitation
Server pages can also host any javascript including [BeEF hooks](https://github.com/beefproject/beef) which can facilitate launching browser based exploits. While javascript can be placed directly in any HTML content in the web root, a BeEF hook URL can be set through the client's GUI configuration dialog. By setting the BeEF hook through the King Phisher configuration, clients will load the hook on all pages which load the King Phisher javascript resource.

## Configuring The Web Root
The King Phisher server setting `require_id` can be configured to true to only serve pages when a resource is requested with a uid that can be associated with a campaign. This helps to prevent undesired attention to the landing pages. With the `require_id` setting enabled, users will not be able to directly visit a landing or view site content
without first getting a valid uid (for example by clicking a link from a sent email).

Additionally the server setting `vhost_directories` can be enabled to divide the web root into sub-directories based on the requested VHOST. This is useful when multiple DNS entries are pointing to the same server. For example if a request is received with a VHOST of "example.com" and the `web_root` setting is configured to "/var/www" then "/var/www/example.com" will be used as the web root for the request.
