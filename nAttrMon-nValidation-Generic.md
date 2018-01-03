This validation provides a simple generic object to perform simple validations on attribute values with a single validation plug. It's ready to be triggered by timeInterval/cron or chSubscribe and the execArgs is composed of a _checks_ array where warnings will be created or closed based on an expression (expr) evaluation (e.g. a true evaluation will create a warning, a false will close any previously created warnings) for an attribute or attributes following an attribute pattern (attrPattern). Check the examples and the execArgs description.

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
|:---------|------|-----------|:------------|
|checks | Array | Yes | An array of warnings to create or close base on the evaluation of an attribute or pattern of attribute names | 