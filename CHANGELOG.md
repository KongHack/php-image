# Change Log
All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased](https://github.com/KongHack/php-image)
- Removed weekly image rebuilds. Run the workflow manually on `main` to pick up upstream patches between pushes.



## [1.0.5](https://github.com/KongHack/php-image/releases/tag/1.0.5)
- Require PHP 8.4.29 and 8.5.14 on their respective image lines.
- Update the MongoDB extension to 1.21.16 on PHP 8.4 and 8.5.



## [1.0.4](https://github.com/KongHack/php-image/releases/tag/1.0.4)
- Require PHP 8.4.27 or 8.5.12 to address CVE-2026-109618 and CVE-2026-109619.
- Build pinned extensions from their upstream release archives so a PECL outage
  cannot block security rebuilds or silently leave an image missing extensions.



## [1.0.3](https://github.com/KongHack/php-image/releases/tag/1.0.3)
- Publish images for `linux/amd64` only and remove ARM emulation from the build workflow.



## [1.0.2](https://github.com/KongHack/php-image/releases/tag/1.0.2)
- Add OpenSSH Client to install stack. Use case is composer updates without dist packages



## [1.0.1](https://github.com/KongHack/php-image/releases/tag/1.0.1)
- Pin the MongoDB PHP extension to the compatible 1.21 release line.


## [1.0.0](https://github.com/KongHack/php-image/releases/tag/1.0.0)
- @GameCharmer Initial Release
