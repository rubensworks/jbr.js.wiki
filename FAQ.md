# Query execution freezes, and the query engine shows 'Worker 19 died with SIGKILL' in the logs

This usually means that your Docker engine has run out of memory, and is forcefully killing workers.
This can be fixed by increasing the memory of your Docker engine.