Filters allow for 5 different ways of finding matches. 

- `Literal` 
- `Upper Lower`
- `RegEx`
- `All`

Any message sent to a filter will not contain `§`, AdvancedChat processes these beforehand. 

## Literal

Literal text search is the most basic of all of them. It will only find the match if the find string is found somewhere *exactly* in the message. 

### Example

FindString: `Hello`

Message: `Hello hello heLLO!`

Result: `Hello`

## Upper Lower

Upper lower text search works exactly as literal text search, but it doesn't matter what case the text is in.

### Example

FindString: `Hello`

Message: `Hello hello heLLO!`

Result: `Hello`, `hello`, `heLLO`

## RegEx

RegEx text search is the most complex find type. It uses regular expressions to find specific matches. Most RegEx operators are supported by AdvancedChat. A great resource to test RegEx is [regex101](https://regex101.com)

### Example

FindString: `^(?i)hello` (grabs case insensitive hello at the beginning of the message)

Message: `Hello hello heLLO!`

Result: `Hello`
