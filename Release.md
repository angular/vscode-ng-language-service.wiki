This repository contains two releasable items:

1. [@angular/language-server](https://www.npmjs.com/package/@angular/language-server) NPM package
2. Angular vscode [extension](https://marketplace.visualstudio.com/items?itemName=Angular.ng-template)

Both track the same version in [@angular/language-service](https://www.npmjs.com/package/@angular/language-service) package.  
The former is published to NPM, whereas the latter is published to Visual Studio Marketplace.

# Release Steps

1. Determine the version of `@angular/language-service`.  
   For example, assume it is `x.y.z`.  
   Calculate the experimental version based off that using the following formula:
   ```
   major = 0;
   minor = x * 100 + y;
   patch = z;
   ```
1. Update `version` in [package.json](https://github.com/angular/vscode-ng-language-service/blob/master/package.json)
1. Update `version` [server/package.json](https://github.com/angular/vscode-ng-language-service/blob/master/server/package.json)
1. Look at the master [CHANGELOG](https://github.com/angular/angular/blob/master/CHANGELOG.md), 
   and update the repo's [CHANGELOG](https://github.com/angular/vscode-ng-language-service/blob/master/CHANGELOG.md).  
  Append notable commits in this repository, particularly fixes and features.
1. `git commit -am "release: v0.900.0"`
1. `git tag v0.900.0`
1. `git push upstream && git push upstream --tags`
1. Build the NPM package and vscode extension
   ```shell
   ./scripts/build.sh
   ```
1. Make sure you're logged into Angular NPM account. If not, run the following command:
   ```shell
   npm login --registry https://wombat-dressing-room.appspot.com
   ```
1. Release `@angular/language-server`
   ```shell
   cd dist/server
   npm publish --access public
   ```
1. Release vscode extension from the root of the repository
   ```shell
   yarn vsce publish --packagePath dist/ngls.vsix
   ```