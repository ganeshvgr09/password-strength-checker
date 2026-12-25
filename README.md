
#!/usr/bin/env python3

from getpass import getpass

password = getpass("Enter password: ")

length = len(password) >= 12
uppercase = any(c.isupper() for c in password)
lowercase = any(c.islower() for c in password)
number = any(c.isdigit() for c in password)
special = any(not c.isalnum() and not c.isspace() for c in password)

if length and uppercase and lowercase and number and special:
    print("Strong password")
elif length:
    print("Medium password")
else:
    print("Weak password")
