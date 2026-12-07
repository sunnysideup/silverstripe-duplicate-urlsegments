# Breaking changes: 5 -> main

Compared: `5` (ba8c3b4) -> `main` (2f2f242), generated 2026-12-07.

## Summary

The `main` branch targets Silverstripe 6 only and converts the `UrlSegmentFixer` build task to the new command-style BuildTask API (CLI options instead of URL parameters).

## Breaking changes

### PHP

- `Sunnysideup\DuplicateURLSegments\UrlSegmentFixer::run($request)` is removed and replaced by `protected execute(InputInterface $input, PolyOutput $output): int`. Code calling `run()` directly will fail. Call the task through the SS6 task runner/CLI instead.
- The `?go=1` request parameter no longer works. Use CLI options `--go` / `-g` (run for real) and `--max` / `-m` (maximum suffix, default 9). New public method `getOptions()` defines these. The old web link "run for real" is gone; the text output is now plain console output.
- The static config `UrlSegmentFixer.segment` (`urlsegmentfixer`) is removed. The task is now identified by `protected static string $commandName = 'urlsegmentfixer'`. Anything referencing the old `segment` config (for example URLs like `/dev/tasks/urlsegmentfixer`) must switch to the CLI command `sake tasks:urlsegmentfixer` (exact command prefix depends on your SS6 setup).
- The `$enabled` property is replaced by `private static bool $is_enabled`. Subclasses or config that set `enabled` must use `is_enabled`.
- `$title` is now typed `protected string`, and `$description` is now `protected static string`. Subclasses overriding these with untyped or non-static declarations will cause fatal errors.
- Running for real from a non-CLI context now returns `Command::FAILURE`. Output is written via `PolyOutput` rather than `echo`/`DB::alteration_message`.
- `pageObjectToLink()` (protected) no longer returns HTML links in non-CLI mode; it always returns plain `Link(): Title` text. Subclass overrides or consumers expecting HTML will break.
- New method `fixOnePageForExecute()` is added. The existing `fixOnePage()` stays but is no longer used by the task.

### Composer

- `silverstripe/recipe-core` constraint changed from `^4.0 || ^5.0` to `^6.0`. Silverstripe 4 and 5 sites can no longer install this branch. Upgrade to Silverstripe 6 first.
- `silverstripe/framework` `^6.3.10` is now required directly.
