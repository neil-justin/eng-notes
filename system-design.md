# System design notes

## CDN purpose

- CDN is a group of edge servers across regions caching responses close to users.
- Without CDN, every request travels to the origin region.
- First request: user reaches nearest edge. Cache miss makes the edge fetch from origin and store the response.
- Later requests from the same region hit the edge cache and skip the origin round trip.
- Benefits: lower latency for distant users and less load on origin.

## Edge routing

- DNS or anycast routes each user to a nearby edge point of presence.
- Anycast advertises the same CDN IP from many locations, so the network sends the user to a nearby one.
- Edge selected by network proximity, not always geographic distance.

## HTTP caching

- `Cache-Control: max-age=3600` lets browsers and shared caches reuse a response for one hour.
- `s-maxage` sets freshness for shared caches such as a CDN.
- `private` stops shared caches from storing a response. `no-store` stops all caching.
- After TTL expires, the edge revalidates with the origin using ETag or Last-Modified, or fetches fresh content.
- Cache key is usually method, host, path, and query string. `Vary` adds request headers such as `Accept-Encoding` to the key.

## Invalidation and deploys

- Purge removes cached entries by URL or tag, usually with limited rate and propagation delay.
- Versioned asset URLs such as `app.abc123.js` avoid stale cache: a deploy changes the URL, so users fetch the new file.
- HTML usually gets a short TTL so users pick up new asset URLs quickly.

## Origin protection

- Tiered cache routes edge misses through a mid-tier cache, so many edges share one upstream fetch.
- Request collapsing merges concurrent identical misses into one origin request.
- Origin shield is a designated cache layer in front of the origin doing the same job.
- Cache hit ratio measures edge-served requests; low ratio means origin sees most traffic.

## Dynamic content and security

- Dynamic responses can be short-cached or bypassed when personalization makes them uncacheable.
- Edge compute runs code at the edge for routing, auth checks, redirects, and header changes.
- Signed URLs and tokens grant time-limited access to private cached objects.
- CDN terminates TLS near the user, hides the origin IP, absorbs DDoS traffic, and can apply WAF rules.
