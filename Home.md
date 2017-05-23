# Welcome to the Javascript-semicolon-third-rule- wiki!

This project contains the second rule of semicolons in Javascript. The other ones are found here:

* [First rule](https://github.com/Incrementis/Javascript-semicolon-first-rule-)
* [Second rule](https://github.com/Incrementis/Javascript-semicolon-second-rule-)

Javascript inserts in some circumstances internally semicolons, but according to third rule:

1. No automatically insertion of semicolons as seperators in the head of a _**for**_ loop 

For example:
```javascript
//Parse error
for(var i = 0 i < 2 i++)
{
    /*Do something*/
}
```
There is an issue here which is the lack of knowledge from my side, why exactly the seperation in a for loop is made with semicolons! If you at any rate know some explanation or better a valid source, please post it under the section [**Issues**](https://github.com/Incrementis/Javascript-semicolon-third-rule-/issues/1) in this github project!Thank you very much!



STILL IN WORK!