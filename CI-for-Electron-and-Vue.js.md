This project uses [Travis-CI](https://travis-ci.org/) to automatically build Github-pages and Electron releases with [Vue CLI Plugin Electron Builder](https://nklayman.github.io/vue-cli-plugin-electron-builder/)

### Electron
1. The Travis-CI config is based on the sample config provided the docs of [electron-builder > Multi Platform Build](https://www.electron.build/multi-platform-build).
2. Adjust the commands 
3. MacOS of Travis-CI lacked installed ``yarn`` so I [installed yarn using homebrew](https://github.com/Vadammt/Anno-1800-Calculator/blob/releases/.travis.yml#L40) to run ``yarn release``

**Travis-CI Config:**
[Build script](https://github.com/Vadammt/Anno-1800-Calculator/blob/releases/.travis.yml#L29) – 
[Deployment](https://github.com/Vadammt/Anno-1800-Calculator/blob/releases/.travis.yml#L57)


### Github pages
The deployment of Github-pages is nearly identical to the Travis-CI sample [GitHub Pages Deployment](https://docs.travis-ci.com/user/deployment/pages/).

**Travis-CI Config:**
[Build script](https://github.com/Vadammt/Anno-1800-Calculator/blob/releases/.travis.yml#L22) – 
[Deployment](https://github.com/Vadammt/Anno-1800-Calculator/blob/releases/.travis.yml#L50)
