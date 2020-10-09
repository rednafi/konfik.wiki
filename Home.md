Welcome to the konfik wiki!

## Todo

* Add support for YAML (using pyyaml)
* Remove toml as the default configuration and remove this message from the CLI 
 ```
 FileNotFoundError: TOML file not found
 ```
 Instead show `FileNotFoundError: Config file not found`

* Investigate why the delay happens in the CLI when a key is not found (rich's `traceback.install()` is slow as fuck, get rid of that!)
* Get rid of rich altogether in the next version!