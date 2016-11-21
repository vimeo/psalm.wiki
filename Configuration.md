Psalm uses an XML config file. A barebones example looks like this:
```xml
<?xml version="1.0"?>
<psalm name="Barebones config" stopOnFirstError="false" useDocblockTypes="true">
    <inspectFiles>
        <directory name="src" />
    </inspectFiles>
</psalm>
```
and a more complete example (with recommended default values) can be found [here](https://github.com/vimeo/psalm/blob/master/examples/psalm.default.xml).

### Options

- `stopOnFirstError`<br />
  whether or not to stop when the first error is encountered
- `useDocblockTypes`<br />
  whether or not to use types as defined in docblocks
- `autoloader` (optional)
  if your script that registers a custom autoloader and/or universal constants/functions, register them here

### Parameters

- `<inspectFiles>`<br />
  Contains a list of all the directories that Psalm should inspect
- `<fileExtensions>` (optional)<br />
  A list of extensions to search over. See [[Checking non-PHP files]] to understand how to extend this.
- `<plugins>` (optional)<br />
  A list of `<plugin filename="path_to_plugin.php" />` entries. See the [[Plugins]] section for more information.
- `<issueHandler>` (optional)<br />
  If you don't want Psalm to complain about every single issue it finds, the issueHandler tag allows you to configure that. [[Dealing with code issues]] tells you more.
- `<includeHandler>` (optional)<br />
  If there are files that your scripts include that you don't want Psalm to traverse, include them here with `<file name="path_to_file.php" />`.
- `<mockClasses>` (optional)<br />
  Do you use mock classes in your tests? If you want Psalm to ignore them when checking files, include a fully-qualified path to the class with `<class name="Your\Namespace\ClassName" />`