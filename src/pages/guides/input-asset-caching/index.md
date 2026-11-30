---
title: Input Asset Caching with InDesign API
description: Introducing input asset caching for InDesign API and how to disable it for a job or organization.
keywords:
  - Adobe InDesign API
  - input assets
  - asset caching
  - assetCache
hideBreadcrumbNav: true
---

# Input Asset Caching

InDesign API introduces input asset caching, a feature that allows previously downloaded input assets to be reused across jobs. This may improve performance in certain scenarios.

Input asset caching is supported for files ranging from 1 MB to 100 MB.

File size limits and supported file extensions for input asset caching are subject to change. Any changes will be updated in the documentation.

Caching is enabled by default unless disabled for your organization or an individual job. It does not change asset content, asset format, or job output. If caching is unavailable or an asset cannot be safely identified for caching, InDesign API downloads the asset from its source URL.

## How caching settings work together

Organization-level settings take precedence over job-level settings:

- **Organization level:** Your organization can disable caching for all its jobs. Job parameters cannot override an organization-level disablement.
- **Job level:** When your organization allows caching, you can disable it for an individual job by setting `params.generalSettings.assetCache.enabled` to `false`.

In the table below, **Job setting** refers to `params.generalSettings.assetCache.enabled`.

| Organization setting | Job setting | Effective caching behavior |
| --- | --- | --- |
| Disabled | `true`, `false`, or omitted | Disabled |
| Enabled | `false` | Disabled |
| Enabled | `true` or omitted | Enabled |

**Setting `enabled` to `true` does not force caching on.** For example, if caching is disabled for your organization, it remains disabled even when your request includes `"assetCache": { "enabled": true }` inside `params.generalSettings`.

## Control caching for a job

Set `params.generalSettings.assetCache.enabled` to `false` to disable caching for a job. This setting applies to the whole job; you do not need to configure each asset separately.

The following example disables caching for a [Rendition API](../working-with-rendition-api/index.md) request:

```json
{
  "assets": [
    {
      "source": {
        "url": "<PRE-SIGNED URL FOR DOCUMENT>"
      },
      "destination": "document.indd"
    }
  ],
  "params": {
    "generalSettings": {
      "assetCache": {
        "enabled": false
      }
    },
    "targetDocuments": [
      "document.indd"
    ],
    "outputMediaType": "application/pdf"
  }
}
```

Keep the other parameters required by the API you are calling. See the [API reference](../../api/index.md) for request schemas.

### Cache settings

| Property | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `params.generalSettings.assetCache.enabled` | boolean | No | `true` | Set to `false` to disable caching for the job. A value of `true` allows caching only when it is also enabled for your organization. |

The `assetCache` object is optional. If `generalSettings`, `assetCache`, or `enabled` is omitted, the job-level setting defaults to `true`.

## Disable caching for your organization

To disable caching for your organization, contact the InDesign APIs team at [sharewithID@adobe.com](mailto:sharewithID@adobe.com). This disables caching for all jobs in your organization. You do not need to update each job request.

## Data handling

Cached copies of input assets may be retained for up to **24 hours** or until the asset's pre-signed URL expires, whichever is sooner.

Continue to provide valid [pre-signed URLs](../../getting-started/concepts/index.md#pre-signed-urls) for your input assets. Caching is not a replacement for maintaining access to the source assets.
