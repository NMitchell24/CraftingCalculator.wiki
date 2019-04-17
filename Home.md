# Crafting Calculator: A simple calculator for Survival Crafting Games.

Welcome to the CraftingCalculator wiki documentation.  This document will describe how to add, edit and remove recipes from the Crafting Calculator.  As of version 1.1.0.0 the data for Crafting Calculator uses [LiteDB](https://github.com/mbdavid/LiteDB) for storage.  When you first run the application a file called CraftingCalculator.db should be created in the same folder where CraftingCalculator.exe is located.  This new file contains all of the data for Crafting Calculator.  

An example of the Database Diagram can be found [here](https://dbdiagram.io/d/5cb73bcaf7c5bb70c72faa7c)

An editor for the database file can be found [here](https://github.com/julianpaulozzi/LiteDbExplorer)

While this editor works very well for browsing the database and editing existing data I've found that just manually adding data in through the editor can be finicky and have not been able to get it to work successfully.  For adding data I'd recommend using the LiteDB Shell utility and JSON files to insert new recipes.  This shell utility can be downloaded from [here](https://github.com/mbdavid/LiteDB/releases) and documentation on the shell commands can be found [here](https://github.com/mbdavid/LiteDB/wiki/Shell)

In the future I intend on adding in a database configuration utility that allows you to add, edit, and delete this data from directly within the CraftingCalculator application.  For now this page will serve as a guide to allow you to modify the data if you need to.  All instructions below assume that you have the CraftingCalculator.db and the JSON files you create in the same folder as the LiteDB Shell utility. 

## Important Note regarding IDs and References

The _id value for all items in the collections must be unique.  This is stored as a 32-bit integer value.  You can use LiteDB Explorer to look at the collections and identify an ID to use.  By default all IDs I have inserted are sequential, so you can also run `db.CollectionName.max _id` in the LiteDB Shell to identify the maximum used _id value for that collection. You will just want to make sure that the ID values you use for the new filters are greater than the value that is returned by this command.  While LiteDB supports Auto ID values using an oid, all of the ids in the Core logic for Crafting Calculator expect an int32 value.  For this reason we cannot use Auto ID because the id it generates cannot be converted to an int32.  

Some of the collections use references to map to other collections.  For example the Recipes collection maps to the RecipeFilters collection using a reference to the RecipeFilters _id value.  In order for everything to work appropriately you must make sure that your references link to the correct id and collection.  For example, if your filter has an _id of 5 then when you create the Recipe that will be within that filter you must use `$id: 5` and `$ref: "RecipeFilters"` within the Filter document to ensure that the mapping is correct.  

### Adding a new Recipe Filter using the LiteDB Shell

First you will want to create a new text file named RecipeFilters.json.  Your file should be formatted like this:
```json
[
    {
	"_id": 36,
	"Name": "Some New Filter"
    }
]
```

This is an array of documents, so you can add multiples like this

```json
[
    {
	"_id": 36,
	"Name": "Some New Filter"
    },
    {
	"_id": 37,
	"Name": "Some Other New Filter"
    }
]
```
The value for `Name` will be what displays in the filter droplist in the application.  Once your file is created and saved, then you will just run the following in the LiteDB Shell utility this assumes that you have already opened the database using `open CraftingCalculator.db`.

```
db.RecipeFilters.bulk RecipeFilters.json
```

If all goes well you will see the message `[1]: n` where 'n' is the number of Recipe Filters that were added.

### Adding new Basic Ingredients using the LiteDB Shell

This process is very similar to adding the Recipe Filters.  As before, create a new file named Ingredients.json.  Your Ingredients objects should be filtered like this

```json
[
    {
	"_id": 1000,
	"Name": "Some New Ingredient",
	"Description": "Some Fancy Description"
    }
]
```

The `Name` is what will display for the ingredient within the application.  The description will be displayed as a tooltip when hovering over the Ingredient in the Total Ingredients list.  Just like with Recipe Filters you can add multiples by creating several document blocks that are separated with a comma `[{...},{...},{...}]`.  Save the file, and then in the LiteDB Shell run the following command

```
db.Ingredients.bulk Ingredients.json
```

If all goes well you will see the message `[1]: n` where 'n' is the number of Ingredients that were added.

### Adding new Recipes using the LiteDB Shell

Here is where things get a little more complicated.  In order to add a recipe, we first need to make sure we have the quantities for the Basic ingredients of that recipe inserted first.  So first create a file text file called IngredientQuantities.json.  Your JSON should be formatted like so:

```json
[
    {
	"_id": 1000,
	"Ingredient": 
	{
	    "$id": 1000,
	    "$ref": "Ingredients"
	},
	"Quantity": {"$numberLong": "25"}
    },
    {
	"_id": 1001,
	"Ingredient": 
	{
	    "$id": 24,
	    "$ref": "Ingredients"
	},
	"Quantity": {"$numberLong": "100"}
    }
]
```

Here the `_id` is the unique identifier for this record.  We will need this in a moment when we create the recipe.  Inside the `Ingredient` you will see that there is another Document block.  In this block the value for `$id` MUST match with the `_id` value in the Ingredients collection.  The value for the `$ref` field must always be "Ingredients", as this is the name of the Ingredients collection.  In this snippet you can see we are adding two IngredientQuantity records.  One for the new "Some other Ingredient" with a quantity of 25 and another for an existing Ingredient, "Pyrite", with a quantity of 100. You could add only a single record if you choose.  Save your file and in the LiteDB Shell run the following command

```
db.IngredientQuantities.bulk IngredientQuantities.json
```

If all goes well you will see the message `[1]: n` where 'n' is the number of Ingredient Quantities that were added.

Now that we have the basic ingredients for the recipe created we can create the core Recipe record.  Create another file called Recipes.json.  Your JSON should be formatted like so:

```json
[
    {
	"_id": 1000,
	"Name": "Some New Recipe",
	"Description": "Some Fancy Description",
	"Filter": 
	{
	    "$id": 36,
	    "$ref": "RecipeFilters"
	},
	"Ingredients": 
	[
	    {
	        "$id": 1000,
		"$ref": "IngredientQuantities"
	    },
            {
	        "$id": 1001,
		"$ref": "IngredientQuantities"
	    }
	]
    }
]
```

Inside the `Filter` block we need to make sure that `$id` is set to the `_id` value of the Recipe Filter object where you want this recipe to be displayed.  Ingredients is an array of JSON documents, so each element in that array must have an `$id` that matches the `_id` of the Ingredient Quantity objects that should be linked with that recipe.  The `$ref` for the Filter should always be "RecipeFilters" and the `$ref` for the Ingredients should always be "IngredientQuantities"

Save the file and then run the following command in the LiteDB Shell

```
db.Recipes.bulk Recipes.json
```

If all goes well you will see the message `[1]: n` where 'n' is the number of Recipes that were added.

### If the Recipe contains other Recipes as ingredients

In order to add in another Recipe as an ingredient you must make sure that both Recipes have already been created, and have their `_id` values ready.  Create a file called RecipeQuantites.json.  Your JSON should be formatted like so:

```json
[
    {
	"_id": 1000,
	"ParentRecipe": 
	{
	    "$id": 1000,
	    "$ref": "Recipes"
	},
	"ChildRecipe": 
	{
	    "$id": 14,
	    "$ref": "Recipes"
	},
	"Quantity": 2
    }
]
```

The ParentRecipe `#id` should match the `_id` of the Recipe you are adding the ingredients to.  The ChildRecipe `$id` should match the `_id` of the Recipe you are adding as the ingredient.  The quantity will be the amount that is needed for that parent recipe to be crafted.  The `$ref` for these values should always be "Recipes" to ensure that it correctly references the Recipes collection.

Save your file and run the following command in the LiteDB Shell

```
db.RecipeQuantities.bulk RecipeQuantities.json
```

If all goes well you will see the message `[1]: n` where 'n' is the number of Recipes that were added.

If you followed these instructions using the examples provided when you run the Crafting Calculator app you should see the following
* Two new Filters are added for 'Some New Filter' and 'Some Other New Filter'
* When you select Some New Filter you will see a new recipe called 'Some New Recipe'.
* The Recipe will have the ingredients 'Some New Ingredient x25', 'Pyrite x100', and 'Antimatter x2'