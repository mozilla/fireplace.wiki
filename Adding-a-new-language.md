1. Make sure the language is properly [set up in Zamboni](https://github.com/mozilla/zamboni/blob/master/mkt/settings.py#L214).
2. Copy the `locale/templates/` directory for the locale code of your choice `locale/foo/`.
3. Update the [list of supported languages](https://github.com/mozilla/fireplace/blob/master/hearth/media/js/l10n.js#L3) and upstream that to [Commonplace](https://github.com/mozilla/commonplace/blob/master/src/media/js/l10n.js#L3).
4. If the language is regionally-specific (e.g. `xx-YY` instead of just `xx`), update [the expander](https://github.com/mozilla/fireplace/blob/master/hearth/media/js/l10n.js#L13) as well and upstream that to Commonplace.
5. If legal documents have been written, update [the list of legal doc translations](https://github.com/mozilla/fireplace/blob/master/hearth/media/js/marketplace.js#L75).
6. Update the list of legal doc translations in the [Webpay code](https://github.com/mozilla/webpay/blob/master/media/js/id.js#L21).
7. Update the manifests:
 1. In [yulelog](https://github.com/mozilla/fireplace/blob/master/yulelog/manifest.webapp#L23)
 2. In [fireplace](https://github.com/mozilla/fireplace/blob/master/hearth/manifest.webapp#L22)

## Yule Log

When translations become available:

1. Update [the list of locales](https://github.com/mozilla/fireplace/blob/master/yulelog/main.js#L110)
2. Update [the translations](https://github.com/mozilla/fireplace/blob/master/yulelog/main.js#L136)