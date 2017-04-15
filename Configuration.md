Psalm uses an XML config file. A barebones example looks like this:
```xml
<?xml version="1.0"?>
<psalm name="Barebones config" stopOnFirstError="false" useDocblockTypes="true">
    <projectFiles>
        <directory name="src" />
    </projectFiles>
</psalm>
```
and a more complete example (with recommended default values) can be found [here](https://github.com/vimeo/psalm/blob/master/examples/psalm.default.xml).

### Options

- `stopOnFirstError`<br />
  whether or not to stop when the first error is encountered. Defaults to `true`.
- `useDocblockTypes`<br />
  whether or not to use types as defined in docblocks. Defaults to `true`.
- `autoloader`<br />
  if your script that registers a custom autoloader and/or universal constants/functions, register them here
- `throwExceptionOnError`<br />
  useful in testing, things makes Psalm throw a regular-old exception when it encounters an error. Defaults to `false`.
- `hideExternalErrors`<br />
  whether or not to show issues in files that are used by your project files, but which are not included in `<projectFiles>`. Defaults to `false`.
- `cacheDirectory`<br />
  the directory used to store Psalm's cache data - if you specify one (and it does not already exist), its parent directory must already exist, otherwise Psalm will throw an error.
- `usePropertyDefaultForType`<br />
  If a class property is missing a `/** @var **/` declaration and `usePropertyDefaultForType` is `true`, Psalm will use the type of the property's default, if the property has one, to validate future type assignments to that property. Defaults to `true`
- `allowFileIncludes`<br />
  whether or not to allow `require`/`include` calls in your PHP. Defaults to `true`.
- `totallyTyped`<br />
  enabling this will make Psalm very strict, such that it needs to be able to evaluate the type of every single statement, and emitting a bevy of `Mixed*` issues if the types cannot be determined. Defaults to `false`.
- `strictBinaryOperands`<br />
  if true we force strict typing on numerical and string operations (see https://github.com/vimeo/psalm/issues/24)
- `requireVoidReturnType`<br />
  whether or not to insert `void` `@return` docblocks when running Psalm with `--update-docblocks`. Defaults to `true`.
- `useAssertForType`<br />
  Some like to use [`assert`](http://php.net/manual/en/function.assert.php) for type checks. If `true`, Psalm will process assertions inside `assert` calls. Defaults to `false`.
- `rememberPropertyAssignmentsAfterCall`<br />
  Setting this to `false` means that any function calls will cause Psalm to forget anything it knew about object properties within the scope of the function it's currently analysing. This duplicates functionality that Hack has. Defaults to `true`.

### Project settings

- `<projectFiles>`<br />
  Contains a list of all the directories that Psalm should inspect
- `<fileExtensions>` (optional)<br />
  A list of extensions to search over. See [[Checking non-PHP files]] to understand how to extend this.
- `<plugins>` (optional)<br />
  A list of `<plugin filename="path_to_plugin.php" />` entries. See the [[Plugins]] section for more information.
- `<issueHandlers>` (optional)<br />
  If you don't want Psalm to complain about every single issue it finds, the issueHandler tag allows you to configure that. [[Dealing with code issues]] tells you more.
- `<mockClasses>` (optional)<br />
  Do you use mock classes in your tests? If you want Psalm to ignore them when checking files, include a fully-qualified path to the class with `<class name="Your\Namespace\ClassName" />`
- `<stubs>` (optional)<br />
  If you codebase uses classes and functions that are not visible to Psalm via reflection (e.g. if there are internal packages that your codebase relies on that are not available on the machine running Psalm), you can use stub files. Used by PhpStorm (a popular IDE) and others, stubs provide a description of classes and functions without the implementations. You can find a list of stubs for common classes [here](https://github.com/JetBrains/phpstorm-stubs). List out each file with `<file name="path/to/file.php" />`.