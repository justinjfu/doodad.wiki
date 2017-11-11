This page covers the hyperparameter sweeper interface (which is a wrapper around normal doodad interface).

# Repository Setup

The first step is to set up a Sweeper object for your code repository. This mainly requires pointing doodad to all code dependencies, and needs to be reimplemented for each project.

This is an example for a project that uses [rllab](https://github.com/rll/rllab) and its mujoco environments. Your configuration will vary - generally if there are no dependencies you will only need to include the project folder as a dependency.

```
from doodad.easy_sweep import DoodadSweeper
import doodad.mount as mount

MOUNTS = [
    mount.MountLocal(local_dir='~/path/to/project/repo', pythonpath=True), # Code project folder
    mount.MountLocal(local_dir='~/path/to/rllab', pythonpath=True), # RLLAB
    mount.MountLocal(local_dir='~/path/to/.mujoco', pythonpath=True), # Mujoco
]

SWEEPER = DoodadSweeper(mounts=MOUNTS,
                        docker_img='dementrock/rllab3_shared',
                        docker_output_dir='/data',
)
```

For a more detailed explanation on "mount" objects, see the [tutorial](https://github.com/justinjfu/doodad/wiki/How-to-use-Doodad/) page.

That's it! Now we can start running jobs. If you want to use EC2, make sure you run the setup script first (see the [tutorial](https://github.com/justinjfu/doodad/wiki/How-to-use-Doodad/)).

# Running sweeps

The DoodadSweeper object contains several functions for running functions with different parameter settings. As a simple example, let's run an "experiment" locally.

```
from <my_sweeper_file> import SWEEPER

def example_function(param1=0, param2='c'):
    print('Running experiment with parameters:')
    print('\t',param1)
    print('\t',param2)

sweep_params = {
    'param1': [0,1,2],
    'param2': ['a', 'b'],
}

SWEEPER.run_sweep_serial(example_function, sweep_params, repeat=1)
```

We can also run this experiment in parallel locally.
```
SWEEPER.run_sweep_parallel(example_function, sweep_params, repeat=1)
```

Before trying to launch an ec2 job, it is helpful to test your configuration locally through docker.
```
SWEEPER.run_test_docker(example_function, sweep_params, repeat=1)
```

Finally, we can run our experiments on ec2!
```
SWEEPER.run_sweep_ec2(example_function, sweep_params, 
                      bucket_name='doodad.bucket', 
                      region='us-east-2', 
                      instance_type='c4.large',
                      repeat=1)
```