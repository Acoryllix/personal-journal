# JSON

[JavaScript Object Notation](https://en.wikipedia.org/wiki/JSON), Commonly wellknown as "JSON" is a 'database' of key and value pairs

I assume that it is relational. Could be wrong

> Figure 1
```js 
{
    "Name": "Akita",
    "Age": 40
}
``` 

From Figure 1, It appears that it is a key-value pair since Akita is stored in a Name key.

Also the standard [data types](https://en.wikipedia.org/wiki/Data_type) are also found in JSON. Things such as ints, strings, arrays, objects and booleons.

Here is an example!

> Figure 2

```js
{
    "Name": "Akita",
    "Age": 38,
    "Sex": "Male",
    "IsEmployed": false,
    "Friends": null
}
```
Interestingly, Null denotes nothingness, Which is different from None in [Python](https://en.wikipedia.org/wiki/Python_(programming_language))

The power of Json comes from abusing the heck out of nesting arrays and objects.

here is an example taken from user.json

> Figure 3

```js
{
    "Name": "Akita",
    "Age": 38,
    "Sex": "Male",
    "IsEmployed": false,
    "Friends": [
        {
            "Name": "Bru",
            "Age": 36,
            "Sex": "Male",
            "IsEmployed": false,
            "Friends": [
                {
                    "Name": "Carina",
                    "Age": 28,
                    "Sex": "Female",
                    "IsEmployed": true
                }
            ]
        },
        {
            "Name": "Nao",
            "Age": 18,
            "Sex": "Female",
            "IsEmployed":false,
            "Friends": [
                {
                        "Name": "Yuu",
                        "Age": 18,
                        "Sex": "Male",
                        "IsEmployed": false
                }
            ]
        }
    ]
}
```



### References

The actual JSON file used for this example is [Here](user.json)
