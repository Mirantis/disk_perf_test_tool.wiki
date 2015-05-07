### Configuration

create yaml config for mysql test

mysql.yaml samle:

    # tests part 
    tests:
        - mysql:
            warehouses: 20
        - pgbench:
            num_clients: 4
            transactions_per_client: 10


### Run tests 

command example for running tests:

     python -m wally mysql.yaml
    
### Limitations
Works only on root filesystem