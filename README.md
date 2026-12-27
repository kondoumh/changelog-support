# changelog-support

Visual Studio Code extension for support Writing ChangeLog.

Note:
Rather than writing software changes, I assume that we will use the ChangeLog form for taking notes.

## Features

- ChangeLog syntax highlighting
- Insert headline (date & mail address)
- Insert item(tag) set (for weekday / weekend)
- Snippet for input item(tag and statement)
- Outline support for ChangeLog sections and items
- File name and token completion for GNU-style entries (including continued `(symbol):` lines)
- Go to Definition support for file names and referenced tokens (including comma-separated and inline references)

### insert items

![insert](./asset/insert.gif)

### snippet

![snippet](./asset/snippet.gif)

## Extension Settings

This extension contributes the following settings:

- `changelog.mailAddress`: your mail address for headline
- `changelog.weekdayItems`: items(tags) you use in weekday.
- `changelog.weekendItems`: items(tags) you use in weekend.
- `changelog.dayOfWeekLang`: locale for displaying the day of week. `en`, `ja`, or `none`. default `en`.
- `changelog.outlineShowBulletItems`: show bullet item tags in Outline. default `true`.

example:
```json
"changelog.mailAddress": "your@mail.address",
"changelog.weekdayItems": [
    "task",
    "meeting",
    "development"
],
"changelog.weekendItems": [
    "driving",
    "fishing"
],
"changelog.dayOfWeekLang": "ja",
"changelog.outlineShowBulletItems": true
```

ChageLog image

```
2018-06-08 金  <kondoh@local>

	* task:チケット更新
	* meeting:仕様検討
	UI コンポーネントの振る舞い変更
	* development:
	バリデーション機能実装
```

## Publishing

This repository supports co-publishing to:

- VS Code Marketplace
- Open VSX Registry

Automatic publish is configured in [publish-extension.yml](./.github/workflows/publish-extension.yml).
The workflow builds a VSIX once, then publishes it in separate jobs for each registry.
After both registries publish successfully, it creates the GitHub Release with the VSIX attached.

### Required GitHub Actions secrets

- `VSCE_PAT`: Personal access token for VS Code Marketplace publish
- `OVSX_PAT`: Personal access token for Open VSX publish

### Trigger

Push a version tag (for example `v0.3.2`) after updating `package.json` version.
The workflow verifies that tag version and `package.json` version match before publishing.
