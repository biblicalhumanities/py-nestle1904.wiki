* copy `Nestle1904.csv` from https://github.com/biblicalhumanities/Nestle1904/tree/master/morph into this repo and commit it
* update the version number in `setup.py`
* go to https://github.com/biblicalhumanities/py-nestle1904/releases and do a release (see existing releases for convention for tag and release name). Feel free to include a change log.
* run `git clean -fdx` to delete anything not committed 
* publish to pypi with `python setup.py sdist upload`