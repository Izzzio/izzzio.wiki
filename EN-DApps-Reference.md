# Description of modules and available objects

## Objects
### logger

Require path: `modules/logger`

logger provides standardized output to the console.

Property: **disable** - true - disable message output; false - enable output

***

**new Logger([prefix])**

Args:
* prefix (string) – Messages prefix

***
**getPrefix()**

**Returns**: Prefix value

***
**log(type, data)**

Args:
* type (string) – Message type
* data (string) – Message

***
**info(data)**

Args:
* data (string) – Info message

***
**init(data)**

Args:
* data (string) – Init message

***
**error(data)**

Args:
* data (string) – Error message

***
**fatal(data)**

Args:
* data (string) – Fatal error message

***
**warning(data)**

Args:
* data (string) – Warning message

***