### Configuration

create yaml config for mysql test

mysql.yaml samle:

    explicit_nodes:
        "ssh://USER@HOST::KEY_FILE": testnode
    
    tests:
        - mysql:
            cfg: mysql
    
    internal:
        var_dir_root: /tmp/perf_tests
    
    logging:
        extra_logs: 1

### Run tests 

command example for running tests:

     python -m wally mysql.yaml
    
### Limitations
Works only on root filesystem