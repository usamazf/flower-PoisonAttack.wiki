## Running Federated Workers
We can run any number of instances of the clients using the ```run_fl_clients.py``` file (with appropriate command line arguments discussed after) located under ```src``` folder (Note: in case you want to run multiple types of clients you need to run this file multiple times in different terminals).

```bash
python src/run_fl_clients.py \
    --server_address=$SERVER_ADDRESS \
    --config_file="path/to/config/file.yaml" \
    --log_host=$LOG_SERVER_ADDRESS \
    --client_type=type_of_client_to_run[HONEST or MPAF or RAND] \
    --total_clients=total_clients_in_the_federation \
    --num_clients=number_of_client_instances_to_run \
    --start_cid=starting_client_id_of_these_set_of_clients
```

## Worker Command Line Arguments
All client side arguments are discussed here

| Argument | Default | Type | Description |
| ---- | :----: | :--: | -------- |
| server_address | 127.0.0.1:8080 | str | Use this flag to specify the listening servers address. |
| config_file | No default | str | Use this flag to specify the configurations file in YAML format. |
| log_host | No default | str | Use this flag to specify the address for the log handling server. Optional and left blank in most cases. |
| client_type | HONEST | str | Use this flag to specify the type of client to run. Currently we have implementation for 3 types of clients more will be added in the future and can also be implemented by the yourself. |
| total_clients | No default | int | Use this flag to specify total number of clients you wish to run regardless of their types. This is useful when you need to split your centralized data among clients in some sort of distribution. |
| num_clients | No default | int | Use this flag to specify how many clients you wish to run under current configuration. |
| start_cid | No default | int | Use this flag to specify the client id of the first client under this run. It should always start with 0 and in each successive run should be modified based on num_clients flag |

Refer to this minimal [example run](https://github.com/usamazf/flower-PoisonAttack/wiki/Example-Run) in order to fully understand the correct usage of these flags.


