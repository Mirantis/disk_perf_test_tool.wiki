Use next configuration file:

    explicit_nodes:
        local: testnode
        _OR_
        "SSH_CREDS": testnode

    internal:
        var_dir_root: /tmp/perf_tests

    tests:
        - io:
            cfg: hdd
            prefill_files: false
            use_sudo: false
            test_logging: true
            params:
                FILENAME: PATH_TO_FILE_OR_DEVICE
                NUM_ROUNDS: 7

    logging:
        extra_logs: 1
