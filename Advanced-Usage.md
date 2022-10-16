## Automated builds with GitHub Actions

If you use Git to version control your project, you can use GitHub Actions for automated builds. In that case, copy over the [github-actions.yaml](https://github.com/wolfe-labs/DU-LuaC/blob/main/templates/github-actions.yaml) template to your project's `.github/workflows` directory. Inside the file, copy and adjust the appropriate JSON/YAML artifact processing tasks so that your files are made available under the `Actions` tab.

You can also setup different builds for different branches too, just duplicate your file and edit the branches on the top of the file.