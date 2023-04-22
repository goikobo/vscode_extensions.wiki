
dentro de la carpeta de proyecto, debe haber una carpeta .vscode que tiene dos archivos extensions.json y launch.json

# extensions.json 
> {
>     // See https://go.microsoft.com/fwlink/?LinkId=827846 to learn about workspace recommendations.
>     // Extension identifier format: ${publisher}.${name}. Example: vscode.csharp
>     // List of extensions which should be recommended for users of this workspace.
>     "recommendations": [
>       "MS-CEINTL.vscode-language-pack-es",
>       "EditorConfig.EditorConfig",
>       "usernamehw.errorlens",
>       "dbaeumer.vscode-eslint",
>       "MS-vsliveshare.vsliveshare",
>       "esbenp.prettier-vscode",
>       "Gruntfuggly.todo-tree",
>       "mike-co.import-sorter",
>       "pflannery.vscode-versionlens",
>       "vscode-icons-team.vscode-icons",
>       "styled-components.vscode-styled-components",
>       "eamodio.gitlens",
>       "WallabyJs.quokka-vscode",
>       "mhutchie.git-graph"
>     ],
>     // List of extensions recommended by VS Code that should not be recommended for users of this workspace.
>     "unwantedRecommendations": []
>   }

***
# launch.json

> {
>     // Use IntelliSense para saber los atributos posibles.
>     // Mantenga el puntero para ver las descripciones de los existentes atributos.
>     // Para más información, visite: https://go.microsoft.com/fwlink/?linkid=830387
>     "version": "0.2.0",
>     "configurations": [
>         
>         {
>             "type": "chrome",
>             "request": "launch",
>             "name": "Iniciar Chrome para localhost",
>             "url": "http://localhost:8080",
>             "webRoot": "${workspaceFolder}"
>         }
>     ]
> }