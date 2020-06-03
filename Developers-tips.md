# Cython
## Pytest
### Fatal Python error: Segmentation fault
Compile your package with
```shell
make clean
export CYTHON_DEBUG=true
python setup.py build_ext --inplace
```
Run tests with
```shell
cygdb . -- --args pytest tests
```
or
```shell
pytest tests --pdb
```