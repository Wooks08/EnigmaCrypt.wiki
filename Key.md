# Key
Here you will find information about all functionalities that refers to Keys

## Validation
Checks if given key is valid.

### Tutorial
1. Import module EnigmaCrypt and create an instace of Key class
```python
import enigmacrypt

keyholder = enigmacrypt.Key()
```

2. Get key that you want to validate and put it into validate function
```python
valid = keyholder.validate(key)
```

3. Your validation is completed!

### Exaple
```python
import enigmacrypt

keyholder = enigmacrypt.Key()

valid = keyholder.validate("t25169380473241B71181Mo662GuKhNazFAJMCpZqPyfRnctesQLvUDdSoWkrbxYVIHTigBXOmljEw3814145035")

print(valid)
```
**Output**
```bash
True
```

***

## Extract information
Extract crucial information from provided key.

## Tutorial
1. Import EnigmaCrypt module and create an instace of Key class
```python
import enigmacrypt

keyholder = enigmacrypt.Key()
```

2. Get key and pass it to the get_info function
```python
info = keyholder.key_info(key)
```

3. This function will return list of values such as: digits and alphabet order, and when the message was inverted. For further information look at the example below.

### Example
```python
import enigmacrypt

keyholder = enigmacrypt.Key()

KEY = "t25169380473241b71181Mo662GuKhNazFAJMCpZqPyfRnctesQLvUDdSoWkrbxYVIHTigBXOmljEw3814145035"
digits_order, alphabet_order, inversion_before_encrypting, inversion_after_encrypting = keyholder.key_info(KEY)

print(f"Digits: {digits_order} \nAlphabet: {alphabet_order} \nInversion before encrypting: {inversion_before_encrypting} \nInversion after encrypting: {inversion_after_encrypting}")
```

**Output**
```bash
Digits: 7408396152
Alphabet: wEjlmOXBgiTHIVYxbrkWoSdDUvLQsetcnRfyPqZpCMJAFzaNhKuG
Inversion before encrypting: True
Inversion after encrypting: False
```