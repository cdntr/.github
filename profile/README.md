# CDNTR

**CDNTR** ([cdn.com.tr](https://cdn.com.tr/en)) has served customers since 2009 and is one of Türkiye's first
CDN providers. One platform for delivering and running web applications:

- **CDN and edge caching**, with HTTP/3, Brotli and edge image optimization (AVIF and WebP)
- **Edge security**: WAF, DDoS protection, bot protection, rate limiting
- **DNS and automatic SSL**
- **Managed WordPress and PHP hosting**
- **Managed Container Apps**: deploy a folder, a Docker image or a `docker-compose.yml`, with managed
  Postgres, MySQL, Redis and NATS add-ons
- **S3-compatible object storage**
- **[`cdnctl`](https://github.com/mediatriple/cdnctl)**, a command-line tool and public API for all of it

Your data stays in the region you choose (Türkiye, Europe or the United States), with a Türkiye-only
processing option, and a data processing agreement on request.

## Examples

| Repository | What it shows |
|---|---|
| [chat-app-s3-demo](https://github.com/cdntr/chat-app-s3-demo) | Real-time chat: Socket.io on Managed Container Apps, messages in Postgres, attachments in S3 via presigned URLs ([guide](https://cdn.com.tr/en/learn/chat-app-with-object-storage), [video](https://youtu.be/qBFssTANINU)) |
| [wordpress-cdnctl-example](https://github.com/cdntr/wordpress-cdnctl-example) | WordPress on CDNTR: edge cache, and precise cache purge from a laptop or CI with cdnctl ([guide](https://cdn.com.tr/en/learn/wordpress-cdn-setup)) |
| [static-site-push-cdn-example](https://github.com/cdntr/static-site-push-cdn-example) | A static site on push CDN with no origin server: build, `cdnctl sync`, purge the HTML, plus an S3 bucket variant ([guide](https://cdn.com.tr/en/learn/cdn-file-storage)) |
| [image-optimization-example](https://github.com/cdntr/image-optimization-example) | Edge image optimization: AVIF and WebP from the same URL, `?w=`/`?h=` resizing, and a script that compares the bytes each browser gets ([guide](https://cdn.com.tr/en/help/cache-security-purge/image-optimization)) |
| [residency-check](https://github.com/cdntr/residency-check) | Check where a hostname is really served from: name servers, visitor addresses, registry country and origin AS, from public data only ([guide](https://cdn.com.tr/en/data-residency-turkey)) |

## Learn more

- [Learn](https://cdn.com.tr/en/learn): guides on CDNs, object storage, containers and web performance
- [Help center](https://cdn.com.tr/en/help) and [cdnctl reference](https://cdn.com.tr/en/help/developers-tools/cdnctl)
- [YouTube @cdntr](https://www.youtube.com/@cdntr) · [Engineering notes on Substack](https://cdntrhq.substack.com)
- [CDNTR Multi-CDN for Amazon CloudFront on AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-7eyeq3hzktzsg)
- Contact: [info@cdn.com.tr](mailto:info@cdn.com.tr)
