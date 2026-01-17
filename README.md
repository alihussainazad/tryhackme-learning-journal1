# tryhackme-learning-journal1
My journey and notes while learning cybersecurity through TryHackMe.
"gobuster -u http://fakebank.thm -w wordlist.txt dir"

Specialized Search Engines:
-Shodan -Censys -VirusTotal -Haveibeenpwned

Linux Basic Commands:
-ls	    listing
-cd   	change directory
-cat	  concatenate,To Know Content Of File (/folder$ cat password.txt)
-pwd	  print working directory
-find   Find The Required File (find -name passwords.txt)
-grep   To find Specific Value in The File (grep "alihussain" password.txt)
-mkdir  Create Directory
-rm     Delte file/forlder
-cp     Copy files
-mv     Move files
-touch  Create empty

Shell Operators:
-&      execute commands in the background
-&&     It can execute multiple commands In Background
->      Output redirector ($ echo hey > welcome)($ cat welcome)
->>     Multiple Output Redirects ($ echo hello >> welcome)($ cat welcome)
-;      Run multiple commands sequentially (next runs even if first fails)
-||     Run next command only if first fails
-|      Pipe output of one command into another
-<      Input redirection
-2>     Redirect error output
-2>>    Append error output
-&>     Redirect both output and errors
-()     Run commands in a subshell
