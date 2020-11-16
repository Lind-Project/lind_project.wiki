## Building binaries for Lind:
The scripts for cross-compilation and building of programs in `lind_project/tests/applications/` are in the executable `bootstrap_nacl` files in their respective folders. 

## Running Lind binaries:
After running the `bootstrap_nacl` file, the resulting binaries can be run like the .nexe files after being copied into the Lind file system.

## Information about specific programs:

### Python
The source code needed to build Python and the `bootstrap_nacl` file is located at `lind_project/tests/applications/python/`

The binary is built into the root folder of the source code (`lind_project/tests/applications/python/`).

The build process will give an error message at some point as it requires the running of some built intermediary binaries to generate certain required files. At that point, the `bootstrap_nacl` script will build a native version of Python into the `python-native` folder, copy the required files to the main folder and carry on the build process. 

In the end, there will be another error as the `make` process will try to run the cross-compiled code on the native machine. However, Python will already have been built at this point, and the resulting executable can be deemed valid.

The details about the building process can be found under [Issue 65](https://github.com/Lind-Project/lind_project/issues/65) in GitHub.

### Nginx
The source code needed to build Nginx and the `bootstrap_nacl` file is located at `lind_project/tests/applications/nginx/`

The executable binary is built into `objs` after the completion of `bootstrap_nacl`.

The details about the building process can be found under [Issue 63](https://github.com/Lind-Project/lind_project/issues/63) in GitHub.

### PostgreSQL
The source code needed to build PostgreSQL and the `bootstrap_nacl file` are located at `lind_project/tests/applications/postgres/`

The binary is built into the root folder of the source code (`lind_project/tests/applications/postgres/`).

The details about the building process can be found under [Issue 64](https://github.com/Lind-Project/lind_project/issues/64) in GitHub.





