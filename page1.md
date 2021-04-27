settings.json

```json
{
  "editor.fontFamily": "Consolas, 'Courier New', monospace",
  "editor.fontSize": 16,
  "editor.renderWhitespace": "all",
  "editor.rulers": [
    { "column": 80, "color": "#f5d797" },
    { "column": 100, "color": "#e99655" },
    { "column": 120, "color": "#ff4156" } // https://javier.xyz/cohesive-colors
  ],
  "editor.suggestSelection": "first",
  "editor.tabSize": 4,
  "git.autofetch": true,
  "mssql.connections": [
    {
      "server": "X.XXX.XX.XX",
      "database": "",
      "authenticationType": "SqlLogin",
      "user": "user id",
      "password": "",
      "emptyPasswordInput": false,
      "savePassword": true,
      "profileName": "Name"
    },
    {
      "server": "X.XXX.XX.XX",
      "database": "",
      "authenticationType": "SqlLogin",
      "user": "user id",
      "password": "",
      "emptyPasswordInput": false,
      "savePassword": true,
      "profileName": "Name"
    }
  ],
  "python.languageServer": "Pylance",
  "shellLauncher.shells.windows": [
    {
      "shell": "C:\\WINDOWS\\System32\\WindowsPowerShell\\v1.0\\powershell.exe",
      "label": "Powershell"
    },
    {
      "shell": "C:\\WINDOWS\\System32\\wsl.exe",
      "label": "WSL"
    },
    {
      "shell": "C:\\WINDOWS\\System32\\cmd.exe",
      "label": "Command"
    }
  ],
  "terminal.integrated.fontFamily": "Consolas, 'Courier New', monospace",
  "vsintellicode.modify.editor.suggestSelection": "automaticallyOverrodeDefaultValue",
  "workbench.editorAssociations": [
    {
      "viewType": "jupyter.notebook.ipynb",
      "filenamePattern": "*.ipynb"
    }
  ],
  "workbench.colorTheme": "BLACKPINK",
  "workbench.iconTheme": "material-icon-theme",
  "[markdown]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[jsonc]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "window.zoomLevel": 1,
}
```