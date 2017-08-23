To allow for a better readability, please follow the naming conventions:

### Variable naming
* PascalCase for public member variables `public string MyName = "Paul"`
* _leadingUnderscore for private member variables `private string _myName = "Paul"`
* camelCase for local variables `string myName = "Paul"`

### Routine naming convention
* Verbs or verb phrases 
* Pascal case: `RemoveAll()`, `GetCharArray()`, `Invoke()`

### Commenting for Routines

        /// <summary>
        /// Advances the gametime for x Seconds
        /// </summary>
        /// <param name="secondsToAdd">Amound of seconds to progress</param>
        /// <returns>Gametime after function call</returns>