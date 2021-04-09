When you upgrade [`xplr`](https://github.com/sayanarijit/xplr), you might see an error like this:

```
Error: incompatible configuration version in /home/sayanarijit/.config/xplr/config.yml
                You config version is : v0.2.14
                Required version is   : v0.2.15
                Visit https://github.com/sayanarijit/xplr/wiki/Upgrade-Guide
```

If you see this error, all you need to do is, follow the [instructions](#Instructions) starting from your config version, all the way to the required version.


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