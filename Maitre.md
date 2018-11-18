Maitre is a new launcher script to execute transformations and jobs.
Here are the options at this point in time.
It uses standard option formats.

If you specify both a run configuration and other options (like slave), the specific options take precedent since you obviously feel strong about it.

**LIMITATION**: It doesn't support repositories yet. (feel free to create an issue if you need it)

Run `sh maitre.sh -h` to see the options list.

**NOTE**: the -e (--environment) only works in combination with the [Kettle Environment](https://github.com/mattcasters/kettle-environment) plugin.


***
```
Usage: <main class> [-acdghjmotx] [-f=<filename>] [-l=<level>]
                    [-q=<queryDelay>] [-r=<runConfigurationName>]
                    [-s=<slaveServerName>] [-p=<parameters>[,
                    <parameters>...]]...
  -a, --safemode          Run in safe mode
  -c, --clustered         Execute clustered on the specified slave server (the
                            master)
  -d, --dontwait          Do not wait until the remote job or transformation is done
  -e, --environment=<environment>
                          The name of the environment to use
  -f, --file=<filename>   The filename of the job or transformation to run
  -g, --remotelog         Write out the remote log of remote executions
  -h, --help              Displays this help message and quits.
  -j, --job               Force execution of a job
  -l, --level=<level>     The debug level, one of NONE, MINIMAL, BASIC, DETAILED,
                            DEBUG, ROWLEVEL
  -m, --metrics           Gather metrics
  -o, --printoptions      Print the used options
  -p, --parameters=<parameters>[,<parameters>...]
                          A comma separated list of PARAMTER=VALUE pairs
  -q, --querydelay=<queryDelay>
                          Delay between querying of remote servers
  -r, --runconfig=<runConfigurationName>
                          The name of the Run Configuration to use
  -s, --slave=<slaveServerName>
                          The slave server to run on
  -t, --transformation    Force execution of a transformation
  -x, --export            Export all resources and send them to the slave server
```