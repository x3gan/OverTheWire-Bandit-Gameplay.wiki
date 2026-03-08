# Level 0
- ssh user@host -p [port]

# Level 4 -> 5
- cat * doesn't work bc when it expands the name list it gets stuck on -.
- cat ./* dumps everything so can't clearly separate files.
- head ./*

# Level 5 -> 6
- -size Nc - byte
- \\! -[option] - negates, but you have to escape bc it's a special character.

# Level 6 -> 7
- 2>/dev/null/

# Level 8 -> 9
- sort [file] | uniq -u

# Level 11 -> 12
- N-M

# Level 12 -> 13
- xxd -reverses hexdump
- gunzip -d, bunzip2 -d, tar -xvf

# Level 13 -> 14
- chmod for ssh private key!!

# Level 14 -> 15
- telnet -l [user] [host] [port]

# Level 15 -> 16
- openssl - toolkit/wrapper
- s_client - what to do/act like what
- combine - analyzes the connection

# Level 16 -> 17
- stubborn connection? -ign_eof = 'over'

# Level 18 -> 19
- ssh ... 'ls'

# Level 19 -> 20
- setuid - run command as another user

# Level 20 -> 21
- We have a 'client', we need a 'server'.