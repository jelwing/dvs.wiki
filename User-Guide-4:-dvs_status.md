# Overview
After files have been [added](https://github.com/jelwing/dvs/wiki/User-Guide-3:-dvs_add), a report on their version status can be generated with `dvs_status`. Any collaborator in a repository initialized with dvs can status file versions with `dvs_status` whether or not they were the user who added the versioned files.

# Arguments

```
dvs_status(
    files = c("path/to/file1", "path/to/file2"), # required
    split_output = FALSE # optional
)
```
- `files`: a vector of file globs representing the set of previously-added files to status 

- `split_output` optional: a bool indicating whether the output should be one or two data frames. It is FALSE by default.

    - when FALSE, the output is a single data frame whose rows are the files attempted to status in the given `dvs_status` operation

        - if a given file failed to be statused, the value of the outcome column is `error`

    - when TRUE, a list of two data frames is returned: successes and failures

        - rows in successes are successfully statused file inputs

        - rows in failures are inputs that returned errors

see more about output [here](https://a2-ai.atlassian.net/wiki/spaces/~7120200c5b1616079b4f65aa345ed4fb5fe884/pages/396099590/dvs+status#Output)

# Input
If no input is given, i.e. `dvs_status()` is run, every previously added file in the git repository is statused

Files can be inputted by name or by their metadata file name.

`dvs_status("pk_data.csv")` is equivalent to
`dvs_status("pk_data.csv.dvs")`; i.e. both status `pk_data.csv`

Files globs will automatically skip over non-metadata files even if they fall under scope of the glob. For example, if a `.gitignore` exists in `data/derived`, `dvs_status("data/derived/*")` will not attempt to status the `.gitignore` from the storage directory.

# Example
#### Input:
```
dvs_status()
```

#### Output: (columns truncated for example)

![acc86d90-a431-4ee4-b6e6-59676be62bf4](https://github.com/user-attachments/assets/72100319-4489-41e1-bbc5-64c1e2bf6f6e)

# Output
- The output is one data frame if `split_output = TRUE`.

- The output is a list of two data frames if `split_output = FALSE`

    - one for successes: files successfully statused

    - one for failures: files resulting in errors during the given operation

## One data frame output
Includes rows for each inputted file with columns:

- `relative_path`: relative path to the file with respect to where the operation was called

- `status`:

- `current`: the file is present in the project directory and matches the version in the storage directory

- `absent`: the file isn't present in the project directory

- `unsynced`: the file is present in the project directory, but doesn't match the version on in the storage directory

- `error`: the file failed to be statused, e.g. if a non-existing file is inputted

file_size_bytes: the current size of the file in bytes

blake3_checksum: the hash of the file via the blake3 algorithm

time_stamp: the ISO 8601 Zulu time of the most recent file version in the storage directory 

saved_by: the user who uploaded the most recent file version in the storage directory

message: the message inputted to the dvs_add command that added the most recent file version in the storage directory

absolute_path: the absolute path of the file

input: 

If inputted explicitly via file glob or path: the file name

if inputted implicitly via dvs_status() (without input): NA

error: if the outcome was error, the error type, else NA

error message: if the outcome was error, the error message (if there was one), else NA

Example  
(data frame columns 1-5)

Open Screenshot 2024-05-17 at 10.28.53 AM.png

(data frame continued, columns 6-11)

Open Screenshot 2024-05-17 at 10.29.09 AM.png

## Two data frame output
Successes
$successes includes rows for each successfully statused file with columns:

relative_path: relative path to the file with respect to where the operation was called

status: (doesn’t include error status)

current: the file is present in the project directory and matches the version in the storage directory

absent: the file isn't present in the project directory

unsynced: the file is present in the project directory, but doesn't match the version on in the storage directory

file_size_bytes: current size of the file in bytes

time_stamp: the ISO 8601 Zulu time of the most recent file version in the storage directory 

saved_by: the user who uploaded the most recent file version in the storage directory

message: the message inputted to the dvs_add command that added the most recent file version in the storage directory

blake3_checksum: hash of the file via the blake3 algorithm

absolute_path: canonicalized path of the file

Example
Input:



status <- dvs_status(
    files = c(pk_data3_path, pk_data2_path, pk_data4_path, pk_data_path), 
    split_output = TRUE)
status$successes
Output:

Open Screenshot 2024-05-17 at 10.32.57 AM.png

Failures
$failures includes rows for each failed-to-status file with columns:

input: file path or glob input to dvs_status

error: error type, e.g. file not added

error_message: output error message if there was one

relative_path: relative path to the file with respect to where the operation was called

absolute_path: canonicalized path of the file

Example
Input:



status <- dvs_status(
    files = c(pk_data3_path, pk_data2_path, pk_data4_path, pk_data_path), 
    split_output = TRUE)
status$failures
Output:

Open Screenshot 2024-05-17 at 12.16.14 PM.png

Errors
If an error occurs in executing the command (a function error), dvs_status returns an error.

If an error occurs in operating on a specific file (a file error), that error is indicated in the data frame output.

Function errors
No operation is performed by dvs_status; as an information-gathering function, it won’t affect file versioning.

Function error types
dvs_status will return an error (not a data frame) in any of the following instances:

dvs_status is run in a directory outside a git repository

the repository hasn’t been initialized with dvs_init i.e. there is no dvs.yaml present in the root.

File errors
If an error occurs in giving the status of a specific file input, then the function itself will not return an error, rather, the error will be indicated in the data frame output. 

File errors are given depending on the value of the input parameter split_output.

If split_output = FALSE (by default), 

an error is indicated as present if the outcome column has value error

the error type is indicated in the error column (for files without errors adding, the error column is NA

the error message (if there was one) is indicated in the error_message column. If there was no error or no error message, the error_message column is NA.

If split_output = TRUE 

files incurring errors in the add operation will be in the $failures component of the outputted list of data frames

files successfully added will be in the $successes component of the outputted list of data frames

File error types
The data frame returned from dvs_status could have any of the following error types in the error column for a given file:

path is a directory

file not added

metadata file not loaded

hash not found

 

Piping Patterns
dvs_status is a great function to employ in [piping patterns](https://a2-ai.atlassian.net/wiki/spaces/~7120200c5b1616079b4f65aa345ed4fb5fe884/pages/402260008).