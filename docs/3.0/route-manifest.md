---
title: 'Route manifest'
description: 'Validate Storyblok routes from a cached manifest without calling Storyblok on each request, and refresh it on deploy, on a schedule or from publish webhooks in Laravel 11, 12, and 13.'
---

# Route manifest

---

The route manifest is an optional, cached list of the paths that exist in your Storyblok space. The `ValidateStoryblokRoute` middleware uses it to return a 404 for unknown URLs without calling Storyblok on every request. The manifest also stores basic page metadata, which you can use for things like sitemaps.

The manifest is only built when you call `refresh()` or run `ls:routes:refresh`. Lookups, the middleware and `ls:routes:list` only read the cache.

## Enabling the manifest {#enabling}

The feature is off by default. Enable it in `config/storyblok.php`:

```php
'routes' => [
    'enabled' => true,
    'content_types' => null,
    'cache' => [
        'key' => 'storyblok.routes',
        'ttl' => null,
    ],
    'failure' => 'allow',
    'exclude' => [],
],
```

Then build the manifest. The refresh uses your existing `api_public_key`, or `api_preview_key` when `draft` is true:

```bash
php artisan ls:routes:refresh
```

On success the command prints the number of stories retrieved, filtered and discovered:

```
Retrieved: 240
Filtered: 7
Discovered: 233
```

Run `php artisan ls:routes:list` to see the cached version, when it was generated, the count and every path.

## Content types {#content-types}

Set `content_types` to limit the manifest to specific components. `null` or an empty array includes every content type. The component filter is sent to Storyblok, so only matching stories are fetched.

```php
'content_types' => ['page', 'article'],
```

## Draft and published {#draft-published}

The manifest uses `version=draft` when `storyblok.draft` is true and `version=published` otherwise. Each version has its own cache key, so draft and published manifests never share an entry.

## Catch-all route {#catch-all-route}

Add the middleware to your catch-all route in `routes/web.php`. Keep the catch-all as the last route in the file.

```php
use Riclep\Storyblok\Http\Controllers\StoryblokController;
use Riclep\Storyblok\Http\Middleware\ValidateStoryblokRoute;

Route::get('/{slug?}', [StoryblokController::class, 'show'])
    ->where('slug', '(.*)')
    ->middleware(ValidateStoryblokRoute::class);
```

