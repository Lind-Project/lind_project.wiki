Lind comes with an automated test suite for testing whether C programs run the same natively as they do within Lind. 

In short, the test suite (located at tests/test_cases/suite.sh) does the following:

1. It compiles each specified file using both the standard gcc and the NaCl's gcc

2. It copies the files compiled with NaCl's gcc into Lind's file system

3. For each specified file, the version compiled for Lind and the version compiled for native is run, and the outputs are compared. If the file is specified as nondeterministic, the outputs are sent to a python script which makes sure that the Lind compiled one is sane compared to the native one. If any test fails, the exit code of the test suite will be nonzero.

# Using the test suite

suite.sh should be invoked in the following way: 

`./suite.sh [<non-deterministic files>] [-d <deterministic files>] [-v]`

<non-deterministic files> should be files that consist of a newline separated list of the non-deterministic C files that you want to compile for the test. <deterministic files> should be the same but for deterministic C files. -v specifies verbosity.

For each nondeterministic test example.c, there should be a corresponding python file example.py, which will receive the output from the Lind compiled version and the output from the native compiled version (in that order) in argv, and exit with 0 on success and some other value on failure.