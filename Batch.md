# Batch Running

**Flags:** `-bt, --batch`

Run a special mode that takes input files as lists of batch commands to run sequentially. Each command has to be its own line and must be followed by a semicolon (`;`). Commented lines may start with either `REM` or `#`. Multiple batch files are allowed but they will be run independently from each other.

The following commands are currently implemented:

| Description | Command and Arguments |
| ----------- | --------------------- |
| Set a header field (if default) | `set(header.field, value);` |
| Parse new file(s) | `input(datpath, ...);` |
| Perform a dir2dat | `d2d(path, ...);` |
| Filter on a field and value | `filter(machine.field or item.field, value, [negate = false]);` |
| Apply a MAME Extra INI for a field | `extra(field, inipath);` |
| Perform a split/merge | `merge(split or merged or nonmerged or full or device);` |
| Set game names from description | `descname();` |
| Run 1G1R on the items | `1g1r(region, ...);` |
| Split into one rom per game | `orpg();` |
| Remove fields from games/items | `remove(machine.field or item.field, ...);` |
| Remove scene dates from names | `sds();` |
| Add new output format(s) | `format(datformat, ...);` |
| Set the output directory | `output(outdir);` |
| Write the internal items | `write([overwrite = true]);` |
| Reset the internal state | `reset();` |

## Examples

Read a file in, set an output directory, filter to games with Europe in the name, and then write out.

	REM Add input
	input("path\to\dat.xml");

	REM Set output dir
	output("path\to\output");

	REM Filter out anything that has a game name with "Europe"
	filter(machine.name, "^.*?\(.*Europe.*\)$", true);

	REM Write out the file
	write();

	REM Reset the internal state (unnecessary since this is the last step)
	reset();

Read a file in, set the output filename, filter to games without the cloneof tag, and then write out

	REM Set output filename
	set (header.filename, "NewFilename.xml");

	REM Add input
	input("path\to\dat.xml");

	REM Set output dir
	output("path\to\output");

	REM Filter out anything that includes a cloneof tag
	filter("machine.cloneof", ".+", true);

	REM Write out the file
	write();