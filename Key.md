# Key
Here you will find information about all functionalities that refers to Keys

## Validation
Checks if given key is valid.

### Tutorial
1. Import module EnigmaCrypt and create it instace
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

## Extract information
Extract crucial information from provided key.

## Tutorial
_soon..._