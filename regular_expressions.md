https://dzone.com/articles/35-examples-of-regex-patterns-using-sed-and-awk-in


https://likegeeks.com/regex-tutorial-linux/

https://www.princeton.edu/~mlovett/reference/Regular-Expressions.pdf

https://likegeeks.com/regex-tutorial-linux/
*********************************************************************************

#!/bin.bash

if [[ $# -lt 2 ]]; then
    echo "Usage: $0 PATTERN STRINGS..."
    exit 1
fi
regex=$1
shift
echo "regex: $regex"
echo

while [[ $1 ]]
do
    if [[ $1 =~ $regex ]]; then
        echo "$1 matches"
        i=1
        n=${#BASH_REMATCH[*]}
        while [[ $i -lt $n ]]
        do
            echo "  capture[$i]: ${BASH_REMATCH[$i]}"
            let i++
        done
    else
        echo "$1 does not match"
    fi
    shift
done