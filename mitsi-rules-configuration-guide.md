# Rules Definition

mitsi-rules defines a list of rules. 
These rules will be tested for each column (or table, if the scope is set to "table"), one at a time, and if it returns "true" then the label will be applied to the column.
Here is an example : 

    {
        "rules" : [
		 { "label":"PK",
		   "rule": "pkColumn:(column.fullName in primaryKeys.columns)",
		   "comment":"Primary Key (constraint(s) : ${pkColumn.constraint.name}, column position in PK : ${pkColumn.position})"
		 },
		 { "label":"FK", 
		   "rule": "column.fullName IN foreignKeys.columns",
		   "comment":"Foreign Key constraint ${foreignKeys.columns[column.fullName].constraint.owner}.${foreignKeys.columns[column.fullName].constraint.name} (column position in FK : #${foreignKeys.columns[column.fullName].position})"
		 }
        ]
    }

To define a rule, you have to set at least two properties : 
* **label** : the name of the label that will be displayed next to the column.
* **rule** : the condition to define wich column will have the label (the syntax used for the rule is explained in the last chapter). In the given example, the two rules can be reworded as **"is the full name of the column inside the collection of primary keys ? and by the way, if you find one put it in the variable pkColumn"** and **"is the full name of the column inside the collection of foreign keys ?"**

You can also define other properties : 
* **labelDisplay** (optional) : name to display, when it is neccessary to display a different name to the user
* **labelComment** (optional) : comment to display when hovering the filters
* **comment** (optional) : a text that will be displayed on mouse over. Variables can be inserted in the message, using the notation ${my.variable}
* **type** : normal (default), warning or diff. Diff labels are only displayed in layers
* **scope** : column (default) or table
* **candidateFkToTable** : if the rule is supposed to find missing foreign key that should be created, you can use this property. If a match is found, a relation will be displayed in the graph page, using a distinctive style (orange color and dotted line)

Once these rules and labels are defined, you will find them in the GUI in two places : 
* next to the column for which the rule returns true
* in the filters

# Label Filters

One filter is always displayed for each label. If no column in datasource has the label, then the filter will be white (disabled).

When the filter is enabled, you can click on it to toggle between 3 states
1. label not filtered : all the table will be displayed, whether it has a column with the label or not
2. label included : only the tables with at least one column with the label are displayed
3. label excluded : only the tables with no column with the label are displayed

These filters may be combined together, to obtain a filter like "display all tables with the two labels L1 and L2, but not the label L3"

# Variables

At the moment, the following variables are awailable for "rules", "comment" and "candidateFkToTable".
Keep in mind that custom variables can be defined inside a rule, the syntax : myvariable:( expression )

* source.name
* source.provider
* source.currentSchema
* table.type
* table.fullName
* table.shortName
* column.fullName
* column.shortName

# Collections

At the moment, the following collections are awailable for "rules", "comment" and "candidateFkToTable".
Collection can be used inside a rule using "IN", or anywhere to find a single value using brackets, like that : my.collection[...]

* foreignKeys.columns : each element of the collection is an object {"constraint":..., "position":...}
* primaryKeys.columns : each element of the collection is an object {"constraint":..., "position":...}
* uniqueContraints.columns : each element of the collection is an object {"index":..., "position":...}
* indexes.columns : each element of the collection is an object {"index":..., "position":...}
* tables.byShortName : each element of the collection is an object { "shortName", "fullName" }
* tables.byFullName : each element of the collection is an object { "shortName", "fullName" }

# Rule Syntax

A rule is composed of boolean checks separated with the operators : AND, OR, NOT. Parenthesis ( and ) can be used to change operators precedence (as usual, in any langage ...).
The boolean conditions that can be used are the following : 

* == to check if two variables have the same value, or if a variable matches a literal
* != is the opposite of ==
* LIKE to check if a variable matches a regular expression
* IN to check if a value matches a key in a collection
* LABELLED to check if a given label has already been applied to a column. Be aware that the rules are applied in the order they are written in the configuration file mitsi-rules.json, so this operator will not work for labels defined after the current rule.

Moreover, you can define a custom variable inside a rule, but only with the operators IN and LIKE : 
* myvar:(column.fullName IN foreignKeys.columns) will store the collection entry in the collection in the custom variable "myvar"
* myvar:(column.shortName LIKE '(.*)_FK') will store the groups of the matching regular expression in the variable myvar. In this example, the matching part between parenthesis will be available as "myvar.group1"

This custom variable will be usable inside the "comment" and "candidateFkToTable" properties, and inside the rule itself, like that for example : 

    **prefix**:(column.shortName LIKE '(.*)_FK') AND **prefix**.group1 IN tables.byShortName

