CEWL is a program used to scrape information off web pages with a set "deepness". Depth, when referring to CEWL, is how many webpages from the starting point it will go. In my case for this assignment, I had depth set to only the page I had provided to the command: <br> 
`cewl -w result.txt -d 0 https://website.com`

rsmangler is a nice tool which "mangles" text to replicate the way the average person creates a password. This could be by combining certain words together or adding common numbers to a provided word. This is used to create plausible passwords to then use in a brute-force attack to guess the target's password. <br>Parameters:

"-h" refers to the help menu <br>
"--output" determines the output file <br>
"--file" determines the input file <br>
"-x" sets an upper limit for a password's length
"-m" sets the lower limit for a password's length

