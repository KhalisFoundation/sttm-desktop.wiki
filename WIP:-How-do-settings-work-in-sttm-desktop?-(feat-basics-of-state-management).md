## Basics of Global State Management in sttm-desktop

To understand how settings work in the new react version of the app, we need to understand how state management is structured.

We use a state management library called `easy-peasy`, it's an abstraction over redux that makes handling the global state easy.

The global state management lives in `common/store/GlobalState.js`. If you open that file you will find two sections

- The state objects with their default values

```
adminPin: null,
code: null,
isConnected: false,
```

- Functions that change the above states

```
setAdminPin: action ((state, adminPin) => {
...
}
setCode: action ((state, code) => {
...
}
```
We make sure to always follow the pattern of `stateName` and then its action as `setStateName`. By the way, yeah those functions that change state are called actions. 

Now to use this in some react component all we need to do is
```
const {adminPin, code} = useStoreState(state => state.baniController);
const {setAdminPin, setCode} = useStoreActions(actions => actions.baniController);
```
The above will work only if you have the root component wrapped in the state object. To get more info on how easy-peasy state management works, follow [https://easy-peasy.now.sh/](https://easy-peasy.now.sh/)

## Bringing settings into the scene

We can think of settings as a state that persists AKA the state that remains saved in a file (user-data-path/user-data.json). 

At the core of settings is the file `user-settings.json`. It has two objects `categories` and `settings`. Categories provide the hierarchical relation to settings.  A category can have subcategories, and then each subcategory can then have settings. Settings are listed in `settings` object with key and its  default value.

For example here's what main category looks like with its sub categories.

```
"slide-layout" : {
    "title": "SLIDE_LAYOUT",
    "type" : "title",
    "subcategories": ["font-sizes", "display-options", "autoplay-options"
}
```

And then you can define a subcategory with it's list of settings as below
```
"autoplay-options" : {
   "title": "AUTOPLAY_OPTIONS",
    "type": "switch"
    "settings": ["autoplay-toggle, "autoplay-delay"]
}
```

So each category subobject can have three things
- title (name that appears on the settings navigation)
- type (default type of all the settings inside that category, this can be overridden in the settings object)
- settings or subcategories (if the category has subcategories in which settings are grouped, we can add those or just direclty add setting keys in an array]

The order of how settings are shown in UI is determined by their order in the settings array in the above object. 

Here's how settings object look like
```
"setting-name": {
    "title": "LIVE_FEED",
    "initialValue": false,
    "type": 
}
```