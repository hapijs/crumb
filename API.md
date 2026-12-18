
### About

Crumb is used to diminish CSRF attacks using a random unique token that is validated on the server side.

Crumb may be used whenever you want to prevent malicious code to execute system commands, that are performed by HTTP requests. For example, if users are able to publish code on your website, malicious code added by a user could force every other user who opens the page, to load and execute code from a third party website e.g. via an HTML image tag. With Crumb implemented into your hapi.js application, you are able to verify requests with unique tokens and prevent the execution of malicious requests.

### CORS

Crumb has been refactored to securely work with CORS, as [OWASP](https://www.owasp.org/index.php/HTML5_Security_Cheat_Sheet#Cross_Origin_Resource_Sharing) recommends using CSRF protection with CORS.

**It is highly discouraged to have a production servers `cors.origin` setting set to "[\*]" or "true" with Crumb as it will leak the crumb token to potentially malicious sites**


## Usage

```js
  const Hapi = require('@hapi/hapi');
  const Crumb = require('@hapi/crumb');

  const server = new Hapi.Server({ port: 8000 });

  (async () => {
    await server.register({
      plugin: Crumb,

      // plugin options
      options: {}
    });

    server.route({
      path: '/login',
      method: 'GET',
      options: {
        plugins: {
          // route specific options
          crumb: {}
        },
        handler(request, h) {
          // this requires to have a view engine configured
          return h.view('some-view');
        }
      }
    });
  })();
```

For a complete example see [the examples folder](https://github.com/hapijs/crumb/tree/master/example).

## Options

The following options are available when registering the plugin.

### Registration options

  * `key` - the name of the cookie to store the csrf crumb into. Defaults to `crumb`. The crumb isn't tied to a session, so a host sharing the parent domain (e.g. a compromised sibling subdomain) can plant its own crumb cookie, setting `SameSite` or signing the cookie doesn't prevent it. When the server is only reached over https, prefer a `'__Host-crumb'` key, browsers then only accept the cookie when this exact host sets it without a `Domain`, see [cookie prefixes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#cookie_prefixes). It requires keeping `isSecure`, `path: '/'` and no `domain` in `cookieOptions`, otherwise browsers drop the cookie and every validation fails. The key is also the default payload and view context key, set the route `key` on each route that renders or receives the crumb to keep using `crumb` there, note that a route configuration enables crumb generation on that route even when `autoGenerate` is `false`.
  * `size` - the length of the crumb to generate. Defaults to `43`, which is 256 bits, see [cryptile](https://hapi.dev/module/cryptiles) for more information.
  * `autoGenerate` - whether to automatically generate a new crumb for requests. Defaults to `true`.
  * `addToViewContext` - whether to automatically add the crumb to view contexts as the given key. Defaults to `true`.
  * `cookieOptions` - storage options for the cookie containing the crumb, see the [server.state()](https://hapi.dev/api#server.state()) documentation of hapi for more information. Defaults to `cookieOptions.path=/`, the rest comes from the server's `state` settings, which default to e.g. `isSecure: true`, `isHttpOnly: true` and `isSameSite: 'Strict'`.
  * `headerName` - specify the name of the custom CSRF header. Defaults to `X-CSRF-Token`.
  * `restful` - RESTful mode that validates crumb tokens from *"X-CSRF-Token"* request header for **POST**, **PUT**, **PATCH** and **DELETE** server routes. Disables payload/query crumb validation. Defaults to `false`.
  * `skip` - a function with the signature of `function (request, h) {}`, which when provided, is called for every request. If the provided function returns true, validation and generation of crumb is skipped. Defaults to `false`.
  * `enforce` - defaults to true, using enforce with false will set the CSRF header cookie but won't execute the validation
  * `logUnauthorized` - whether to add to the request log with tag 'crumb' and data 'validation failed' (defaults to false)
  * `allowDuplicates` - whether to validate against the first crumb cookie when the request carries several cookies named after `key`, rather than rejecting the request. The order of duplicates is decided by the browser, and a cookie planted from a sibling subdomain can come first, so enabling it lets such a cookie bypass the CSRF protection. It only helps clients reading the cookie themselves, the view context and `generate()` still get all the values. Defaults to `false`.
  
### Routes configuration

Additionally, some configuration can be passed on a per-route basis. Disable Crumb for a particular route by passing `false` instead of a configuration object.

  * `key` - the key used in the view contexts and payloads for the crumb. Defaults to `plugin.key`.
  * `source` - can be either `payload` or `query` specifying how the crumb will be sent in requests. Defaults to `payload`.
  * `restful` - an override for the server's 'restful' setting. Defaults to `plugin.restful`.
