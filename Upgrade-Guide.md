When you upgrade [`xplr`](https://github.com/sayanarijit/xplr), you might see a log like this:

```
[2021-04-09 18:17:36.631234493 UTC] INFO    you can update your config file version from v0.3.12 to v0.3.13, visit https://github.com/sayanarijit/xplr/wiki/Upgrade-Guide for more info.
```

Or an error like this:

```
Error: incompatible configuration version in /home/sayanarijit/.config/xplr/config.yml
                You config version is : v0.2.14
                Required version is   : v0.2.15
                Visit https://github.com/sayanarijit/xplr/wiki/Upgrade-Guide
```

You can generally ignore the log or make it disappear by updating the `version:` field in your config file as suggested by the log.

However, if you see the error, you need to follow the [instructions](#Instructions) starting from your config version, all the way to the required version.

<details>
<summary>Expand for more information</summary>
With every update, we either implement a `major` breaking change (e.g. deprecating or replacing <a href="https://github.com/sayanarijit/xplr/wiki/Messages">messages</a>, or a `minor` feature addition (e.g. adding new messages) or `patch` fixes (e.g. performance optimization).

Knowing that we use the `{major}.{minor}.{patch}` versioning format,

- Major version mismatch are incompatible. [`xplr`][xplr] will fail with error.
- Minor version upgrades (not downgrades) and patch fixes are backwards compatible. You will be suggested to
  update the version in your config file, or optionally visit this site for more information.
- However, if the config file has greater value for the minor version
  than the app, then also [`xplr`][xplr] will fail with error. Suggesting you to visit this page,
  Though in this case, you will be downgrading your config file based on your app version.
</details>

### Instructions

##### [v0.3.12](https://github.com/sayanarijit/xplr/releases/tag/v0.3.12) -> [v0.3.13](https://github.com/sayanarijit/xplr/releases/tag/v0.3.13)
Your current config should work fine. However, you might want to replace some [`Call`](https://github.com/sayanarijit/xplr/wiki/Messages#callcommand) and [`BashExec`](https://github.com/sayanarijit/xplr/wiki/Messages#bashexecstring) messages with [`CallSilently`](https://github.com/sayanarijit/xplr/wiki/Messages#callsilentlycommand) and [`BashExecSilently`](https://github.com/sayanarijit/xplr/wiki/Messages#bashexecsilentlystring) to remove the flickering of the screen.

If you haven't made any changes to the configuration, you can delete and [regenerate it][basic setup].

Else, do the following

- Check the new default config by temporarily removing your current config (with backup) and [dumping the new config][basic setup].
- Search for `Call` and `BashExec` in the new config.
- Compare and probably replace the associated actions in your current config

<sub>Like this project so far? **[Please consider contributing][contribute]**.</sub>

##### [v0.3.8](https://github.com/sayanarijit/xplr/releases/tag/v0.3.8) -> [v0.3.12](https://github.com/sayanarijit/xplr/releases/tag/v0.3.12)

- Just update the `version` in your config file.

##### [v0.3.7](https://github.com/sayanarijit/xplr/releases/tag/v0.3.7) -> [v0.3.8](https://github.com/sayanarijit/xplr/releases/tag/v0.3.8)

Your current config should work fine. However, you might want to replace some [`ResetNodeFilters`](https://github.com/sayanarijit/xplr/wiki/Messages#resetnodefilters) messages with [`RemoveNodeFilter`](https://github.com/sayanarijit/xplr/wiki/Messages#removenodefilternodefilterapplicable) and [`RemoveNodeFilterFromInput`](https://github.com/sayanarijit/xplr/wiki/Messages#removenodefilterfrominputnodefilterfrominput) to get a better search and filter experience.

If you haven't made any changes to the configuration, you can delete and [regenerate it][basic setup].

Else, do the following

- Check the new default config by temporarily removing your current config (with backup) and [dumping the new config][basic setup].
- Search for `RemoveNodeFilterFromInput` in the new config.
- Compare and probably replace the associated actions in your current config.


##### [v0.3.0](https://github.com/sayanarijit/xplr/releases/tag/v0.3.0) -> [v0.3.7](https://github.com/sayanarijit/xplr/releases/tag/v0.3.7)

- Just update the `version` in your config file.


##### [v0.2.21](https://github.com/sayanarijit/xplr/releases/tag/v0.2.21) -> [v0.3.0](https://github.com/sayanarijit/xplr/releases/tag/v0.3.0)

If you haven't made any changes to the configuration, you can delete and [regenerate it][basic setup].

Else do the following:
- `$XPLR_APP_YAML` has been removed. You can use [`Debug`](https://github.com/sayanarijit/xplr/wiki/Messages#debugstring) to export the app state.
- `$XPLR_RESULT` has been ported to file `$XPLR_PIPE_RESULT_OUT`. Use `cat` instead of `echo`, `<` instead of `<<<` etc.
- `$XPLR_GLOBAL_HELP_MENU` has been ported to
  file `$XPLR_PIPE_GLOBAL_HELP_MENU_OUT`. Use `cat` instead of `echo`, `<` instead of `<<<` etc.
- `$XPLR_DIRECTORY_NODES` has been ported to
  file `$XPLR_PIPE_DIRECTORY_NODES_OUT`. Use `cat` instead of `echo`, `<` instead of `<<<` etc.
- `$XPLR_LOGS` has been ported to file `$XPLR_PIPE_LOGS_OUT`. Use `cat` instead of `echo`, `<` instead of `<<<` etc.
- `$XPLR_PIPE_RESULT` has been ported to file `$XPLR_PIPE_RESULT_OUT`. Use `cat` instead of `echo`, `<` instead of `<<<` etc.
- Finally, update the `version` in your config file.


##### v0.2.14 -> [v0.2.21](https://github.com/sayanarijit/xplr/releases/tag/v0.2.20)

- Just update the `version` in your config file to `v0.2.21`.

[basic setup]:https://github.com/sayanarijit/xplr/wiki/Quickstart#basic-setup
[xplr]:https://github.com/sayanarijit/xplr
[contribute]:https://github.com/sayanarijit/xplr/wiki/Contribute
[messages]:https://github.com/sayanarijit/xplr/wiki/Messages