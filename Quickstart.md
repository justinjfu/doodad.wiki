This page covers simple examples for getting started with Doodad. For more detailed documentation on the API, see [Detailed Documentation](https://github.com/justinjfu/doodad/wiki/Detailed-Documentation).

# Table of Contents
1. [Hello World](#hello-world)
2. [Adding Dependencies](#adding-dependencies)
3. [Remote Workflow](#remote-workflow)

# Hello World

We can very quickly run shell commands using the `launch_api`:
```python
from doodad.launch import launch_api

launch_api.run_command(
    command='echo helloworld',
)
```
This command will launch a docker container and execute the command `echo helloworld` inside.

Next, we can try running a simple python program which replicates the above behavior. First, we can write the following hello world script:
```python
print('helloworld')
```

Save this script and remember the filename. We can run this script with the `run_python` command:
```python
from doodad.launch import launch_api

launch_api.run_python(
    target='path/to/hello_world.py',
)
```
Likewise, this will start a docker container and run the python script inside.

# Adding Dependencies
The hello world programs do not specify any data dependencies, so there is no mechanism for sending or retrieving data from the running script. We can specify these dependencies using "mount" objects. In the next example, let's include a text file and read it.

Save the following data as 'foo/secret.txt'
```
apple
```

Now, we need tell doodad to specify the 'foo' folder as a dependency. We can do this by creating a MountLocal object:
```python
from doodad import mount

mnt = mount.MountLocal(
    local_dir='foo',
    mount_point='./mymount',
    output=False
)
```
The mount_point argument specified where this folder will be available to the _running script_.

Now, let us finish writing the script.
```
from doodad.launch import launch_api

launch_api.run_command(
    command='cat ./mymount/secret.txt',
    mounts=[mnt]
)
```
When run, this should now print out the contents of `secret.txt`! 

Mount objects are useful for both specifying outputs and code/data dependencies. See the [documentation](https://github.com/justinjfu/doodad/wiki/Detailed-Documentation#input-and-output-data) for more details

# Remote Workflow
In order to launch jobs remotely, we need to specify a _launch mode_. Our previous examples have been using the local run mode, `mode.LocalMode()` by default. A standard workflow is to use LocalMode to verify your code works locally, before running remotely..

Let's take our example from the previous section. To run a job remotely, we simply need to pass in the appropriate launch mode.
```python
from doodad.launch import launch_api
from doodad import mode

local = mode.LocalMode()
gcp_mode = mode.GCPMode(<fill in arguments>)

mnt = mount.MountLocal(
    local_dir='foo',
    mount_point='./mymount',
    output=False
)

# This will run locally
launch_api.run_command(
    command='cat ./mymount/secret.txt',
    mounts=[mnt],
    mode=local,
)

# This will run remotely
launch_api.run_command(
    command='cat ./mymount/secret.txt',
    mounts=[mnt],
    mode=gcp_mode,
)
```
