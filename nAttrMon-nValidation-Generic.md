This validation provides a simple generic object to perform simple validations on attribute values with a single validation plug. It's ready to be triggered by timeInterval/cron or chSubscribe and the execArgs is composed of a _checks_ array where warnings will be created, updated or closed based on an expression (expr) evaluation (e.g. a true evaluation will create/update a warning, a false will close any previously created warnings) for an attribute or attributes following an attribute pattern (attrPattern). Check the examples and the execArgs description.

## Example of use of the execArgs

````yaml
validation:
   name         : My generic validation
   chSubscribe  : nattrmon::cvals
   waitForFinish: true
   execFrom     : nValidation_Generic
   execArgs     :
      checks:
         - attrPattern      : test$
           expr             : {{value}} < 200 && {{value}} >= 100
           warnLevel        : HIGH
           warnTitleTemplate: A test warning
           warnDescTemplate : This is just a test warning. 
   
         - attribute        : test3
           expr             : {{value.c}} == 3
           warnLevel        : INFO
           warnTitleTemplate: A test info warning
           warnDescTemplate : This is just a info given {{name}} because the values was {{value}} for '{{map.a}}'.  
````

## Description of execArgs

| execArgs | Type | Mandatory | Description |
|:---------|:----:|:---------:|:------------|
| checks | Array | Yes | An array of warnings to create or close base on the evaluation of an attribute or pattern of attribute names | 
| checks.attribute | String | Yes (if not defined checks.attrPattern) | The complete attribute name |
| checks.attrPattern | RegExp | Yes (if not defined checks.attribute) | A regular expression to match attribute names |
| checks.expr | String | Yes | A javascript conditional expression (using handlebars) to be evaluated to create/update a warning if true or close a warning if false. **If attrPattern is used it will be evaluated for each attribute that matches**. If the attribute value is an array this expression will be executed for each line and the "{{value}}" entry will correspond to each row. See available handlebars entries below that can be used. | 
| checks.warnLevel | String | No | Upon warning creation/update the level to use between INFO, LOW, MEDIUM and HIGH (defaults to INFO). |
| checks.warnTitleTemplate | String | No | Upon warning creation/update the title template (handlebars) to use. See available handlebars entries below that can be used. |
| checks.warnDescTemplate | String | No | Upon warning creation/update the description template (handlebars) to use. See available handlebars entries below that can be used. | 
| checks.debug | Boolean | No | Will output, if true, to the stdout the expression evaluation and alarm creation/update or close. | 

## Available template entries

| Template entry | Description |
|:---------------|:------------|
| {{value}} | The current attribute value (you can use {{value.c}} to access a specific map entry). If the attribute is an array it will have each array entry in several evaluations. | 
| {{name}} | The name of the attribute |
| {{dateAgo.seconds}} | If current attribute is a date how many seconds ago it was. |
| {{dateAgo.minutes}} | If current attribute is a date how many minutes ago it was. |
| {{dateAgo.hours}} | If current attribute is a date how many hours ago it was. |
| {{dateAgo.days}} | If current attribute is a date how many days ago it was. |
| {{modifiedAgo.seconds}} | How many seconds ago the attribute value changed. |
| {{modifiedAgo.minutes}} | How many minutes ago the attribute value changed. |
| {{modifiedAgo.hours}} | How many hours ago the attribute value changed. |
| {{modifiedAgo.days}} | How many days ago the attribute value changed. |
| {{dateModified}} | The date when the attribute was modified. |
| {{originalValue}} | The current original attribute value. Even if the attribute value is an array it will return the original array. |

You can also use [nAttrMon generic template helpers](nAttrMon-template-helpers) to access other attribute values, previous attribute values, etc...