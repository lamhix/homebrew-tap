# Lamhix for Homebrew

[Lamhix](https://lamhix.com) on macOS, with one line:

```sh
brew install --cask lamhix/tap/lamhix
```

macOS stops it the first time: press **Done**, then **Open Anyway** in System Settings,
Privacy & Security. After that press `⌘ Space`.

Lamhix keeps itself up to date. To remove it, with everything it saved:

```sh
brew uninstall --zap --cask lamhix/tap/lamhix
```

The cask is made in [lamhix/lamhix](https://github.com/lamhix/lamhix/tree/main/packaging/homebrew),
where it is tried on a Mac before it comes here. That is also the place for
[problems and ideas](https://github.com/lamhix/lamhix/issues).
