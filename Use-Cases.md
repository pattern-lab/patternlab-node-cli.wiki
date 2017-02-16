An attempt to document and think through Pattern Lab Node CLI use cases and how it works within larger ecosystems. Part of the [PL Node 3.0 discussion](https://github.com/pattern-lab/patternlab-node/issues/603)

## 1. Run Build without Gulp/Grunt

This use case is a convenient one for existing standalone project looking to sever its ties to a particular build chain, or for new projects that may want to be more `npm script`-based

### State of System

* User is in directory with following:
  * `patternlab-config.json` present and configured
    * `source/` and `public/` paths set, either relative or absolute
  * Requisite `source/**` files present
  * `node_modules/**` present with already installed dependencies, such as `styleguidekit-assets-default`, `patternengine-node-mustache`, and `patternlab-node`

### Command

```
patternlab build
```

### Outcome
Pattern Lab uses `patternlab-config.json` to process `source/**` into `public/**`, copying all assets where they need be output.

## 2. Initialize a new Pattern Lab project

### State of System

### Command

```
patternlab init
```

### Outcome

## 3. Run Pattern Lab as a real dependency by providing a config file, no grunt or gulp

### State of System

### Command

```
patternlab build --config <path>
```

### Outcome

## 4. Run Pattern Lab as a real dependency inside a larger gulp toolchain

## 5. Run Pattern Lab as a real dependency inside a larger grunt toolchain
