Once you've set up your config file, you can run Psalm from your project's root directory with
```bash
./vendor/bin/psalm
```

and Psalm will scan all files in the project referenced by `<inspectFiles>`.

If you want to run on specific files, use
```bash
./vendor/bin/psalm file1.php [file2.php...]
```

### Command-line options

- `--help`<br />
  Display the list of help options
- `--debug`<br />
  With this flag, Psalm will list the files it's scanning, and provide a summary of memory usage
- `--config`<br />
  Path to a configuration file, if not ./psalm.xml
- `--monochrome`<br />
  Disables colored output
- `--show-info=[BOOLEAN]`<br />
  Show non-error parser findings.
- `--diff`<br />
  Only check files that have changed (and their dependents) since the last successful run
- `--self-check`<br />
  Make Psalm check itself (useful when making updates to Psalm)
- `--output-format=json|console`<br />
  Get regular text output, or get output formatted as JSON
- `--find-dead-code`  
  Look for dead code
- `--find-references-to=[class|method]`  
  Searches the codebase for references to the given fully-qualified class or method, where method is in the format `class::methodName`
- `--threads=[x]`  
  Run Psalm's analysis in multiple threads (defaults to 1)