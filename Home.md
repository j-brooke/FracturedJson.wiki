# FracturedJson

## About

FracturedJson is a family of utilities that format [JSON data](https://json.org/) in a user-readable but fairly compact way.  Arrays and objects are written on single lines if they're short enough and not too complex; otherwise their contents are presented indented, beginning on lines of their own.

You can try it out with the [browser formatter page](https://j-brooke.github.io/FracturedJson/).  It's also available as a [.NET Core 3.1 library](wiki/.NET-Library), a [Javascript package](https://github.com/j-brooke/FracturedJsonJs), and a [Visual Studio Code extension](https://github.com/j-brooke/FracturedJsonVSC).  There's also a [Python port](https://github.com/masaccio/compact-json) by [masaccio](https://github.com/masaccio).

Here's a sample of output using default settings.  See the [Options page](https://github.com/j-brooke/FracturedJson/wiki/Options) for examples of what you different settings do.

```json
{
    "SimpleArray": [
          2,   3,   5,   7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,  53, 
         59,  61,  67,  71,  73,  79,  83,  89,  97, 101, 103, 107, 109, 113
    ],
    "ObjectColumnsArrayRows": {
        "Katherine": [ "blue"      , "lightblue", "black"        ],
        "Logan"    : [ "yellow"    , "blue"     , "black", "red" ],
        "Erik"     : [ "red"       , "purple"                    ],
        "Jean"     : [ "lightgreen", "yellow"   , "black"        ]
    },
    "ArrayColumnsObjectRows": [
        { "type": "turret"   , "hp": 400, "loc": {"x": 47, "y": -4} , "flags": "S"   },
        { "type": "assassin" , "hp":  80, "loc": {"x": 12, "y": 6}  , "flags": "Q"   },
        { "type": "berserker", "hp": 150, "loc": {"x": 0, "y": 0}                    },
        { "type": "pittrap"  ,            "loc": {"x": 10, "y": -14}, "flags": "S,I" }
    ],
    "ComplexArray": [
        [ 19,  2 ],
        [  3,  8 ],
        [ 14,  0 ],
        [  9,  9 ],
        [  9,  9 ],
        [  0,  3 ],
        [ 10,  1 ],
        [  9,  1 ],
        [  9,  2 ],
        [  6, 13 ],
        [ 18,  5 ],
        [  4, 11 ],
        [ 12,  2 ]
    ]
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

FracturedJson tries to format data like a person would.  Containers are kept to a single line as long as they're not too complex, and not too long.  If several successive inline arrays or objects are similar enough, they will be formatted as a table.

```json
{
    "AttackPlans": [
        {
            "TeamId": 1,
            "Spawns": [
                { "Time": 0, "UnitType": "Grunt", "SpawnPointIndex": 0 },
                { "Time": 0, "UnitType": "Grunt", "SpawnPointIndex": 0 },
                { "Time": 0, "UnitType": "Grunt", "SpawnPointIndex": 0 }
            ]
        }
    ],
    "DefensePlans": [
        {
            "TeamId": 2,
            "Placements": [
                { "UnitType": "Archer"   , "Position": [41, 7] },
                { "UnitType": "Pikeman"  , "Position": [40, 7] },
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

## Discussions

If you have any questions, comments, requests, advise, or whatever, feel free to check out the [discussions](https://github.com/j-brooke/FracturedJson/discussions) area.