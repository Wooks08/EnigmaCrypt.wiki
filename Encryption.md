# Enrycption
Encryption in the EnigmaCrypt package is really easy (for a user, not for a dev... unfortunately).

## String Encryption
### Tutorial
1. To encrypt string you first need to import the package:
```python
import enigmacrypt
```

***

2. Next, create an instance of the Encryption class:
```python
encryption = enigmacrypt.Encryption()
```

***

3. Use instance to encrypt the string. Into the encrypt_string method put the string that you want to encrypt. Encrypt string method returns the list of two items (encrypted_text and key).
```python
encrypted_text, key = encryption.encrypt_string("EnigmaCrypt is awsome!")
```

### Example
```python
import enigmacrypt

encryption = enigmacrypt.Encryption()
encrypted_text, key = encryption.encrypt("Super secret message!")

print(f"Encrypted text: {encrypted_text}")
print(f"Key: {key}")
```

_Keep in mind that EnigmaCrypt encrypt the message with uppercase and lowercase (numbers too, but only if they appear in the base string) no matter if the letter it represents in the base string is lowercase or uppercase, but after decryption, it will reveal the message with appropriate case_

## File Encryption
### Tutorial
1. To encrypt the file you first need to import the package:
```python
import enigmacrypt
```

***

2. Next, create an instance of the Encryption class:
```python
encryption = enigmacrypt.Encryption()
```

***

3. Use an instance to encrypt the file. Into the encrypt_file method put file_path (can be absolute or relevant). Encrypt file method returns the encryption key and will change the text in the original file to encrypted text.
```python
key = encryption.encrypt_file('important_login_data.txt')
```

### Example
```python
from enigmacrypt import Encryption

encryption = Encryption()

key = encryption.encrypt_file('test.txt')
print(f"Key: {key}")
```