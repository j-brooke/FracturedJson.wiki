# FracturedJson

## About

FracturedJson is utility that formats [JSON data](https://json.org/) in a user-readable but fairly compact way.  Arrays and objects are written on single lines if they're short enough and not too complex; otherwise their contents are presented indented, beginning on lines of their own.

You can try it out with the [browser formatter page](https://j-brooke.github.io/FracturedJson/).  It's also available as a [.NET Core 3.1 library](wiki/.NET-Library), a [Javascript package](https://github.com/j-brooke/FracturedJsonJs), a [.NET Core 3.1 commandline app](wiki/.NET-Commandline-App), and a [Visual Studio Code extension](https://github.com/j-brooke/FracturedJsonVSC).

Here's a brief, highly contrived example of the output: 

```json
{
    "SimpleItem": 77,
    "ShortArray": ["blue", "blue", "orange", "gray"],
    "LongArray": [
        2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 
        79, 83, 89, 97, 101, 103, 107, 109, 113, 127, 131, 137, 139, 149, 151, 157, 
        163, 167, 173, 179, 181, 191, 193, 197, 199, 211, 223, 227, 229, 233, 239, 241, 
        251, 257, 263, 269, 271, 277, 281, 283, 293
    ],
    "ComplexObject": {
        "Subthing1": {"X": 55, "Y": 19, "Z": -4},
        "Subthing2": { "Q": null, "W": [-2, -1, 0, 1] },
        "Distraction": [[], null, null]
    }
}
```


## Motivation

Most JSON libraries give you a choice between two formatting options.  Minified JSON is very efficient, but difficult for a person to read.

```json
{"AttackPlans":[{"TeamId":1,"Spawns":[{"Time":0.0,"UnitType":"Grunt","SpawnPointIndex":0},{"Time":0.0,"UnitType":"Grunt","SpawnPointIndex":0},{"Time":0.0,"UnitType":"Grunt","SpawnPointIndex":0}]}],"DefensePlans":[{"TeamId":2,"Placements":[{"UnitType":"Archer","Position":[41,7]},{"UnitType":"Pikeman","Position":[40,7]},{"UnitType":"Barricade","Position":[39,7]}]}]}
```

Most beautified/indented JSON, on the other hand, is too spread out, often making it difficult to read as well.

```json
{
    "AttackPlans": [
        {
            "TeamId": 1,
            "Spawns": [
                {
                    "Time": 0,
                    "UnitType": "Grunt",
                    "SpawnPointIndex": 0
                },
                {
                    "Time": 0,
                    "UnitType": "Grunt",
                    "SpawnPointIndex": 0
                },
                {
                    "Time": 0,
                    "UnitType": "Grunt",
                    "SpawnPointIndex": 0
                }
            ]
        }
    ],
    "DefensePlans": [
        {
            "TeamId": 2,
            "Placements": [
                {
                    "UnitType": "Archer",
                    "Position": [
                        41,
                        7
                    ]
                },
                {
                    "UnitType": "Pikeman",
                    "Position": [
                        40,
                        7
                    ]
                },
                {
                    "UnitType": "Barricade",
                    "Position": [
                        39,
                        7
                    ]
                }
            ]
        }
    ]
}
```

FracturedJson tries to format data like a person would.  Containers are kept to a single line as long as they're not too complex, and not too long.

```json
{
    "AttackPlans": [
        {
            "TeamId": 1,
            "Spawns": [
                {"Time": 0.0, "UnitType": "Grunt", "SpawnPointIndex": 0},
                {"Time": 0.0, "UnitType": "Grunt", "SpawnPointIndex": 0},
                {"Time": 0.0, "UnitType": "Grunt", "SpawnPointIndex": 0}
            ]
        }
    ],
    "DefensePlans": [
        {
            "TeamId": 2,
            "Placements": [
                { "UnitType": "Archer", "Position": [41, 7] },
                { "UnitType": "Pikeman", "Position": [40, 7] },
                { "UnitType": "Barricade", "Position": [39, 7] }
            ]
        }
    ]
}
```

## How It Works

Simple elements (strings, numbers, true, false, null) are formatted just like you'd expect.  Containers (arrays and objects) are formatted according to these rules:

* Arrays or objects will be written on a single line, if their contents aren't too complex and the resulting line wouldn't be too long.
* Arrays can be written on multiple lines, with multiple items per line, as long as those items aren't too complex.
* Otherwise, each object property or array item is written beginning on its own line, indented one step deeper than its parent.

"Complexity" here means the degree of nesting inside.  Simple elements, and empty arrays and objects, have a complexity of zero.  Containers have a complexity of 1 more than the highest complexity of the items they contain.  So for instance, an array containing nothing but numbers, no matter how long, has a complexity of 1.  An array containing arrays of numbers has a complexity of 2.

Various settings control how much complexity is allowed in each case, and how long the lines are allowed to be.