General rules for code development on PROPKA 3.

## Documentation
Follow [Napoleon - Marching toward legible docstrings](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/index.html) guidelines.

## Imports
### Runtime
PROPKA 3 does not require any packages outside the standard library. 

If any external packages are needed, discuss in a PR first.

### Tests
Tests require
- pytest
- numpy
- pandas