The middleware is never registered automatically, so routes without it are not validated. Paths that are not in the manifest receive a 404. If there is no manifest, the `failure` setting decides what happens (see [failure behaviour](#failure-behaviour)).

> [!NOTE]
> When `storyblok.edit_mode` is true the middleware passes the request through without reading the manifest. The package sets this for signed Visual Editor requests and Live Preview requests.

## Refreshing the manifest {#refreshing}

The manifest is only updated by a refresh, so you need to decide when that happens. Common options are a deploy step, a schedule or your publish webhook.

### After deploys {#refreshing-deploys}

Add the refresh to your deployment script so the manifest matches the content you have just deployed:

```bash
php artisan ls:routes:refresh
```

### On a schedule {#refreshing-scheduler}

Add the command to `routes/console.php`:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('ls:routes:refresh')->hourly();
```

If a refresh fails the command prints the error and exits with a non-zero code. The existing manifest is kept.

### From an existing webhook or event {#refreshing-webhook}

The publish webhook dispatches `StoryblokPublished` and `StoryblokUnpublished`, and the package does not listen to them for the route manifest. Create a listener in your application that refreshes the manifest:

```php
namespace App\Listeners;

use Riclep\Storyblok\Events\PublishingEvent;
use Riclep\Storyblok\Routes\StoryblokRoutes;

class RefreshRouteManifest
{
    public function __construct(protected StoryblokRoutes $routes) {}

    public function handle(PublishingEvent $event): void
    {
        $this->routes->refresh();
    }
}
```

Register it in `App\Providers\AppServiceProvider` next to the existing webhook listeners:

```php
use App\Listeners\RefreshRouteManifest;
use Illuminate\Support\Facades\Event;
use Riclep\Storyblok\Events\StoryblokPublished;
use Riclep\Storyblok\Events\StoryblokUnpublished;
use Riclep\Storyblok\Listeners\ClearCache;

public function boot(): void
{
    Event::listen(
        StoryblokPublished::class,
        ClearCache::class,
    );

    Event::listen(
        StoryblokPublished::class,
        RefreshRouteManifest::class,
    );

    Event::listen(
        StoryblokUnpublished::class,
        ClearCache::class,
    );

    Event::listen(
        StoryblokUnpublished::class,
        RefreshRouteManifest::class,
    );
}
```

> [!NOTE]
> `refresh()` fetches every story and does not use the webhook payload. A failed refresh is logged and the existing manifest is kept.

## Sitemap {#sitemap}

`entries()` returns the manifest routes keyed by path, with their metadata. It returns `null` when there is no manifest, so the example below falls back to an empty list.

```php
use Illuminate\Support\Facades\Route;
use Riclep\Storyblok\Routes\StoryblokRoutes;

Route::get('/sitemap.xml', function (StoryblokRoutes $routes) {
    return response()
        ->view('sitemap', ['entries' => $routes->entries() ?? []])
        ->header('Content-Type', 'application/xml');
});
```

Each entry contains `name`, `component`, `created_at`, `first_published_at`, `published_at` and `updated_at`. Any value Storyblok did not return is `null`.

```blade
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
@foreach ($entries as $path => $entry)
    <url>
        <loc>{{ url($path) }}</loc>
        @if ($entry['updated_at'])
        <lastmod>{{ $entry['updated_at'] }}</lastmod>
        @endif
    </url>
@endforeach
</urlset>
```

Save the view as `resources/views/sitemap.blade.php`.

## Using the service {#service}

Resolve `Riclep\Storyblok\Routes\StoryblokRoutes` from the container to read the manifest. Lookups only read the cache and never call Storyblok.

```php
use Riclep\Storyblok\Routes\StoryblokRoutes;

public function show(StoryblokRoutes $routes, string $slug): void
{
    if (! $routes->exists('/'.$slug)) {
        abort(404);
    }

    $entry = $routes->entry('/'.$slug);
}
```

The main methods are:

- `all()` returns the list of paths, or `null` when there is no manifest.
- `entries()` returns the paths with their metadata, or `null` when there is no manifest.
- `entry(string $path)` returns the metadata for one path, or `null`.
- `exists(string $path)` returns whether the path is valid. With no manifest it follows the `failure` setting.
- `refresh()` rebuilds the manifest and returns a `RefreshResult`.
- `clear()` removes the manifest for the current configuration only.

## Live Preview {#live-preview}

When a signed Visual Editor request arrives, the package sets `storyblok.edit_mode` to true before routing, and `storyblok.draft` to true as well. The `LiveContentController` also sets `edit_mode`, without changing `draft`. While `edit_mode` is true, `ValidateStoryblokRoute` passes the request through before it checks the manifest, so editor previews of unpublished pages are not blocked by the manifest.

## Failure behaviour {#failure-behaviour}

- **Failed refresh:** a refresh fails on any non-success response, including HTTP 429, a pagination failure or a story count that does not match the total reported by Storyblok. There are no retries. The existing manifest is kept and the error is logged.
- **No manifest:** the `failure` setting decides what the middleware does. `allow` (the default) lets the request through. `deny` logs the problem and returns a 503 response with a `Retry-After` header of 60 seconds. A missing manifest is never reported as a 404.

```php
'failure' => 'deny',
```

## Limitations {#limitations}

- Multilingual spaces are not supported.
- The Links API, `excluding_fields` and extra content fields are not supported.
- The manifest is only updated by a refresh. Pages published after the last refresh return a 404 through the middleware, and pages removed since then still pass.
- Changing `storyblok.draft`, `content_types` or `cache.key` creates a different cache key. The manifest stored under the old key is not removed and stays until its TTL expires.
- Do not use the manifest for time-based gating, such as a `publish_at` field. The middleware checks the stored paths, not the content's dates.
- Paths are only taken from `path` or `full_slug`. Wildcard paths are not supported.
