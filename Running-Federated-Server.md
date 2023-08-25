## Running Federated Server
Given configuration file ```configs.yaml``` Federated Server can be run from python using the ```run_fl_server.py``` file (with appropriate arguments discussed after) located under the ```src``` folder using:

```bash
python src/run_fl_server.py \
    --server_address=$SERVER_ADDRESS \
    --config_file="path/to/configs.yaml" \
    --log_host=$LOG_SERVER_ADDRESS
```

## Server Command Line Arguments
All server side arguments are discussed here

| Argument | Default | Type | Description |
| ---- | :----: | :--: | -------- |
| server_address | 127.0.0.1:8080 | str | Use this flag to setup the listen interface for the server. All clients will connect to this address. |
| config_file | No default | str | Use this flag to specify the configurations file in YAML format. |

Refer to this minimal [example run](https://github.com/usamazf/flower-PoisonAttack/wiki/Example-Run) in order to fully understand the correct usage of these flags.
| log_host | No default | str | Use this flag to specify the address for the log handling server. Optional and left blank in most cases. |


