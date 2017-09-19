## Live templates
Live templates are awesome and save you a lot of time! I've create a couple of them for the functionality included in the vue-transition-component.

### Included shortcuts

| Shortcut | Description                      |
|----------|----------------------------------|
| `gc`     | Get a child component            |
| `gst`    | Get a subtimeline                |
| `gstd`   | Get subtimeline duration         |
| `insub`  | Add a transition in subtimeline  |
| `outsub` | Add a transition out subtimeline |
| `tis`    | Transition in start listener     |
| `tic`    | Transition in complete listener  |
| `tos`    | Transition out start listener    |
| `toc`    | Transition out complete listener |


### Installation instructions
1. Download the live [VueTransitionComponent.xml](https://raw.githubusercontent.com/wiki/larsvanbraam/vue-transition-component/asset/configuration/VueTransitionComponent.xml?v=1) file.
2. Paste the xml file in the template directory
	- OSX: `users/{naam}/Library/Preferences/{WebStormVersion}/templates/` 
	- Windows: `{user}/.{WebStormVersion}/config/templates/`
3. Restart WebStorm and the new templates should be active

Note: if templates are not active after restart, go to Settings > Editor > Live Templates and enable the VueTransitionComponent group