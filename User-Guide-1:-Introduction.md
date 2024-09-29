# Use

dvs (data versioning system) is a file linker that allows teams to version files under Git without directly tracking them. 

This R package allows teams to collaborate without uploading large or sensitive files under Git.

# How it works

Instead of uploading data files to Git, a user can employ dvs, which copies the files to a shared storage directory and generates metadata files. The user can upload these metadata files to Git to make the versioned files accessible to collaborators.
dvs will generate a .gitignore in the immediate directory of each versioned file excluding the versioned file and including its corresponding metadata file.

When collaborators pull from Git, they can employ dvs to parse the metadata files to locate each corresponding data file copy in the storage directory and copy them back to the project directory.

A dvs.yaml file is generated upon initialization in the project directory from which dvs parses the storage directory.

A .dvs metadata file is generated for each versioned file in its given directory.
A versioned file's metadata file contains a hash of the versioned file's contents via the blake3 algorithm.
This hash is used to both track the most current version of the file and create the path for a versioned file's stored copy in the storage directory.

# High-level workflow

For a user who makes files accessible:

[Initialize](https://a2-ai.atlassian.net/wiki/spaces/~7120200c5b1616079b4f65aa345ed4fb5fe884/pages/394592260) to set the storage directory

[Add](https://a2-ai.atlassian.net/wiki/spaces/~7120200c5b1616079b4f65aa345ed4fb5fe884/pages/394821643) files to the storage directory

Push to Git



For a user who accesses files:

Pull from Git

[Status](https://a2-ai.atlassian.net/wiki/spaces/~7120200c5b1616079b4f65aa345ed4fb5fe884/pages/396099590) a report of versioned files

[Get ](https://a2-ai.atlassian.net/wiki/spaces/~7120200c5b1616079b4f65aa345ed4fb5fe884/pages/396001286)files from the storage directory

Example workflow

Suppose Alice and Bob are working on a project together. They have both installed dvs to manage their data. 

Alice creates a project directory and assembles data.csv.

Alice initializes dvs in her project repo with dvs_init, which creates the storage directory and dvs.yaml at the root of her project directory to store the path of the storage directory.

Alice adds data.csv to to the storage directory with dvs_add. This generates a .dvs metadata file that will help dvs_get to retrieve data.csv from the storage directory later.

Alice uploads the .dvs and .yaml files to Github. dvs automatically generates a .gitignore in the parent directory of data.csv to exclude data.csv and include data.csv.dvs.

Bob would like to version these files, so he pulls from Github.

Bob runs dvs_status to see what files Alice has versioned; in this case, data.csv is returned.

Bob has access to the storage directory Alice initialized, so he retrieves data.csv with dvs_get.

# Demo

Step through a demo in this [git repo](https://github.com/jelwing/dvs_demo)