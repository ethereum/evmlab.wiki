# Fuzzer

## setup

* install evmlab with extras: `fuzztests, docker`  
    ``` pip install -e ".[fuzztests,docker]"```

## execute the fuzzer

```#> utilities/fuzzer.py```

## FAQ

* make sure the directory structure from `statetests.ini::tests_path` is writeable by `fuzzer.py` as it is used to store logs and testcase files
* 409 Client Error - Conflict - container already in use   
    ```docker.errors.APIError: 409 Client Error: Conflict ("Conflict. The container name "/parity" is already in use by container "...ID...". You have to remove (or rename) that container to be able to reuse that name.")```       
  * **--> FIX:** `docker container rm "/parity"` and `docker container rm "/geth"`
* Docker API version error
  * **--> FIX:** `upgrade docker-ce to latest version`