
## Prerequisites
Install PyMuPDF

### Online Installation
```
pip3 download pymupdf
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
https://github.com/Azimuth1/CDRH_analysis/blob/develop/explore/exploreMisc/compare_pdfs/py/compare_pdfs.py
https://github.com/Azimuth1/CDRH_analysis/blob/develop/explore/exploreMisc/compare_pdfs/py/pdf_to_img.py