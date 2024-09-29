# Overview
After [initializing](https://github.com/jelwing/dvs/wiki/User-Guide-2:-dvs_init), data files can be versioned with `dvs_add`, which copies them to the initialized storage directory to be retrieved later by collaborators.

If the permissions and group were set during initialization, files added to the storage directory will inherit these attributes.

A successful `dvs_add` operation on a file will

- copy the file to the storage directory with its initialized permissions and group, if specified

- create a corresponding metadata file in the parent directory of the inputted file

- create a .gitignore in the parent directory of the inputted file if one doesn't already exist

- append entries to exclude the inputted file and include its corresponding metadata file

# Metadata files
`dvs_add` will generate a corresponding metadata file for each added file in its parent directory, generally named `<file_name>.dvs`. These files contain information to assist dvs in file versioning

It will look something like this:

```
{
  "blake3_checksum": "2ce4e136263c7022f7ee7916a325d342ae09d867f17a5d684bb1e42c84f0e2c5",
  "file_size_bytes": 69,
  "time_stamp": "2024-05-15T15:57:52.830Z",
  "message": "finished pk data assembly",
  "saved_by": "jenna"
}
```

The first entry is the hash of the versioned file's contents via the blake3 algorithm.
This hash is used to both track the most current version of the added file and create the path for the file's copy in the storage directory.

The idea is to upload these metadata files to Git in lieu of their corresponding files.

# Arguments

```
dvs_add(
    files = c("path/to/file1", "path/to/file2"), # required
    message = "assembled data sets for project X", # optional
    split_output = FALSE # optional
)
```

- `files`: a vector of file globs representing the set of files to be copied to the initialized storage directory

- `message` optional: a character that gives a contextualizing message for future file retrievers. It is empty by default.

- `split_output` optional: a bool indicating whether the output should be one or two data frames. It is FALSE by default.

    - when FALSE, the output is a single data frame whose rows are the files attempted to add in the given `dvs_add` operation

        - if a given file failed to be added, the value of the outcome column is `error`

    - when TRUE, a list of two data frames is returned: successes and failures

    - rows in successes are successfully added file inputs

    - rows in failures are inputs that returned errors

see more about output [here](https://github.com/jelwing/dvs/wiki/User-Guide-3%3A-dvs_add/_edit#output-2)

# Example

#### Input:

```
dvs_add("data.csv")
```

#### Output: (columns truncated for example)

![1c9d4ed6-5c6d-43e0-a62b-d1b6c899ea83](https://github.com/user-attachments/assets/a8e110d7-3ab9-4855-a3d0-c016daa3979c)

# Updating versioned files
A version of a file in the storage directory can be updated by inputting it to `dvs_add` again. The outcome of a successfully updated file will be copied.

## Example: updated file
#### Input:

```
dvs_add(pk_data_path, message = "updated pk data with new data sent by client") 
```

#### Output:

<img width="960" alt="f60a9685-23ec-4a43-84c7-075aafd216c9" src="https://github.com/user-attachments/assets/c483f368-76f6-4c8d-8d52-fec406242b74">

If an unchanged file is inputted to dvs_add, the file will not be re-copied to the storage directory, and dvs_add will perform no operations; it will not regenerate the file’s corresponding metadata file or modify the .gitignore in its parent directory. In this case, the outcome of the un-updated file will be present.

## Example: unchanged file
#### Input:
```
dvs_add(pk_data_path, message = "re-adding this file to see what happens") 
```
#### Output:

<img width="960" alt="2ddf7ee7-5d82-4bee-bea2-fa14adfb577d" src="https://github.com/user-attachments/assets/1bb9f16b-cbdb-4350-ac05-8b5e86dc57d9">

# Input
Files can be inputted by name or by their metadata file name.
`dvs_add("pk_data.csv")` is equivalent to\
`dvs_add("pk_data.csv.dvs")`, i.e. both add pk_data.csv

Files globs will automatically skip over metadata files and `.gitignore` files even if they fall under scope of the glob. For example, if a `.gitignore` exists in `data/derived`, `dvs_add("data/derived/*")` will not copy the `.gitignore` to the storage directory.

# Output
The output is one data frame if `split_output = TRUE`.

The output is a list of two data frames if `split_output = FALSE`:

- one for successes: files successfully added

- one for failures: files resulting in errors during the given operation and were not added

## One data frame output
Includes rows for each inputted file with columns:

- `relative_path`: relative path to the file with respect to where the operation was called

- `outcome`:

    - `copied`: if the file was successfully added to the storage directory

    - `present`: if the file was already present in the storage directory

    - `error`: if the operation was unsuccessful (see error and error message columns)

- `file_size_bytes`: the current size of the file in bytes

- `blake3_checksum`: the hash of the file via the blake3 algorithm

- `absolute_path`: the absolute path of the file

- `input`: if the outcome was error, the file path or glob input to dvs_add, else NA

- `error`: if the outcome was error, the error type, else NA

- `error message`: if the outcome was error, the error message (if there was one), else NA

### Example

#### Input: 
```
dvs_add(c(pk_data_path, pk_data2_path, "../data"))
```

#### Output: 
<img width="960" alt="89eb9618-d9a2-49ea-bcb7-b421c612b264" src="https://github.com/user-attachments/assets/d57be486-b4ba-44c0-8adc-211ddc0650be">


## Two data frame output
### Successes
`$successes` includes rows for each successfully added file with columns:

- `relative_path`: relative path to the file with respect to where the operation was called

- `outcome`:

    - `copied`: if the file was successfully added to the storage directory

    - `present`: if the file was already present in the storage directory

- `file_size_bytes`: current size of the file in bytes

- `blake3_checksum`: hash of the file via the blake3 algorithm

- `absolute_path`: canonicalized path of the file

### Example
#### Input:
```
split <- dvs_add(c(pk_data_path, "../data"), split_output = TRUE)
split$successes
```

#### Output:

<img width="960" alt="962f8707-6d4d-42fa-a555-68bc6829908c" src="https://github.com/user-attachments/assets/f92989ac-65e3-4fd9-b6c6-64138b2bcfe4">

### Failures
`$failures` includes rows for each failed-to-add file with columns:

- `input`: file path or glob input to `dvs_add`

- `error`: error type, e.g. path is a directory

- `error_message`: output error message if there was one

- `relative_path`: relative path to the file with respect to where the operation was called

- `absolute_path`: canonicalized path of the file

### Example
#### Input:

```
split <- dvs_add(c(pk_data_path, "../data"), split_output = TRUE)
split$failures
```

#### Output:

<img width="706" alt="2423e429-14e3-4d2c-a3d2-eaac7e83c458" src="https://github.com/user-attachments/assets/eee3cbb6-d6e4-429b-af35-bd91abb2f5e3">


# Errors
If an error occurs in executing the command (a function error), `dvs_add` returns an error.

If an error occurs in operating on a specific file (a file error), that error is indicated in the data frame output.

## Function errors
If `dvs_add` returns an error, no operations are performed on any inputs; i.e. no files are copied to the storage directory, no metadata files are generated, and no `.gitignore` files are created/appended.

If any inputted files don’t exist, `dvs_add` will return an error.

## Function error types
`dvs_add` will return an error (not a data frame) in any of the following instances:

- `dvs_add` is run in a directory outside a git repository

- the repository hasn’t been initialized with `dvs_init` i.e. there is no `dvs.yaml` present in the root.

- the initialized storage directory no longer exists

- the file permissions or group in the `dvs.yaml` is invalid (can occur is the yaml is modified manually after configuration).

- any inputted files don’t exist (as mentioned above).

## File errors
If an error occurs adding a specific file input, then the function itself will not return an error, rather, the error will be indicated in the data frame output. 

If an inputted file's add operation results in error, the file will not be copied to the storage directory and its corresponding metadata file will not be created in the file’s parent directory. 

File errors are given depending on the value of the input parameter split_output.

If split_output = FALSE (by default), 

- an error is indicated as present if the outcome column has value error

- the error type is indicated in the error column (for files without errors adding, the error column is NA

- the error message (if there was one) is indicated in the error_message column. If there was no error or no error message, the error_message column is NA.

If split_output = TRUE 

- files incurring errors in the add operation will be in the `$failures` component of the outputted list of data frames

- files successfully added will be in the $successes component of the outputted list of data frames

## File error types
The data frame returned from `dvs_add` could have any of the following error types in the error column for a given file:

- `absolute path not found`

- `relative path not found`

- `path is a directory`

- `file hash not found`

- `file not in git repository`

- `file size not found`

- `file owner not found`

- `metadata file not saved`

- `gitignore entry not saved`

- `linux primary group not set`

- `linux permissions not set`

- `file not copied`