ID: _rename_  
Preset: Minimum

This protection obfuscate the symbols' name so the decompiled source code can 
neither be compiled nor read.

Parameters
----------

__mode__: 
This parameter define the way ConfuserEx renames symbols. Supported values are:

- _empty_: 
ConfuserEx would rename all symbols to a empty string.  
**Expect many problems when using this mode.**

- _unicode_:
ConfuserEx would rename symbols to Unicode unreadable characters.  
**Reflection may not work in this mode.**

- _ascii_: 
ConfuserEx would rename symbols to readable ASCII characters.  
**Reflection may not work in this mode.**

- _letters_: 
ConfuserEx would rename symbols to English letters. 

- _decodable_: 
ConfuserEx would rename symbols to decodable string. 
The obfuscated name mapping would be saved to output folder in the 
file "symbols.map". 

- _debug_: 
ConfuserEx would add an underscore before the symbols. 
Not intended for production use.

Default is _unicode_.

__renameArgs__: 
This parameter is a boolean value, indicates whether ConfuserEx should remove 
the name of methods' parameters. Default is `true`.

__flatten__: 
This parameter is a boolean value, indicates whether ConfuserEx should flatten 
the types by removing the namespaces. Default is `true`.

__forceRen__: 
This parameter is a boolean value, indicates whether ConfuserEx should rename 
the symbols even if the analyzer shows that it should not be renamed. 
Default is `false`.

__renPublic__: 
This parameter is a boolean value, indicates whether ConfuserEx should rename 
the symbols even if the item is visible outside the assembly. 
Default is `false`.
