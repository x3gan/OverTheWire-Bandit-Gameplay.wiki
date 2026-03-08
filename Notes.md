# Level 0
ssh user@host -p [port]

# Level 4 -> 5
cat * doesn't work bc when it expands the name list it gets stuck on -.
cat ./* dumps everything so can't clearly separate files.
head ./*