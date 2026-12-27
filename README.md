DevOps CI Pipeline

This project demonstrates Continuous Integration (CI) using Github Actions.

What it does
Everytime code is pushed, Github Actions automatically:
a) Downloads the code
b) Installs Python 3.11
c) Install pytest
d) Runs the test in test_app.py

If tests pass, the pipeline shows green. If tests fail, it shows red
