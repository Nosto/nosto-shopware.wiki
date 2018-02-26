If you use Varnish or another full-page cache mechanism, you must exclude certain Nosto blocks (hole punching).

Nosto uses a query parameter to aptly name `nosto` for tracking purposes. You may encounter a cache-miss when the `nosto` query parameter is appended to the URL. This isn't a major issue as the cache will warm up over time but we recommend [modifying your VCL definition to automatically strip the `nosto` query parameter](https://help.nosto.com/manuals/how-can-i-exclude-the-nosto-query-parameter-from-my-varnish-vcl-rules).
