# ***plain specification language examples

## Quick start

This repository includes the examples demonstrating [***plain specification language](https://www.plainlang.org/) on different use cases and using different implementation technologies.

List of examples:

```text
hello-world/
  golang/
  python/
  react/
pong/
  python/
  flutter/
task-manager/
  python/
  react/
```

Please see `README` files in respective folders for details on how the examples should be regenerated and run.

## Prerequisites

These examples are regenerated with [rs-toolkit](https://github.com/plainlang/rs-toolkit), the regenerative software toolkit for your favourite AI coding agent. It turns ***plain specs into working, tested code.

rs-toolkit needs Node.js 22 or newer and Python 3.8 or newer. Install it using the command:

```bash
npx @plainlang/rs-toolkit install
```

The installer asks for a scope. Choose `project` to install it only in the current folder, so run the command in the folder of the example. Choose `global` to use it in all your projects. For all options, see the [installation instructions](https://github.com/plainlang/rs-toolkit#installation).

After rs-toolkit is installed, open the folder of an example in your agent and regenerate the code from its ***plain specification file:

```text
/regenerate name_of_specs_file.plain
```

### Other regeneration tools

The examples also work with other regeneration tools that speak ***plain, such as [codeplain](https://github.com/Codeplain-ai/codeplain). With codeplain installed, run this command in the folder of an example:

```bash
codeplain name_of_specs_file.plain
```

## Additional Resources

### Documentation

- For more details on the ***plain format, see the [***plain language specification](https://www.plainlang.org/).
- For creating your own ***plain project, adding features and all available skills, see the [rs-toolkit documentation](https://github.com/plainlang/rs-toolkit#readme).

### Configuration file

Each example includes a `config.yaml` file with its settings, such as the test scripts, the folder with the test scenarios and the folder for the generated code.

### Test scenarios

Each functionality in a `.plain` file starts with a `# <func-id>` heading. Its test scenarios are in a
separate test plain file, by convention `tests/<module>/<func-id>.plain`. The
folder is named by `tests-folder` in `config.yaml`, and the conformance tests are generated from the
scenarios in it.

### Scripts

Folder `scripts` contains scripts that run the unit and conformance tests of these examples.