# Enrycption
Enryption in EnigmaCrypt package is really easy (for user, not for dev... unfortunetly).

## Tutorial
1. To encrypt string you first need to import package:
```python
import enigmacrypt
```

***

2. Next, create an instance of Encryption class:
```python
encryption = enigmacrypt.Encryption()
```

***

3. use instance to encrypt the string. Encrypt method returns list of two items (encrypted_text and key).
```python
encrypted_text, key = encryption.encrypt("EnigmaCrypt is awsome!")
print(f"Encrypted text: {encrypted_text}")
print(f"Key: {key}")
```

## Example
```python
import enigmacrypt

encryption = enigmacrypt.Encryption()
encrypted_text, key = encryption.encrypt("Super secret message!")

print(f"Encrypted text: {encrypted_text}")
print(f"Key: {key}")
```

_Keep in mind that EnigmaCrypt encrypt message with uppercas and lowercase (numbers too, but only if they apear in base string) no matter if the letter which it represents in basic string is lowercase or uppercase, but after decryption it will reveal message with appropriate case_