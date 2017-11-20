# nAttrMon Objects

The following is a list of the current objects base for Inputs, Outputs and Validations:

| Type | Name | Category | Description |
|-----:|------|----------|-------------|
| Input | nInput_AFPing | RAID | Executes the RAID Ping AF operation to determine if an instance is responsive. |
| Input | nInput_CBPMSemaphores | RAID | Checks the values of RAID's instance semaphores. |
| Input | nInput_DB | DB | Executes a SQL query and returns the result as input. |
| Input | nInput_FMSRuleStatus | RAID | Gets each RAID FMS engine rule status (active, inactive, inactive by anti-flooding) |
| Input | nInput_Filesystem | OS | Per unix mount point gets the total, used, free and % used space and inode totals. |
| Input | nInput_FilesystemCount | OS | Per filepath and filename regular expression filter, returns the total count and size, the min, max and avg size of existing files, the date of the newest file and oldest file. |
| Input | nInput_IMMemory | RAID | Returns the current RAID instance reported IM memory. |
| Input | nInput_LogErrorAgg | OS | Given a regular expression pattern returns the number of occurrences of that pattern in specific files (useful to aggregate the count of Java exceptions on a log file, for example).  |
| Input | nInput_OSInfo | OS | Returns the operating system load, load average, free, swap and commit memory. |
| Input | nInput_RAIDMemory | RAID | Returns the current RAID instance reported memory. |
| Input | nInput_RunningFlows | RAID | Returns the current BPM running flows. |
| Input | nInput_Semaphores | RAID | Returns the current BPM semaphores values. |
| Input | nInput_Sessions | RAID | Returns the current sessions list for a RAID instance. |
| Input | nInput_Shell | OS | Executes and returns the output of a shell command (parsing or not the output as JSON). |
| Output | nOutput_EmailWarnings | Output Warning | If there is any new level HIGH warning it will send an email with it. |
| Output | nOutput_H2 | Output History | Records the attribute values and warnings on a H2 database. |
| Output | nOutput_HTTP | Output HTTP | Provides a minimal HTTP interface to check attribute values, warnings and output history (if activated). |
| Output | nOutput_HTTP_JSON | Output HTTP | Provides a JSON full dump of the current attribute, attribute values and warnings. |
| Output | nOutput_Log | Output Log | Outputs the current attribute values into a text log file. |
| Output | nOutput_Oracle | Output History | Records the attribute values and warnings on a Oracle database. |
| Output | nOutput_Stdout | Output Log | Outputs the current attribute values into the stdout. |
| Output | [nOutput_Channels](nAttrMon-nOutput-Channels) | Output Channels | Exposes several OpenAF channels with attributes, values, warnings and plugs plus access to operational functionality. |
| Validation | nValidation_AFPing | | |
| Validation | nValidation_Semaphores | | |
| Validation | nValidation_Yellows | | |
