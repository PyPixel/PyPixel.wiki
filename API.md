the api class is used to instantiate a class that hold you api key.

`class api():`

    `def __init__(self, key):`

        `self.key = key`

how do you use this?

`temp = api("your key here")`
This creates an api class that had your key saved to it, from here you can call other API functions without having to pass in a key every time.