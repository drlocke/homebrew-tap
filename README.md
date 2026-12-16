# Homebrew tap of MacExplorer

[MacExplorer](https://github.com/drlocke/MacExplorer) is a native macOS file manager with the
behaviour of Windows File Explorer.

```sh
brew tap drlocke/tap
brew trust --cask drlocke/tap/macexplorer
brew install --cask macexplorer
```

Homebrew asks you to trust casks from taps outside its own repository; `brew trust` allows only the
MacExplorer cask. The cask installs MacExplorer to Applications and the `mxopen` command to Homebrew's
`bin` folder.

- Update: `brew upgrade --cask macexplorer`
- Uninstall: `brew uninstall --zap --cask macexplorer` makes Finder the default file manager again and
  removes MacExplorer's settings and data. A plain `brew uninstall` only removes the app.

Releases are signed with the project's own certificate but not notarized by Apple, so macOS blocks the
first launch of each new version once: open MacExplorer, choose **Done**, then click **Open Anyway** in
**System Settings ▸ Privacy & Security**.

`Casks/macexplorer.rb` is generated from
[packaging/homebrew/macexplorer.rb](https://github.com/drlocke/MacExplorer/blob/main/packaging/homebrew/macexplorer.rb)
and updated by MacExplorer's release workflow. Report problems in the
[MacExplorer repository](https://github.com/drlocke/MacExplorer/issues).
