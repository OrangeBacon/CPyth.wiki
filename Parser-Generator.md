# Basics

* Written in JSON.
* Functions in JavaScript.
* 2 file types:
 * ldef: language definition file, required for a language.
 * ptable: primitive table, optional but normally needed.

# Examples

```javascript
/* language definition  (ldef) */
{
  "type":"lang-def",
  "name":"CPyth",
  "delim": {
    "codeStart":'{',
    "codeEnd":'}',
    "argStart":'[',
    "argEnd":']'
  }
}
```
```javascript
/* primitive (ptable) */
{
  "type":'prim',
  "name":'log',
  "args": "1",
  "func": function(a){
    console.log(a);
  }
}
```
```javascript
/* primitive table (ptable) */
{
  type:'prim-table',
  name:'error',
  content:[
    {
      type:'prim',
      name:'error',
      args: 1,
      func: function(a){
        console.error(a);
      }
    },
    {
      type:'prim',
      name:'warning',
      args: 1,
      func: function(a){
        console.warn(a);
      }
    }
  ]
}
```