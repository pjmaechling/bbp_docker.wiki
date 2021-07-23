Documenting the Build process for bbp docker:
Use the python3 version of the bbp:

On the host computer Mac, create and move to a working directory: /Users/maechlin/bbpdocker

Retrieve the bbp distribution to install:
% git clone -b 19.8.0-python --single-branch https://github.com/SCECcode/bbp.git

## Install Questions List
<pre>
 Please select what velocity models (regions) you would like to install,
 using '1' for Yes, or '2' for No:

==> Would you like to install the Northern California region (27GB)?
==> Would you like to install the LA Basin region (25GB) needed for unit and acceptance tests to run?
==> Would you like to install the Central California region (14GB)?
==> Would you like to install the Mojave region (27GB)?
==> Would you like to install the Central Japan region (28GB)?

## Docker instructions
https://github.com/SCECcode/ucvm_docker/wiki

==> Would you like to install the Western Japan region (28GB)?
</pre>