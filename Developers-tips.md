# Cython
## Compile in debug
```shell
make clean
export CYTHON_DEBUG=true
python setup.py build_ext --inplace
```

## Debugging
Run your python program with cython debugger :
```shell
cygdb . -- --args python3-dbg test.py
```

## Pytest
### Fatal Python error: Segmentation fault
- Compile the package in debug
- Run tests with `test.py` :
```python
import pytest

if __name__ == '__main__':
    pytest.main(["tests"])
```
and
```shell
cygdb . -- --args python3-dbg test.py
```