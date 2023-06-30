# Decryption
Decryption in EnigmaCrypt is no more complex than encryption.

## Tutorial
1. Import module EnigmaCrypt and create it instace
```python
import enigmacrypt

decryption = enigmacrypt.Decryption()
```

***

2. Get encrypted string and key (key is crucial for decryption) and put it into edcrypt function:
```python
decrypted_text = decryption.decrypt(message, key)
```
***

3. Now your secret message is revealed!

## Example
```python
import enigmacrypt

decryption = enigmacrypt.Decryption()

message = "YYlK zZMD"
key = "Q50134782967377Vs09421v7ymFvqBowDniduOHWRaexTbsAGVLkgPpJXCKEjlfhYzIMNUrtSZcQ9516940515"

decrypted_text = decryption.decrypt(message, key)
print(f"SECRET MESSAGE: {decrypted_text}")
```