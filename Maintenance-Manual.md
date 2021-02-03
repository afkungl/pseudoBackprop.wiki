Notes on how to build and contribute to the code

# Workflow and contribution instructions

## Testing

We use [nosetest](https://nose.readthedocs.io/en/latest/) for testing.
To run all the tests type in the root of the project directory:
```bash
nosetests
```
Or to run a single test write for example
```bash
nosetest tests/import_test.py
```

## Codestyle and code-hygiene

To ensure style and quality run [pycodestyle](https://pypi.org/project/pycodestyle/) and [pylint](http://pylint.pycqa.org/en/latest/) on the source code.
For pycodestyle run for example:
```bash
pycodestyle tests/import_test.py
```
and for pylint:
```bash
pylint tests/import_test.py
```