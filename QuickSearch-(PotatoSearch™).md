From https://marketplace.firefox.com/search/ you can include any of the following search keywords. You can also compound keywords (e.g., `:free :packaged maps` to show free packaged apps related to "maps").

Searching for ``:help`` will bring up this page.

# Reference

<dl>

<dt><code>:offline</code></dt>
<dd>Return all apps offering graceful offline support (i.e., packaged apps and apps that have defined an `appcache_path` in their manifests)</dd>

<dt><code>:online</code></dt>
<dd>Return all apps requiring an online network connection</dd>

<dt><code>:desktop</code></dt>
<dd>Return all apps compatible on desktop</dd>

<dt><code>:mobile</code></dt>
<dd>Return all apps compatible on Firefox for Android phones</dd>

<dt><code>:tablet</code></dt>
<dd>Return all apps compatible on Firefox for Android tablets</dd>

<dt><code>:firefoxos</code></dt>
<dd>Return all apps compatible on Firefox OS devices</dd>

<dt><code>:hosted</code></dt>
<dd>Return all hosted apps</dd>

<dt><code>:packaged</code></dt>
<dd>Return all packaged apps</dd>

<dt><code>:privileged</code></dt>
<dd>Return all privileged packaged apps</dd>

<dt><code>:free</code></dt>
<dd>Return all free apps</dd>

<dt><code>:free-inapp</code></dt>
<dd>Return all free apps with in-app purchases</dd>

<dt><code>:premium</code><br><code>:paid</code></dt>
<dd>Return all paid apps</dd>

<dt><code>:premium-inapp</code><br><code>:paid-inapp</code></dt>
<dd>Return all paid apps with in-app purchases</dd>

<dt><code>:premium-other</code><br><code>:paid-other</code></dt>
<dd>Return all paid apps using an other payment system (i.e., not via the Marketplace)</dd>

<dt><code>:cat=&lt;category_slug&gt;</code></dt>
<dd>Return all games (e.g., <code>:cat=games</code> for Games)</dd>

<dt><code>:manifest=&lt;manifest_url&gt;</code></dt>
<dd>Filters by manifest URL; this requires an exact match and should only return a single result if a match is found</dd>

<dt><code>:pro=&lt;profile&gt;</code></dt>
<dd>Filters by a <a href="http://firefox-marketplace-api.readthedocs.org/en/latest/topics/search.html#feature-profile-label">feature profile</a>, which describes the features to filter by</dd>

<dt><code>:languages=&lt;language(,language,...)&gt;</code></dt>
<dd>Filters apps by a supported language; language codes should be provided in ISO 639-1 format, using a comma-separated list if supplying multiple languages</dd>

<dt><code>:language=&lt;language(,language,...)&gt;</code> <code>:lang=&lt;language(,language,...)&gt;</code> <code>:langs=&lt;language(,language,...)&gt;</code></dt>
<dd>Alias for <code>:languages=&lt;language(,language,...)&gt;</code></dd>

<dt><code>:region=&lt;region&gt;</code></dt>
<dd>Filters apps by a supported region; region code should be provided in ISO 3166 format (e.g., <code>pl</code>)</dd>

<dt><code>:sort=&lt;field(,field,...)?&gt;</code></dt>
<dd>Sort by one or more fields: <code>downloads</code>, <code>rating</code>, <code>price</code>, <code>reviewed</code>, separated by commas (e.g., <code>:sort=downloads</code> or <code>:sort=downloads,price</code>; sorts by relevance by default</dd>

<dt><code>:popular</code></dt>
<dd>Alias for <code>:sort=downloads</code></dd>

<dt><code>:new</code></dt>
<dd>Alias for <code>:sort=reviewed</code></dd>

<dt><code>:tarako</code></dt>
<dd>Only return apps available on the Tarako device.</dd>

</dl>


# Navigation

Some views can be navigated to via the search box.

* `:categories`
* `:debug`
* `:debug_features`
* `:feedback`
* `:homepage`
* `:new_apps`
* `:newsletter`
* `:popular_apps`
* `:privacy`
* `:recommended`
* `:settings`
* `:terms`
