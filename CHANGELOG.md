# Change Log

## [0.3.3] - 2026-12-27
- Add GitHub Actions workflow for co-publishing to VS Code Marketplace and Open VSX Registry
- Split workflow into separate build/publish jobs and publish prebuilt VSIX artifact per registry
- Add publishing documentation and required secrets for automated release
- Create GitHub Releases automatically after Marketplace and Open VSX publishing succeeds
- Improve token completion and go-to-definition for GNU-style function entries
  - support comma-separated function names in `(func1, func2)` lists
  - support continued function lines like `  (func): ...` using the previous bullet filename
  - support go-to-definition from inline references such as `... use in (func_name)`

## [0.3.2] - 2026-11-29
- Add `.vscodeignore` rules to reduce VSIX package size


## [0.3.1] - 2026-10-15
- Improve syntax highlighting patterns and scopes for better theme compatibility
  - support both tab and space indentation in list/tag lines
  - keep highlighting on in-progress bullet entries (for example `* tag` while typing)
  - broaden headline matching for weekday variants (`en` / `ja` / no weekday)
- Pin `@types/vscode` to `1.80.0` to keep it aligned with `engines.vscode`

## [0.3.0] - 2026-10-14
- Add `changelog.dayOfWeekLang: "none"` to insert headline without weekday
- Add Outline integration for ChangeLog sections and items
- Add file name completion for GNU-style `* filename` entries
- Add token completion for `* filename(token` entries
- Add go-to-definition support for filename/token references in bullet entries
- Update dependencies:
  - `dayjs` to `^1.11.23`
  - `@types/vscode` to `^1.140.0`
  - `eslint` to `^8.57.1`

## [0.2.0] - 2023-07-10
- Add placeholder to snippet. 
  - from `* {tag}:` to `* {tag}:{statement}`
- Update dependencies

## [0.1.0] - 2020-04-04
- Support "ChangeLog" as file extension i.e. `foo.ChangeLog`

## [0.0.3] - 2018-12-15
- Fix security alert related to dependent library version

## [0.0.2] - 2018-09-14
- Integrate syntax highliting & snippet
