
like tcp

Shows first eighteen commands that match tcp




like -n 19 tcp

Same, but limits at number




like -all tcp
No limit. Every single command with "tcp" anywhere.

like -more tcp

Shows eighteen, but opens in a pager (less), so you can scroll even if it's short.




like -n 19 -more tcp

19results, but paged.

like -all -more tcp

Everything, and paged.
That's every combo. No more. No less.