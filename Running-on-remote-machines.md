See [Accessing remote machines](Accessing-remote-machines) for details of how to get on the machine. Once you have access, how can you use it to run things.

Note that you should not store data on any of the remote machines long term. If you want the data to be accessible later then make sure you get it off the machine and into more permanent storage. On the linux remote machines everyone has sudo access so they can manage their own installation of programs, so things might break unexpectedly.

# Moving code onto the remotes

Use github. If you want to get code to run onto the machine, push it to github from your local machine and clone it on the remote.

# Moving data onto or off the remotes

This is a little trickier and depends on if you are using a Windows or Linux remote. If it is a Windows remote you will have a GUI and can use your favourite tool of choice,
* Manually upload to sharepoint
* Use dropbox
* Email it to yourself

If you are on a linux machine with just a terminal then the easiest way is to use [spud](https://github.com/reside-ic/spud)

You can use this to pull and push data to sharepoint from R. To authenticate you need to generate an app password
1. Go to [Microsoft security info page](https://account.activedirectory.windowsazure.com/Proofup.aspx)
1. Click to "Add sign-in method"
1. In the method select "App password". Note if this method does not show for you, you need to request access to create it from Chris de la Force
1. Enter a name for it e.g. "pocatello"
1. Copy the password and store it somewhere safe. Preferably a password manager

On your remote linux machine you can now use spud. Start an R session and make a spud connection

```
sp <- spud::sharepoint$new("https://imperiallondon.sharepoint.com")
```

You will be prompted for your username and password. Your username needs to be the username of your MS account not your email address. This shows up in the top right of email client when you click your profile

![image](https://github.com/mrc-ide/hiv-docs/assets/39248272/50d98688-7491-49ed-a1fc-5a49e7a6851c)


Your password is the app password just generated.

You can then

Download files to a specified path e.g.
```
url <- "sites/HIVInferenceGroup-WP/Shared Documents/Data/household surveys/PHIA/datasets/LSO/datasets/203_LePHIA 2016-2017 Adult Interview Dataset (CSV).zip"
dest <- tempfile()
sp$download(url, dest)
```

Get a handle on a folder

```
folder_path <- "Shared Documents/Data/Spectrum files/2022 final restricted/"
folder <- sp$folder("HIVInferenceGroup-WP", path = folder_path, verify = TRUE)
```

You can then list items in the folder

```
# Files and folders
folder$list()
# Only files
folder$files()
# Only folders
folder$folders()
```

You can create new folders
```
folder$create("name/of/folder")
```

Download a file
```
folder$download("relative/path/to/file", progress = TRUE)
```

Upload a file
```
my_local_file <- tempfile()
writeLines(c("Some", "text"), my_local_file)
folder$upload(my_local_file, "save/here", progress = TRUE) 
```

Get a handle on a child folder
```
subfolder <- folder$folder("folder_name", verify = TRUE)
```

Get a handle on parent folder

```
parent <- folder$parent(verify = TRUE)
```

See `?spud::sharepoint_folder` for a list of the functions available. Working with a folder gives most control, but you should be careful if you are removing any files programatically. As it will be fairly easy to just delete the entire sharepoint folder. In the worst case scenario you can go onto the web UI and undo an action if you look at the sharepoint history. 

Instead of working with a sharepoint client you can also just download files directly, see `?spud::sharepoint_download`

```
destination <- tempfile()
spud::sharepoint_download("https://imperiallondon.sharepoint.com", url, destination, progress = TRUE)
```

### Useful notes

* If you are struggling to work out what the path is, or the site name. Go to the folder or file you are using in the app and see what the URL of your browser is at. That should match the arguments you need to use with spud.
* If you accidentally delete something, use the sharepoint history in the web UI to recover it

# Linux command line survival guide

If you are on linux and you want to run some code you will need a small bit of command line. The remote is running a bash shell, some of the commands might be familiar to you if you are coming from mac.

### Navigating the file system

Couple of things to note
* Bash shell has autocomplete, hit tab to autocomplete a command or a path.
* Files starting with `.` are hidden files e.g. `.gitignore`
* Files have permissions associated with them you can see this with `ls -l` you will see a bunch of characters in the first column like `drwxrwxr-x` or `--rw-rw-r--`. The first place shows a directory or not, and then it has 3 groups of 3. Each sequence of 3 characters is indicating if the file has read, write, and execute permissions. The first set of 3 is for the file owner, the second is the group owner, and the 3rd is all other users. This is important to note as if you are trying to run a script, you might need to add execute permission to that file.
* Commands in linux take flags, either short flags `-a` or long `--all`. By convention they have help documentation available with flag `-h` or `--help`
* `.` refers to the current directory
* File paths starting with `/` are absolute paths i.e. they start from the file system root, relative paths will either start `./path/to/file` or just `path/to/file`

Some useful commands
* `ls` list files in a directory
* `cd new/dir` change the directory your in to `new/dir`, `cd ..` to go change your directory to one up, `cd ../..` to go two up etc.
* `cat path/to/file` print a file

### Running R

* `R` - start an R terminal
* `Rscript -e "print(\"thing\")"` - run arbitrary snippet of R code
* `Rscript path/to/file.R` - run an R file