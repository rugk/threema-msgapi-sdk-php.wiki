This are some commands how to compare the changes between different parts of this SDK/repository.

## Between the official and community version

Show statistic:
```shell
git diff official..master --name-only | grep -v '^doc' | xargs git diff --stat --color  official..master
```

Create patch file:
```shell
git diff official..master --name-only | grep -v '^doc' | xargs git diff official..master -- > diff.patch
```

What it does:
* `git diff official..master --name-only` gets all different files of the official branch and the master (community) branch
* `grep -v '^doc'` exclude the directory `doc` as it is just
* `xargs git diff --stat --color  official..master` displays a statistic of the differences (OR)
* `xargs git diff official..master -- > diff.patch` saves the differences into the patch file `diff.patch`

## Between a downloaded version and a a repo version
[ToDo]

In case you get "empty files" which are changed, this may be due to different line endings. You can fix it like this.

Fast mode:
```shell
find threema-msgapi-sdk-php -not -path '*/\.*' -type f -not -name '*.jpg' -print0 | xargs -0 -n 2 -P 4 dos2unix -k
```

Slow mode:
```shell
find threema-msgapi-sdk-php -not -path '*/\.*' -type f -not -name '*.jpg' -exec dos2unix -k {} \;
```

What it does:
* `find threema-msgapi-sdk-php` looks in the directory `threema-msgapi-sdk-php`. You may use `.` instead if you are already in the directory of the repo.
* `-not -path '*/\.*'` excludes hidden files starting with a dot (`.`) like `.git`
* `-type f` says it should find files
* `-not -name '*.jpg'` excludes jpg files (one test file is in this repo), which may break if they are modified
* `-print0` passes the output to the next command
* `xargs -0 -n 5 -P 4` executes the following command in a speed-optimized mode (4 processors used for 5 files each). Alternatively `-exec` is used in the second mode to process all files at once.
* `dos2unix` converts the `CRLF` line endings to Unix ones (`LF`)
* `-k` makes sure the modification date is not changed (just a cosmetic thing)


## Thanks
Thanks to these people/sources:
* [Exclude a directory from git diff](https://stackoverflow.com/questions/4380945/exclude-a-directory-from-git-diff#4381121)
* [Creating a patch file from a diff of 2 folders](https://stackoverflow.com/questions/2460558/creating-a-patch-file-from-a-diff-of-2-folders)
* [How can I run dos2unix on an entire directory?](https://stackoverflow.com/questions/11929461/how-can-i-run-dos2unix-on-an-entire-directory#answer-22521008)