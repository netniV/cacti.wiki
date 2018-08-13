# Info
This page is all about the hooks that I utilise within my `git` development cycle.  At the moment, one important hook is used and copied to each of my cloned repositories to help reduce the possibility of committing bad code.  Whilst it does not prevent runtime errors due to bad or missing values, it does prevent catastrophic failures due to syntax problems.

In order to utilise this script, you will need the `node-acorn` package installed that provides the `acorn` command used by the JavaScript checker.

<hr>

# pre-commit

```bash
#!/bin/bash
#
# This hook script is based on the example hook script supplied as 
# part of the GIT package and is used to verify what is about to be 
# committed. Called by "git commit" with no arguments.  The hook 
# should exit with non-zero status after issuing an appropriate 
# message if it wants to stop the commit.
#
# To enable this hook, place into a file ".git/hooks/pre-commit".

if git rev-parse --verify HEAD >/dev/null 2>&1
then
        against=HEAD
else
        # Initial commit: diff against an empty tree object
        against=4b825dc642cb6eb9a060e54bf8d69288fbee4904
fi

# If you want to allow non-ASCII filenames set this variable to true.
allownonascii=$(git config --bool hooks.allownonascii)

# Redirect output to stderr.
exec 1>&2

# Cross platform projects tend to avoid non-ASCII filenames; prevent
# them from being added to the repository. We exploit the fact that the
# printable range starts at the space character and ends with tilde.
if [ "$allownonascii" != "true" ] &&
        # Note that the use of brackets around a tr range is ok here, (it's
        # even required, for portability to Solaris 10's /usr/bin/tr), since
        # the square bracket bytes happen to fall in the designated range.
        test $(git diff --cached --name-only --diff-filter=A -z $against |
          LC_ALL=C tr -d '[ -~]\0' | wc -c) != 0
then
        cat <<\EOF
Error: Attempt to add a non-ASCII file name.

This can cause problems if you want to work with people on other platforms.

To be portable it is advisable to rename the file.

If you know what you are doing you can disable this check using:

  git config hooks.allownonascii true
EOF
        exit 1
fi

# If there are whitespace errors, print the offending file names and fail.
git diff-index --check --cached $against --
whitespace=$?
if [[ $whitespace != 0 ]]; then
        echo ""
        echo "ERROR: Extra characters were found in one or more files, please edit and correct"
        exit $whitespace;
fi

# The following uses the git-status summary output to work out 
# which files are being committed to the repository.  These 
# may be different to the status at the command prompt if the
# -a option was used during the git commit command.
#
# For example, status before:
#     git status -s
#      M include/layout.js
#      M index.php
#      D tree.php
#     ?? cli/version-test.sh
#
# status during automatic commit:
#     git commit -a
#     M  include/layout.js
#     M  index.php
#     D  tree.php
#     ?? cli/version-test.sh
#
# If a file is renamed, then git status will report
# this by supplying both the original and the new
# filename on the same line separated by ->
#
# M   include/layout.js -> include/code.js
#
# This script will automatically chose the right
# hand name as the file to be verified.
#
# Currently only PHP and JavaScript files with the
# .php and .js extensions will be checked.
#
echo "Checking for compile issues..."
echo ""
errored=0
while IFS= read -r line; do
        status=${line:0:1}
        file=${line:3}
        index=`expr index "$file" " -> "`
        if [[ $index -gt 0 ]]; then
                # echo "Index: $index\n";
                file=${file:$index+3}
        fi

        basefile=$(basename -- "$file")
        extension="${basefile##*.}"

        # echo Line: "$line"
        if [[ $status != ' ' && $status != '?' ]]; then
                if [[ -f $file ]]; then
                        if [[ $extension == "php" ]]; then
                                php -l "$file" | grep -iv "no syntax errors detected"
                                if [[ $? -eq 0 ]]; then
                                        echo ""
                                        errored=1
                                fi
                        elif [[ $extension == "js" ]]; then
                                acorn --silent "$file"
                                if [[ $? -ne 0 ]]; then
                                        echo "Errors parsing $file";
                                        echo ""
                                        errored=1
                                fi
                        fi
                fi
        fi
done < <(git status -s)
exit $errored;
```