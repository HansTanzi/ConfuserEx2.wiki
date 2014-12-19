Since v0.4, ConfuserEx supports declarative obfuscation. You can use 
[System.Reflection.ObfuscationAttribute](http://msdn.microsoft.com/en-us/library/system.reflection.obfuscationattribute.aspx) 
to instruct ConfuserEx how to protect your application.

Item Hierarchy
--------------
Internally, ConfuserEx will construct a hierarchy tree for different items in 
order to determine how the attributes will be applied.

```
Module
  |
  ----- Namespace
           |
           ----- Type
                  |
                  |----- Nested Types
                  |         |
                  |         - ....
                  |------ Methods
                  |------ Fields
                  |------ Properties
                  |------ Events
```
This hierarchy will affect ApplyToMembers property.

Usage
-----
The following code snippet demostrates all syntax of declarative obfuscation ConfuserEx currently supports:

```C#
[assembly: Obfuscation(Exclude = false, Feature = "generate debug symbol: true")]
[assembly: Obfuscation(Exclude = false, Feature = "random seed: Hello!")]
[assembly: Obfuscation(Exclude = false, Feature = "strong name key:C:\key.pfx")]
[assembly: Obfuscation(Exclude = false, Feature = "strong name key password:hunter2")]

[assembly: Obfuscation(Exclude = false, Feature = "packer:compressor(key=dynamic)")]
[assembly: Obfuscation(Exclude = false, Feature = "preset(minimum);+ctrl flow;-anti debug;+rename(mode=letters,flatten=false);")]

[assembly: Obfuscation(Exclude = false, Feature = "namespace 'Test':-rename")]
[assembly: Obfuscation(Exclude = false, Feature = "namespace 'LibraryA.Test' in module 'LibraryA.dll':+rename")]
[assembly: Obfuscation(Exclude = false, Feature = "external module:LibraryB.dll")]
namespace Test {

    [Obfuscation(Exclude = false, Feature = "constants")]
    class Program {
    
        public static void Main() {
            Console.WriteLine("Hi");
        }
    }
}
```