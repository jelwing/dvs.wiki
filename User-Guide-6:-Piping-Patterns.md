Here are just a few examples of dplyr style piping patterns with dvs functions, notably with [dvs_status ](https://a2-ai.atlassian.net/wiki/spaces/~7120200c5b1616079b4f65aa345ed4fb5fe884/pages/396099590)and [dvs_get](https://a2-ai.atlassian.net/wiki/spaces/~7120200c5b1616079b4f65aa345ed4fb5fe884/pages/396001286)

Get all versioned files
Here is a very general piping pattern:

dvs_status() (run without any arguments) returns a data frame of every versioned file

pull(relative_path) gets a list of all these files

dvs_get() attempts to retrieve all these files (regardless of status; e.g.absent, etc)



dvs_status() %>% 
  pull(relative_path) %>%
  dvs_get() 
 

Get specific files
Here is a more specific-case piping pattern to get all files in a given directory and/or with a given status.

dvs_status(file.path(derDir, "*")) returns a data frame of every versioned file within the derived data directory

filter(status == "absent" | status == "unsynced") filters for files that that aren’t present in the derived data directory and the files that exist in the directory but aren’t the most recent versions. This means that files that are have status current or error are filtered out (use caution: this pattern may easily overlook errors)

pull(relative_path)gets a list of all these files

dvs_get() attempts to retrieve all these files 



derDir <- "../data/derived"
dvs_status(file.path(derDir, "*")) %>% 
  filter(status == "absent" | status == "unsynced") %>% 
  pull(relative_path) %>% 
  dvs_get() 
 

Here is a piping pattern to get all files that aren’t current - this pattern doesn’t obscure files with error status like the previous pattern.

dvs_status() (run without any arguments) returns a data frame of every versioned file

filter(status != "current") filters the data frame for files with status absent, unsynced, or error

pull(relative_path) gets a list of all these files

dvs_get() attempts to retrieve all these files (regardless of status; e.g.absent, etc)

 



dvs_status() %>% 
  filter(status != "current") %>% 
  pull(relative_path) %>% 
  dvs_get() 
 

Update your project directory’s versioned files
Suppose you know that your work is behind the versions in the storage directory. Here is a piping pattern that re-writes unsynced files in your project directory to the most recent versions.

The outcome of every row should all be copied.



dvs_status() %>%
  filter(status != "unsynced") %>%
  pull(relative_path) %>%
  dvs_get()
 

Update the storage directory’s versioned files
Suppose you know that your work is ahead of the versions in the storage directory. Here is a piping pattern that updates the storage directory your file versions.

Notice this that pattern employs [dvs_add](https://a2-ai.atlassian.net/wiki/spaces/~7120200c5b1616079b4f65aa345ed4fb5fe884/pages/394821643) as an update function. The outcome of every row should be copied.



dvs_status() %>%
  filter(status != "unsynced") %>%
  pull(relative_path) %>%
  dvs_add()