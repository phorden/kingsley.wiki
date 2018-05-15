## JSON Example Response

```json
{
    "success": true,
    "data": {
        "userId": "1773463565",
        "recipes": [
            {
                "uid": "88725645",
                "title": "Eggs Benedict",
                "description": "Some kind of French egg dish thingy.",
                "tags": [
                    "eggs",
                    "breakfast",
                    "low-calorie"
                ],
                "ingredients": [
                    {
                        "type": "egg",
                        "amount": 2,
                        "measurement": null
                    },
                    {
                        "type": "milk",
                        "amount": 0.25,
                        "measurement": "cup"
                    }
                ],
                "steps": [
                    {
                        "title": "Step 1",
                        "description": "throw the eggs in the trash."
                    },
                    {
                        "title": "Step 2",
                        "description": "Order Takeout"
                    }   
                ],
                "notes": [
                    {
                        "timestamp": 72764355355,
                        "title": "Bleh",
                        "description": "It's gross"

                    }
                ],
                "variations": []
            },
            {
                "uid": "88725882",
                "title": "French Bread",
                "description": "A doughy white bread of deliciousness.",
                "tags": [
                    "bread",
                    "side",
                    "guilty-pleasure",
                    "French"
                ],
                "ingredients": [
                    {
                        "type": "flour",
                        "amount": 2,
                        "measurement": "cup"
                    },
                    {
                        "type": "milk",
                        "amount": 0.75,
                        "measurement": "cup"
                    }
                ],
                "steps": [
                    {
                        "title": "Step 1",
                        "description": "mix flour and milk in large bowl."
                    },
                    {
                        "title": "Step 2",
                        "description": "Bake at 400 degrees F. for 35 mins."
                    }   
                ],
                "notes": [
                    {
                        "timestamp": 7745635235526,
                        "title": "Extra Crispy",
                        "description": "mmm"

                    }
                ],
                "variations": [
                    {
                        "timestamp": 17767456366,
                        "title": "Herb Crusted",
                        "description": "Crunchy & Delicious",
                        "ingredients": [
                            {
                                "type": "thyme",
                                "amount": 2,
                                "measurement": "tbsp"
                            }
                        ],
                        "steps": [
                            {
                                "title": "Step 1",
                                "description": "Add thyme and nead into dough. Work Thoroughly."
                            }
                        ]
                    }
                ]
            }
        ]   
    },
    "error": null
}
```

## API SPEC:

| Section | Key | Description |
| ------- | --- | ----------- |
| N/A | success | if the call was successful, if false, it will output a string to the "error" key. |
| N/A | userId | globally unique user ID. Probably will be send via something like Auth0 JWT instead of in this response |
| recipes | uid | globally unique recipe ID. used to track changes in the BE. |
| recipes | title | Name of the recipe. |
| recipes | description | description on what the recipe is. |
| recipes.tags | N/A | Array of tags for filtering and searching results. Not creatable by user with v1 |
| recipes.ingredients | type | name of ingredient. |
| recipes.ingredients | amount | amount of the ingredient to use. Type is number, not int. |
| recipes.ingredients | measurement | type of measurement. Can be (pinch, tsp, tbsp, cup, pint, quart, gallon) |
| recipes.steps | title | Title of step. Usually consistent with (step 1, step 2, etc) |
| recipes.steps | description | instructions for the step. |
| recipes.notes | timestamp | epoch time. Used for tracking when a note was created. |
| recipes.notes | title | title of the note (optional if there is a description). |
| recipes.notes | description | longer description if needed. (optional if title is present) |
| recipes.variations | timestamp | epoch. used to determine when variation was created. |
| recipes.variations | title | name of variation. |
| recipes.variations | description | description of variation. |
| recipes.variations."whatever" | whatever | any of the data structures from above, if the keyname/values match, it will override them, if not a match, it will append them. |
| N/A | error | error to be displayed when data call was unsuccessful. If success if false, it is null otherwise it is a string with an error message. |