Maitre is a new launcher script to execute transformations and jobs.
Here are the options at this point in time.
It uses standard option formats.

If you specify both a run configuration and other options (like slave), the specific options take precedent since you obviously feel strong about it.

**LIMITATION**: It doesn't support repositories yet. (feel free to create an issue if you need it)

Run `sh maitre.sh -h` to see the options list.

**NOTE**: the -e (--environment) only works in combination with the Kettle Environment plugin.