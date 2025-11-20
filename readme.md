# My Electron App

### REPL

`./node_modules/.bin/electron --interactive`

### Debugging

If you want to debug your application using VS Code, you need to attach VS Code to both the main and renderer processes. Here is a sample configuration for you to run. Create a launch.json configuration in a new .vscode

### IPC security

Notice how we wrap the ipcRenderer.invoke('ping') call in a helper function rather than expose the ipcRenderer module directly via context bridge. You never want to directly expose the entire ipcRenderer module via preload. This would give your renderer the ability to send arbitrary IPC messages to the main process, which becomes a powerful attack vector for malicious code.###

### Packaging

Importing your project into Forge

`yarn add --dev @electron-forge/cli`

`npx electron-forge import`

or

`yarn dlx electron-forge import`
