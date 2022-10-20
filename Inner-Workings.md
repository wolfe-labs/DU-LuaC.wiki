This page explains a bit how the CLI works and what each part of the `project.json` file means.

## The Project File

This is where everything from your project that's relevant to the CLI is located. It defines everything from the name of your project to which files are connected to Control Units and how they are linked to elements.

The most minimal project file one can create is this, it does absolutely nothing and does not build into anything either:

```json
{
  "name": "@your-github/your-repo",
  "sourcePath": "src",
  "outputPath": "out"
}
```

### Entry-points, also known as Builds

Those are the first key to properly doing anything with the CLI. Each "build", as they are called internally, refers to a individual Control Unit script on your project. They are individually processed by the CLI when the build command is executed, and all required files are loaded based on them.

If we add a build to our project, here's how it looks like:

```json
{
  "name": "@your-github/your-repo",
  "sourcePath": "src",
  "outputPath": "out",
  "builds": {
    "control_panel": {
      "name": "control_panel",
      "type": "control",
      "title": "Wolfe's Control Panel",
      "slots": {
        "screen_main": {
          "type": "screen"
        },
      }
    }
  }
}
```

As you can see, our build has 4 options:

- `name` refers to the build's internal identifier within the CLI, it should always match the key of that entry within the `builds` field
- `type` refers to the build's internal type, which can be either `control` for normal Control Units or `screen` for Render Scripts, it changes how the script and external files are processed internally
- `title` is an optional field which defines how your script will be named when applying an auto-config from within DU
- `slots` refers to the elements linked to that Control Unit, it's order-sensitive to the linking order in-game, so be careful when setting those
- `compress` is an optional field which enables a very basic form of compression on the resulting Lua, this is a bit experimental for the time being

You can read on [how to add a new entry-point](Getting-Started#adding-a-new-entry-point) on the Getting Started guide.

There are extra options for the builds that might be removed in the future, so please don't rely on them, as they are now based on the value of `type` instead:

- `noEvents` will disable the generation of event handling helpers
- `noHelpers` will disable the generation of internal compiler helpers such as tools to find links
- `noPreload` will disable the generation of `package.preload` when a valid require is found, inlines the code instead

### Linked Elements, or Slots

Those refer to a linked element on your script. As you can see on the example above, we have a linked element with the name `screen_main`, of the type `screen`. This tells the CLI to add a slot for that screen on the output files and also to include any events available to screens.

The values for the `type` field are internal to the CLI only as of now, but you can view a full list when [adding a new linked element with the CLI](Getting-Started#defining-linked-elements).

### Build Targets

With the file above you still won't get any output files. The reason for that is that we don't have any build targets set yet. They are defined under the `targets` field:

```json
{
  "name": "@your-github/your-repo",
  "sourcePath": "src",
  "outputPath": "out",
  "builds": {
    "control_panel": {
      "name": "control_panel",
      "type": "control",
      "title": "Wolfe's Control Panel",
      "slots": {
        "screen_main": {
          "type": "screen"
        },
      }
    }
  },
  "targets": {
    "development": {
      "name": "development",
      "minify": false
    },
    "production": {
      "name": "production",
      "minify": true
    }
  }
}
```

Here in the example we have two build targets:
- `development` which has code minification disabled for better debugging
- `production` which has code minification enabled for better output sizes

When you build the project, you will have two output directories, one for each of the build targets, along with its respective files.

### Libraries

Finally, libraries are available under the `libs` field. Those **should not be added manually**, as the CLI does internal processing to detect which kind of library you are importing into your project and how to properly find its files. You can add them [via the import command](Getting-Started#importing-and-using-external-libraries).

As of now, there's no proper package management or online listing with compatible packages, so libraries are very early stage yet. Using them for your own projects is fine, but might not be ideal importing too many external projects, as there's no guarantee if they can or not interact with each other.

#### Disabling errors from the built-in DU libraries

When working with libraries that are built-in on Dual Universe, such as CPML, PL, Event, etc, you might find the compiler throwing out warnings about requires not being found. To counter that, you can mark those libraries as "internal" in your project file, by running `du-lua ignore-native-libraries`, those warnings will be converted to normal status messages and won't show when filtering log output to warning + errors.

### Environment Variables

You can control how verbose the Lua CLI is by using the `LOG_LEVEL` environment variable. It has the following options:

- `debug` - Includes debugging information
- `info` - Default option, includes normal status information
- `warning` - Display only warnings and errors
- `error` - Displays only errors
- `none` - Completely silences the CLI