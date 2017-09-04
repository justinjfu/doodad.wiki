Launch modes: Choosing where to run a script
====
Local
----
```
doodad.mode.Local()
```
This mode simply runs a script via command line using the default python command. It does not take in any arguments.

Local Docker
----
```
doodad.mode.LocalDocker(
    image=[str:'ubuntu:16.04']
)
```
This mode launches scripts inside a local docker instance, using the specified docker image. Docker must be installed on the *local* for this to work.

SSH (via Docker)
----
```
doodad.mode.SSHDocker(
    image=[str:'ubuntu:16.04']
    credentials=[SSHCredentials],
)
```
This mode launches scripts inside a remote docker instance, using the specified docker image. Docker must be installed on the *host* machine for this to work.

The recommended way to specify credentials is to point to an identity file, i.e.:
```
credentials = doodad.ssh.SSHCredentials(
    hostname=[str],
    username=[str],
    identity_file=[str]
)
```

EC2 (via Docker)
----
EC2 is supported via spot instances.

The easiest way to set up EC2 is to use the `scripts/setup_ec2.py` file and use the `EC2AutoconfigDocker` constructor:
```
doodad.mode.EC2AutoconfigDocker(
    image=[str:'ubuntu:16.04'],
    region=[str:'us-west-1'],  # EC2 region
    instance_type=[str:'m3.medium'],  # EC2 instance type
    spot_price=[float:0.02],  # Maximum bid price
    s3_log_prefix=[str:'experiment'], # Folder to store log files under
    terminate=[bool:True],  # Whether to terminate on finishing job
)
```
Output files will be stored on S3 under the folder `s3://<bucket_name>/doodad/<s3_log_prefix>/run_XXXXXXX`

EC2 instance types can be found [here](https://aws.amazon.com/ec2/instance-types/) and spot prices [here](https://aws.amazon.com/ec2/spot/pricing/). Generally, the `c4` instances offer good performance, adequate memory, and good price.

Input and output data
====