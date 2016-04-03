# Coding Style

This page contains guidelines for coding styles, those styles must be applied to
the code you want to merge, otherwise the merge request will get rejected.

Mostly my style guide is taken from PSR-2, and I will not rewrite all of that
here, so please go read
[it](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md).
Any changes, or additions are listed below:
* There MUST NOT be more than one consecutive blank lines anywhere in the
document.
* Protected members MUST be prefixed by a single underscore to indicate
non-public visibility.
* Private members MUST be prefixed by a double underscore to indicate non-public
visibility.
* Line length soft limit MUST be 80, hard limit 120.
