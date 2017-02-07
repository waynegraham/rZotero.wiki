# API methods

These are based on the [Zotero Web API v3 specs](https://www.zotero.org/support/dev/web_api/v3/start)

```
$$BASE_URL=https://api.zotero.org
```

## Authentication

* Requires an API key for non-public libraries.
* OAuth (1a) is used for key exchange (https://www.zotero.org/support/dev/web_api/v3/oauth)
  * OAuth Endpoints: 
    - Temporary Credential Request: https://www.zotero.org/oauth/request
    - Token Request URI: https://www.zotero.org/oauth/access
    - Resource Owner Authorization URI: https://www.zotero.org/oauth/authorize


## Dependencies

- [oauth](http://www.rubydoc.info/gems/oauth/0.5.1) - for managing user keys
- [faraday](http://www.rubydoc.info/gems/faraday/0.9.2) - HTTP client for web requests

## TODO:

- Docs on registering an application (https://www.zotero.org/oauth/apps)