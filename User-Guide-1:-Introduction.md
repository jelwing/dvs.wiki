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

## For a user who makes files accessible:

1. [Initialize](https://github.com/jelwing/dvs/wiki/User-Guide-2:-dvs_init) to set the storage directory

2. [Add](https://github.com/jelwing/dvs/wiki/User-Guide-3:-dvs_add) files to the storage directory

3. Push to Git



## For a user who accesses files:

1. Pull from Git

2. [Status](https://github.com/jelwing/dvs/wiki/User-Guide-4:-dvs_status) a report of versioned files

3. [Get](https://github.com/jelwing/dvs/wiki/User-Guide-5:-dvs_get) files from the storage directory

# Example workflow

Suppose Alice and Bob are working on a project together. They have both installed dvs to manage their data. 


- Alice creates a project directory and assembles `data.csv`.

<img width="225" alt="userguide1" src="https://github.com/user-attachments/assets/a545bffe-2934-4ac0-bd97-4baa228df867">

- Alice initializes dvs in her project repo with `dvs_init`, which creates the storage directory and `dvs.yaml` at the root of her project directory to store the path of the storage directory.

<img width="435" alt="userguide2" src="https://github.com/user-attachments/assets/47dc0a13-3eaa-4197-9308-c406b6f441f9">

- Alice adds `data.csv` to to the storage directory with `dvs_add`. This generates a `.dvs` metadata file that will help `dvs_get` to retrieve `data.csv` from the storage directory later.

<img width="436" alt="userguide" src="https://github.com/user-attachments/assets/c35fcd7d-c257-4f1b-a3af-9fc3de1f786f">

- Alice uploads the `.dvs` and `.yaml` files to Github. dvs automatically generates a `.gitignore` in the parent directory of `data.csv` to exclude `data.csv` and include `data.csv.dvs.`

<img width="652" alt="userguide3" src="https://github.com/user-attachments/assets/be540adf-f7e7-4ee5-9e41-f4cb9f9e6a08">

- Bob would like to version these files, so he pulls from Github.

<img width="923" alt="userguide4" src="https://github.com/user-attachments/assets/c7927ea3-6016-4730-a281-29961425fcac">

Bob runs `dvs_status` to see what files Alice has versioned; in this case, `data.csv` is returned.

Bob has access to the storage directory Alice initialized, so he retrieves `data.csv` with dvs_get.

<img width="960" alt="8a90ab94-91ce-4e46-a1a2-64169b5434bd" src="https://github.com/user-attachments/assets/23525cfd-9fdd-4a61-b2ad-725d1df20de0">

# Demo

Step through a demo in this [git repo](https://github.com/jelwing/dvs_demo)