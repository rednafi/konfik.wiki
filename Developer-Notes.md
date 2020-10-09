## 🥯 Update Cadence

If there's a bump in the dependency versions, then release a new version every month on day 1.

## 📰 Publication Pipeline

After installing and configuring all the dependencies, run:
```
make publish
```
This will ask for your PyPI username and password. I don't want to do this via CI for reasons!

## Upload Coverage Report

See codecov token in the secrets! 
```
bash -c 'bash <(curl -s https://codecov.io/bash) -t $CODE_COV_TOKEN```
```