<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.png">
  <img src="banner.png" alt="fiita: self-hosted image server that understands imgix URLs" width="100%">
</picture>

**fiita is a self-hosted image server that understands imgix URLs.** Point your image host at fiita instead of imgix. The paths and the query parameters stay the same.

- **One fast program:** written in Rust, with libvips for the image work. Run it with Docker, on a Linux server or on a Mac.
- **The imgix parameters:** resize, crop, colour, text, watermarks, masks, formats (AVIF, WebP, JPEG XL, …), signed URLs, and face detection with a built-in model.
- **Easy to manage:** a settings page, a JSON API and an MCP server, so AI assistants can manage it too.

fiita is not affiliated with imgix. imgix is a trademark of its owner.
