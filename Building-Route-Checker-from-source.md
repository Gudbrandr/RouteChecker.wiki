# Building Route Checker

1. In order to build Route Checker you will need to download or clone the source for OpenBVE from the [GitHub site](https://github.com/leezer3/OpenBVE). Route Checker needs to be built in OpenBVE's build environment because it shares most of the same dependencies as Route Viewer. While you can manipulate things to build it separately, you will still need a number of libraries and other dependencies that the build env. for OpenBVE is configured to provide automatically. See the OpenBVE site's page about [Getting the source](http://openbve-project.net/source/) for more details about build requirements.

2. Download or clone Route Checker's source from [this site](https://github.com/Gudbrandr/RouteChecker).

3. Extract OpenBVE's source to a directory if you didn't clone it. You should have the following directory structure:
.
├── assets
│   ├── Compatibility
│   ├── Controls
│   ├── Dependencies
│   ├── Flags
│   ├── In-game
│   ├── Languages
│   ├── Menu
│   └── RouteViewer
├── bin_debug
│   └── Data
├── bin_release
│   └── Data
├── dependencies
├── documentation
│   ├── Examples
│   ├── HTML
│   └── Images
├── graphics
├── licenses
├── macinstaller
├── source
│   ├── ObjectBender
│   ├── ObjectViewer
│   ├── OpenBVE
│   ├── OpenBveApi
│   ├── Plugins
│   ├── RouteViewer
│   └── TrainEditor
└── wininstaller

4. Extract Route Checker's source to a directory if you didn't clone it. 

5. Copy Route Checker's source into the directory containing OpenBVE's source. The structures are eth same intentionally so that Route Checker's source will end up in the right places.

.
├── assets
│   ├── Compatibility
│   ├── Controls
│   ├── Dependencies
│   ├── Flags
│   ├── In-game
│   ├── Languages
│   ├── Menu
│   ├── <span style="color: green;">RouteChecker</span>
│   └── RouteViewer
├── bin_debug
│   └── Data
├── bin_release
│   └── Data
├── dependencies
├── documentation
│   ├── Examples
│   ├── HTML
│   └── Images
├── graphics
├── licenses
├── macinstaller
├── source
│   ├── ObjectBender
│   ├── ObjectViewer
│   ├── OpenBVE
│   ├── OpenBveApi
│   ├── Plugins
│   ├── <span style="color: green;">RouteChecker</span>
│   ├── RouteViewer
│   └── TrainEditor
└── wininstaller