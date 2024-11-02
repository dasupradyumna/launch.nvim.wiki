## Supported Options

This section provides a concise list of all supported plugin configuration options, along with their default settings.

```lua
default_options = {
  confirm_choice = false,
}
```

## Full Documentation

Listed below is the full set of supported configuration options with complete documentation of the behavior they control.

- **confirm_choice**  
    type: `boolean`, defaults to `false`  
    When set to `true`, the plugin asks the user to confirm their choice after selecting the task or debug configuration to launch.  
    When `false`, task or debug configurations are launched immediately upon selection.