---
layout: default
title: Installation
pagename: installation
lang: en
---

{% include warning title="Currently incomplete" content="Ideally, this would be as informative as tk-natron's README" %}

After [taking over the project configurations][] ([see also here][]):

1. Go to where you installed the project configurations.
2. Copy/integrate the `yml` files in the `config` folder into the
   `config` folder.

   Relative to the below picture:

   - `config/core/templates.yml` goes into "Templates" `templates.yml`
   - `config/env/*` goes into "Artist Environments" folders

   ![config folder][]

3. Cache the updated the apps/framework/engine locations using the
   `tank cache_apps` command in the project configurations folder.

   Relative to the above image, it is the "Tank command" executable/program.

   ```bash
   ./tank cache_apps
   ```


[config folder]: https://raw.githubusercontent.com/shotgunsoftware/developer.shotgunsoftware.com/846e31710bd386715a3330511fe8607786081424/docs/images/toolkit/learning-resources/tutorial/image_11.png
[taking over the project configurations]: https://developer.shotgunsoftware.com/cb8926fc/?title=Pipeline+Tutorial#taking-over-the-project-config
[see also here]: https://support.shotgunsoftware.com/hc/en-us/articles/115000067493-Integrations-Admin-Guide#Taking%20over%20a%20Pipeline%20Configuration
[tk-natron's README]: https://github.com/diegogarciahuerta/tk-natron/blob/master/README.md
