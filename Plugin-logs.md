# About logs
We implement the core streaming function by calling the audience_plugin API.  
Game developers can find logs in the following places for trouble shooting.

## Unity Editor
> `Assets\audience-unity-sdk\Plugins\logs`

## Executable
> If Game developers build an executable, there will no folder of logs folder by default.  
> They can copy the folder from path `Assets\audience-unity-sdk\Plugins\logs` to `<Build Folder>\<Product Name>_Data\Plugins\<Build Architecture>\` and find the log files after executing the game.
>
> Take audience_sdk_unity_project as an example:  
>   Copy the logs folder to the `<Build Folder>\audience-sdk-unity-project_Data\Plugins\x86_64\`

# Log settings
There is a file `audience_log_config.json` under `Assets\audience-union-sdk\Plugins\logs`.
You can switch on/off to enable/disable the logs or set log level through this file.



