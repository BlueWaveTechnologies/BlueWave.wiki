
## Prerequisites
Install PyMuPDF and PyDivSufSort

### Online Installation
```
pip3 install pymupdf
pip3 install pydivsufsort
```
Alternatively
```
python -m pip install --upgrade pymupdf
python -m pip install --upgrade pydivsufsort
```

### Offline Installation
Offline installation requires a .whl file that can be downloaded here:

https://pypi.org/project/PyMuPDF/#files

Once the correct wheel file is downloaded it can be installed like this:
```
pip3 install PyMuPDF-1.19.1-cp36-cp36m-manylinux1_x86_64.whl
```
Note that the wheel files for Linux may need to be renamed to conform to whatever pip supports. You can get a list of tags by running the following python script
```python
>>> import pip
>>> pip.pep425tags.get_supported()
```

## Source Repository
https://github.com/kartographia/pdf-compare