# Directory Structure


Github is main version control. The siteleaf theme will only be a copy of what's on github. Hence adding a file or folder to github will not guarantee that it'll be ported back to github. Only forward integration no reverse integration.

## Basic directory structure on Siteleaf

Folder Structure:
  - _includes:
    - folder/file (Must have .html or .liquid)
  - javascripts:
    - application.js
  - stylescheets:
    - application.css
  - images
  - default.html
  - .siteleafignore


## Basic directory structure on Github

Folder Structure:
  - _includes:
    - folder/file (Must have .html or .liquid)
  - assets
  - images
  - default.html
  - .gitignore
  - .siteleafignore