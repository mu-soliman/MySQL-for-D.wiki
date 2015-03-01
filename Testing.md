Testing is done mainly using unittest blocks that are compiled with the debug version. 

Testing should be done against a MySQL server instance. Server parameters are loaded from YAML file called TestConfig.yaml. This is a sample file to show its structure: 

    ServerAddress : 127.0.0.1
    Port : 3306
    Username : root
    Password : password 