## Supported Settings

This section provides a concise list of all supported plugin settings, along with their default values.

```lua
local default_settings = {
  confirm_choice = false,
  task = {
    insert_mode_on_launch = false,
    display = 'float',
    env = {},
  },
}

require('launch').setup(default_settings)
```

## Full Documentation

Listed below is the full set of supported plugin settings with documentation on the corresponding behavior.

- **confirm_choice**  
    type: `boolean`  
    When set to `true`, the user is asked to confirm their choice after selecting the task or debug configuration to launch.  
    When `false`, task or debug configurations are launched immediately upon selection.

- **task**  
    type: `TaskSettings`  
    Table of options that configure the task runner behavior.

  - **TaskSettings.insert_mode_on_launch**  
      type: `boolean`  
      Controls whether to enter insert mode in the terminal buffer that runs the selected task.

  - **TaskSettings.display**  
      type: `'float' | 'vsplit' | 'hsplit'`  
      Controls how the task instance is rendered : floating window, vertical split or horizontal split.  
      *This setting can be overridden at the task configuration level.*

  - **TaskSettings.env**  
      type: `{ string: string | number }`  
      Dictionary of environment variables to be defined in the task environment before execution.  
      *This dictionary can be extended / overridden at the task configuration level.*