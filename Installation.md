## Install from GitHub
(Currently the only method)
```
# Clone the master branch
foo@bar:~$ git clone https://github.com/smeisler/fsub-extractor.git
foo@bar:~$ cd fsub-extractor
foo@bar:~$ pip install -e .   # for end user
# You may remove the original source code if you are an end user:
foo@bar:~$ cd ..
foo@bar:~$ rm -r fsub-extractor`
```
If you are a developer, and if there is any update in the source code locally, you may update the installation with:
```
# Suppose you're in root directory of fsub-extractor source code:
foo@bar:~$ pip install -e .    # for developer to update
```

## Install from PyPi
We will update this when have a version distributed on PyPi.

## Containerized Distribution
We are working on making a Docker container (currently focusing on minimizing the image size - please reach out if you have experience with this!).