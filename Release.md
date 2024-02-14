This repository contains two releasable items:

1. [@angular/language-server](https://www.npmjs.com/package/@angular/language-server) NPM package  
   This is the LSP server integrated into other clients like vim, emacs, Eclipse, etc.
1. `Angular.ng-template` vscode [extension](https://marketplace.visualstudio.com/items?itemName=Angular.ng-template)  
   This is published to the Visual Studio Marketplace.

# Before the release

Before you do your **first release**:

1. Create a fork of this repository if you don't have one yet.
1. Setup git remotes:
   - `upstream` to point to this repository
   - `origin` to point to your fork

# Release Steps

1. Prepare local environment:
   ```shell
   git checkout main
   git pull upstream main
   yarn
   yarn bazel clean
   ```
1. Determine the next version (`X.Y.Z`) and the appropriate git branch.  
   If publishing a patch version, checkout the patch branch, otherwise checkout the `main` branch.
1. Set a `releaseVersion` variable so you can more easily copy-paste commands: 
   ```shell
   releaseVersion=X.Y.Z
   ```
1. Update `version` in [`package.json`] to `releaseVersion`. 
1. Manually update the version of [@angular/language-service](https://www.npmjs.com/package/@angular/language-service) in [`package.json`] and [`server/package.json`] to the latest. The version in both files must be the same.
1. Update the version of the typescript dependency in package.json to match the upstream Angular repository. In order to do this, you may need to update the `aspect_rules_ts` version in `WORKSPACE` to the latest one from [here](https://github.com/aspect-build/rules_ts/releases). Another option is to specify the version manually and use `ts_integrity`, directions found [here](https://github.com/aspect-build/rules_ts/blob/026cbd1bc4fab6823328b1315329c16e34964648/ts/repositories.bzl#L68-L71).
1. Look at the [CHANGELOG](https://github.com/angular/angular/blob/master/CHANGELOG.md) in `@angular/angular` for commits related to language service, 
   and copy them to this repo's [CHANGELOG](https://github.com/angular/vscode-ng-language-service/blob/master/CHANGELOG.md).  
1. Append notable commits in this repository, particularly fixes and features, to the CHANGELOG
   ```shell
   git log --pretty=format:'%s (%h)' vX.Y.Z-1..HEAD
   ```
1. Build the NPM package and vscode extension
   ```shell
   ./scripts/build.sh package.json
   ```
1. Do a quick check to make sure everything works as expected.
   - Install the `.vsix` through either vscode or run
     ```sh
     code --install-extension bazel-bin/npm/ng-template.vsix
     ```
   - Open the [test project](https://github.com/angular/vscode-ng-language-service/tree/master/integration/project) in vscode.
   - Run `yarn && yarn build` in the `integration/project` folder.
   - Execute a few operations such as go to definition, hover, check semantics, and auto-complete.

1. Check out a release branch, commit the changes:
   ```shell
   git checkout -b ${releaseVersion}-release
   git commit -am "release: v${releaseVersion}"
   git push <your remote>
   ```

   After that:

   - Create a PR and add the "merge" and "target" labels
   - Get an approval
   - *Important: wait for CI to be green*
   - Merge the PR into upstream using `yarn ng-dev pr merge <PR-ID>`

1. Check out the main, tag the release, and push to upstream
   ```shell
   git checkout main
   git pull upstream main
   git tag v${releaseVersion}
   git push upstream --tags
   ```

1. Make sure you're logged into Angular NPM account. If not, run the following command:
   ```shell
   npm login --registry https://wombat-dressing-room.appspot.com --no-browser
   ```

1. Release `@angular/language-server`
   ```shell
   npm publish bazel-bin/npm/server --access public
   ```

1. Make sure you're logged into Azure DevOps account. If not, follow the instructions [below](#login-to-azure-devops).

1. Release vscode extension from the root of the repository.
   ```shell
   yarn vsce publish --packagePath bazel-bin/npm/ng-template.vsix
   ```

1. Update release notes in github.
   - Go to the [Releases](https://github.com/angular/vscode-ng-language-service/releases) section
   - Click "Draft new release"
   - Copy the text added to the `CHANGELOG.md`
   - Upload the `.vsix` file
   - Click "Publish Release"


# Login to Azure DevOps

1. [optional] Read the overall instructions in vscode's [documentation](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)
1. To obtain the security token, go to [go/valentine](http://goto.google.com/valentine).
1. Search for `Angular vscode marketplace`
1. Copy the Personal Access Token (PAT)
1. Run `yarn vsce login Angular`
1. Paste the PAT


[`package.json`]: https://github.com/angular/vscode-ng-language-service/blob/master/package.json
[`server/package.json`]: https://github.com/angular/vscode-ng-language-service/blob/master/server/package.json