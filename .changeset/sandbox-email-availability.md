---
"emdash": patch
"@emdash-cms/cloudflare": patch
"@emdash-cms/sandbox-workerd": patch
---

Fixes sandboxed plugins with the `email:send` capability so `ctx.email` is `undefined` until an email provider is configured on the site, matching native plugins and `PluginContext` documentation.
