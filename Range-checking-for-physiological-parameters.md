# Data validation rules

## Physiological data allowed range
* Possible ranges in alive persons (including uncommon values) are listed as "Allow".
* "Allow with confirmation" lists values that have been seen extremely rarely in the history of clinical medicine. 

**NOTE: ** Values outside the "Allow" range but are still within the "Allow with confirmation" range should be verified with the user with a prompt such as "The value you entered is outside the possible range. Please measure again and verify if this value is correct". If the user confirms that it was measured correctly, then allow them to enter the value. But do not allow them to enter a value that is outside the "Allow with confirmation" range. Our goal is to ensure that the data entered are correct rather than making the ranges too narrow.

For testing software, until the verification/confirmation for extraordinarily rare values is implemented, use the 'Allow with confirmation' range for testing.

### Heart rate/pulse rate
Allow: 30 to 250/minute

Allow with confirmation: 0 to 500/minute

### Temperature
**Celsius:** 

Allow: 30 to 45 

Allow with confirmation: 12 to 48 

**Fahrenheit:**

Allow: 86 to 113

Allow with confirmation: 53 to 118

### Respiratory rate:

Allow: 6 to 30/minute

Allow with confirmation: 0 to 60/minute

### Oxygen saturation:

Allow: 60 to 100

Allow with confirmation: 40 to 100

