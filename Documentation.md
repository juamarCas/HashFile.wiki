# HashFile Dbus API documentation
This script consists of a D-Bus service that receives a file path, hash it with a desired algorithm, and then returns a token representing the result. It receives a configuration file ".ini" as a parameter, in that file the max number of simultaneous operations and a path to a log file specified by the user.

## D-Bus API
These are the methods that the user can access to get some information:
* _**MaximoSolicitudes**_, returns the maximum number of simultaneous solicitudes the software can make.
* _**SetMaximoSolicitudes**_, receives an integer that sets the new maximum simultaneous solicitudes.
* _**SolicitudesActivas**_, returns the number of active solicitudes.
* _**calcular**_, this method receives a path to a file in string format, a hash type in string format, and returns an object that contains the resulting operation. It calls the </br>
"Operation" method that validates the hash type and the maximum number of solicitudes allowed, the result is also printed in the text file specified in the ".ini" file. This is a list of valid hashing algorithms:
1) sha1
2) sha224
3) sha256
4) sha384
5) sha512
6) blake2b
7) blake2s
8) md5

* _**terminado**_, is a signal that is called at the end of the "calcular" method

## Ini file
The ".ini" file contains configuration parameters for the initial maximum number of simultaneous solicitudes and the path to a log file, by default, the code is expecting a file called _config.ini_ located in the _/home_ directory. This is an example of a config.ini file:
```
[config]
maximoactivas=5
logfile_path= /home/user/log.txt
```

If the user wants to change the ".ini" default location and name has to modify a little bit the .service file. This file is located in the following path: /etc/systemd/system/hashService.service and looks like the following:

```
[Unit]
Description=File hash service
After=network.target

[Service]
ExecStart=/usr/bin/python3 /usr/bin/HashFile.py --input_file /home/config.ini
Restart=always

[Install]
WantedBy=multi-user.target
```
config the --input_file parameter value to match your file.

## REST API
The rest API is installed in the following route
```
/usr/bin/HashAPI
```
to run it, the user have to access its virtual environment
```
source /usr/bin/hashapi-env/bin/activate
```
it runs at port 8000.

it consists only in the following post rout:
post _/hash/{hashType}_

where the hashType has to be one of the valid hash algorithms mentioned before.

example of the petition:
```
curl -L -X  POST -F "file=@/path/to/file" http://localhost:8000/hash/md5/

```

