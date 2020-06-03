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
- Run tests with
```shell
cygdb . -- --args pytest tests
```
or
```shell
pytest tests --pdb
```