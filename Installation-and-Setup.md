# Install from source

1. create a virtualenv
2. install via `#> python setup.py install` or run `pip install`

```
#> git clone https://github.com/ethereum/evmlab.git && cd evmlab
#> virtualenv -p python3 .env3
#> . .env3/bin/activate
(.env3)#> pip install -e .  # install evmlab
```

# Install from pypi (linux)

```
#> virtualenv -p python3 .env3
#> . .env3/bin/activate
(.env3)#> pip install evmlab
```