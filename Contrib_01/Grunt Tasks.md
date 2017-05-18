# Grunt tasts

A handful of Grunt tasks to validate and build the **Controller.js** libraries.

→ [[Building all files|#building-all-files]]  
→ [[Building only the main library|#building-only-the-main-library]]  
→ [[Building only the layouts add-on|#building-only-the-layouts-add-on]]  
→ [[Validating javascript|#validating-javascript]]  
→ [[Creating the example site|#creating-the-example-site]]  

## Building all files

```bash
grunt build
```

### Output

```
└── dist/
    ├── Controller.js.zip
    ├── Controller.min.js
    ├── Controller.layouts.min.js
    └── unminified/
        ├── Controller.js
        └── Controller.layouts.js
```


## Building only the main library

```bash
grunt only_main
```

### Output

```
└── dist/
    ├── Controller.min.js
    └── unminified/
        └── Controller.js
```


## Building only the layouts add-on

```bash
grunt only_layouts
```

### Output

```
└── dist/
    ├── Controller.layouts.min.js
    └── unminified/
        └── Controller.layouts.js
```


## Validating Javascript

```bash
grunt hint
```


## Creating the example site

```bash
grunt example
```

This script only works if you have the `gh-pages` branch. It pulls the completed site from that branch and makes minor modifications.

### Output

```
└── example/
    ├── images/…
    ├── js/…
    ├── styles/…
    ├── favicon.ico
    ├── safari-pinned-icon.svg
    └── index.html

```