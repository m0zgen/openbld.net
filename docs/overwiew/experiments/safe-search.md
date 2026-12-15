---
sidebar_position: 1
---

# SAFE Search

**OpenBLD SAFE** helps parents limit explicit content in search results. It uses DNS to turn on the built-in family filters in Google, Bing, Yandex and DuckDuckGo. Each search engine decides which results to hide.

:::note

SAFE is rolling out gradually. Availability may vary by server.

:::

## Choose a profile

- **SAFE** enables filtered search on supported search engines. Use it on a shared computer to reduce the chance of seeing explicit images in search results.
- **KID** also blocks access to domains on OpenBLD’s adult content and escort services lists, even when someone opens a link directly.

## DNS settings

| Profile | DNS over HTTPS (DoH) | DNS over TLS (DoT) |
| --- | --- | --- |
| SAFE | `https://safe.openbld.net/dns-query` | `safe.openbld.net` |
| KID | `https://kid.openbld.net/dns-query` | `kid.openbld.net` |

### Chrome on a computer

1. Open `chrome://settings/security` in Chrome.
2. Turn on **Use secure DNS** and choose a custom provider.
3. Paste the full DoH URL for your profile. For SAFE, use `https://safe.openbld.net/dns-query`.

This setting applies only to Chrome.

### Android

1. Open **Settings** and search for **Private DNS**.
2. Select **Private DNS provider hostname**.
3. Enter `safe.openbld.net` or `kid.openbld.net` and save. Leave out `https://` and `/dns-query`.

## Check that the filter is active

Open [Google SafeSearch](https://www.google.com/safesearch) before and after setup in the same browser. With SAFE active, look for **Filter** and a lock icon. An account or network policy can also lock this setting.

If nothing changes, restart the browser and check whether it uses a different DNS provider from the one you configured on the device.

:::tip

Search filters can miss some results. They do not control what appears inside a website or app after you open it.

:::
