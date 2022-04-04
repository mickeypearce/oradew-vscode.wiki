## Troubleshooting

### 1. `Oradew: Initialize Workspace` command doesn't work

Make sure you opened a folder in VSCode (`File: Open Folder`) before you execute init command. 

If still not working also check that you don't have `"task.autoDetect": "off"` in your settings file. This setting should be `on` (default value) so oradew can register tasks. 