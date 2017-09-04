Launch modes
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

This mode is useful for local debugging before running over SSH or EC2.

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

The easiest way to set up EC2 is to use the `scripts/setup_ec2.py` file and use the `EC2AutoconfigDocker` constructor (Use the `EC2SpotDocker` class to customize AWS specific details):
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

```
doodad.mount.MountLocal(
    local_dir=[str], # The name of this directory on disk
    mount_point=[str], # The name of this directory as visible to the script
    pythonpath=[bool:False], #
    output=[bool:False], # Whether this directory is an empty directory for storing outputs.
    filter_ext=[tuple(str):('.pyc', '.log', '.git', '.mp4')], # File extensions to not include
    filter_dir=[tuple(str):('data')] # Directories to ignore
)
```

For remote launch modes (EC2, SSH), non-output directories will be copied to the remote server. Output directories will not be copied.

**For SSH, output directories will not be copied back automatically. The directories will also show up as root permissions on disk, so you must copy back the data manually**. I am currently working on a fix for this.

EC2
-----
For EC2, all output mounts must be replaced by S3 mounts:
```
doodad.mount.MountS3(
    s3_path=[str],
    mount_point=[str],
    output=[bool:True],
    sync_interval=[int:15],
    include_types=[tuple(str):('*.txt', '*.csv', '*.json', '*.gz', '*.tar', '*.log', '*.pkl')]
)
```
The contents of this folder will by synced to `s3://<bucket_name>/doodad/<s3_log_prefix>/run_XXXXXXX/<s3_path>`

