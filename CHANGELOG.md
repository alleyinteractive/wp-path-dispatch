# Changelog

All notable changes to `Create PHP Package` will be documented in this file.

## v2.0.0

- The minimum PHP version is now 8.3. CI tests PHP 8.3, 8.4, 8.5 and 8.6.
- `Path_Dispatch::add_query_var()` now returns the value unchanged when `query_vars` passes something other than an array, instead of throwing a type error.

## v1.1.0

- Added PHPStan testing.
- Use Mantle's [`terminate_request`](https://mantle.alley.com/docs/features/support/helpers#terminate_request) helper to terminate requests if available.

## v1.0.1

- Fix bug with undefined `$args` variable.

## v1.0.0 - 2023-02-07

- Initial release of standalone package.
