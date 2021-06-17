There're two steps to release a new Tippy version:

1. Publish a new release
2. Update Homebrew formulas

## Publish a new release

## Update Homebrew formulas

We maintain a customized tap at [nervosnetwork/homebrew-tap](https://github.com/nervosnetwork/homebrew-tap). Since we provide both macOS and Linux brew installations we need to update them for a new version.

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