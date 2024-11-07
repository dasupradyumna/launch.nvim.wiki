## Supported Options

This section provides a concise list of all supported plugin configuration options, along with their default settings.

```lua
default_options = {
  confirm_choice = false,
  task = {
    insert_mode_on_launch = false,
    display = 'float',
    env = {},
  },
}
```

## Full Documentation

Listed below is the full set of supported plugin configuration options with documentation on the corresponding behavior.

- **confirm_choice**  
    type: `boolean`  
    When set to `true`, the user is asked to confirm their choice after selecting the task or debug configuration to launch.  
    When `false`, task or debug configurations are launched immediately upon selection.

- **task**  
    type: `TaskOptions`  
    Table of options that configure the task runner behavior.

  - **TaskOptions.insert_mode_on_launch**  
      type: `boolean`  
      Controls whether to enter insert mode in the terminal buffer that runs the selected task.

  - **TaskOptions.display**  
      type: `'float' | 'tabpage' | 'vsplit' | 'hsplit'`  
      Controls how the task instance is rendered : floating window, tabpage, vertical split or horizontal split.  
      *This setting can be overridden at the task configuration level.*

  - **TaskOptions.env**  
      type: `{ string: string | number }`  
      Dictionary of environment variables to be defined in the task environment before execution.  
      *This dictionary can be extended / overridden at the task configuration level.*