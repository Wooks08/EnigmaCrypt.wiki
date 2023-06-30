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

3. After that you're ready to **ENCRYPT**!
Just use instance to encrypt any string.
```python
encryption.encrypt("EnigmaCrypt is awsome!")
```

## Example
```python
import enigmacrypt

encryption = enigmacrypt.Encryption()
encryption.encrypt("Super secret message!")
```

_Keep in mind that EnigmaCrypt encrypt message with uppercas and lowercase (numbers too, but only if they apear in base string) no matter if the letter which it represents in basic string is lowercase or uppercase, but after decryption it will reveal message with appropriate case_