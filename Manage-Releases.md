There're two steps to release a new Tippy version:

1. [Publish a new release](#publish-a-new-release)
2. [Update Homebrew formulas](#update-homebrew-formulas)

## Publish a new release

### Bump the version number

First bump the main .NET project's version number. Edit [src/Tippy/Tippy.csproj](https://github.com/nervosnetwork/tippy/blob/develop/src/Tippy/Tippy.csproj) and update the `<Version />` value. Example:

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    ...
    <Version>0.3.2</Version>
    ...
  </PropertyGroup>
  ...
</Project>
```

Them bump the macOS build's version number. Edit [tools/osx/Info.plist](https://github.com/nervosnetwork/tippy/blob/develop/tools/osx/Info.plist) and update the values for `CFBundleVersion` and `CFBundleShortVersionString`. Example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  ...
  <key>CFBundleVersion</key>
  <string>0.3.2</string>
  <key>CFBundleShortVersionString</key>
  <string>0.3.2</string>
  ...
</dict>
</plist>
```

### Create a release PR

To prepare a new release, create a release branch. The branch name format should follow `release/v[x.y.z]`. Replace `[x.y.z]` with the new version's number, example:

`git checkout -b release/v0.3.2`

Then make necessary changes (bumping version numbers like described above, etc.), commit and push. Send a pull request and set base to [main](https://github.com/nervosnetwork/tippy/tree/main) branch.

### Merge the release PR

After reviewing the pull request, merge it into `main` branch. Once merged, the GitHub Actions [publish](https://github.com/nervosnetwork/tippy/actions/workflows/publish.yml) workflow will build and sign binaries for the three platforms. This could take a while.

Meanwhile, a draft release will be created automatically.

### Update release notes

After the workflow finishes, edit the new draft release and update the release notes.

* Add changelog to the release notes.
* Update the `TODO` `sha256` checksum placeholders. Open these text files from release assets and copy `sha256` checksums:
  * `tippy-win-x64-sha256.txt`
  * `tippy-osx-x64-sha256.txt`
  * `tippy-linux-x64-sha256.txt`

### Publish the release

Change the `target` branch to `main`, then publish the release. The users will be able to see the new version and download binaries from GitHub.

## Update Homebrew formulas

We maintain a customized tap at [nervosnetwork/homebrew-tap](https://github.com/nervosnetwork/homebrew-tap). Since we provide both macOS and Linux brew installations we need to update them when a new Tippy version is released.

### macOS Cask

To update macOS Cask to add a new version, edit [Casks/tippy.rb](https://github.com/nervosnetwork/homebrew-tap/blob/master/Casks/tippy.rb) and change the `version` and `sha256` sections. Example:

```ruby
cask "tippy" do
  version "0.3.2"
  sha256 "8d9cb81a742ee4e32be99ed4261d7785313252713102b3c7498f9439ec653792"
  # ...
end
```

After the change is committed and pushed to the repo, users will be able to install the new version by using `brew upgrade tippy`.

### Linux Formula

To update Linux Formula to add a new version, edit [Formula/tippy-linux.rb](https://github.com/nervosnetwork/homebrew-tap/blob/master/Formula/tippy-linux.rb) and change the `version` and `sha256` sections. Example:

```ruby
class TippyLinux < Formula
  version "0.3.2"
  sha256 "651c3e1772881e3a9d08966e51a7e87f81eee23c461c4b68b38bda1f8b7d93bc"
  # ...
end
```

After the change is committed and pushed to the repo, users will be able to install the new version by using `brew upgrade tippy-linux`.