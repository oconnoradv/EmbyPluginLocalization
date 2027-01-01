# EmbyPluginLocalization

Shared localization code for the oconnoradv Emby Server plugins:
[EmbyTuneIn](https://github.com/oconnoradv/EmbyTuneIn),
[EmbyImmich](https://github.com/oconnoradv/EmbyImmich) and
[EpisodeCompass for Emby](https://github.com/oconnoradv/EmbyEpisodeCompass).

> **Status: planning only.** Nothing is implemented yet. See the [plan](docs/PLAN.md).

## How plugins will use it

Each plugin ships as a single DLL inside Emby Server, so this code is **copied into each plugin as source** by a sync
script, renamed to that plugin's namespace and resource names. Plugins never reference a shared DLL, NuGet package or
Git submodule. This keeps plugins from conflicting inside Emby and keeps upstream contributions (such as MediaBrowser
TuneIn) self-contained.

## License

[MIT](LICENSE)
