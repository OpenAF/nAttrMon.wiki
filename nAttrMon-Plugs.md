nAttrMon plugs are a basic unit to add inputs, outputs and validations to nAttrMon. Plugs have a common set of parameters to affect their behavior:

| Parameter | Type | Mandatory? | Description |
|-----------|------|------------|-------------|
| _name_ | String | Yes | Unique name of the plug independently of type (e.g. input, output, validation) |
| _category_ | String | No | Parameter to group plugs into a category (defaults to 'uncategorized'). In some cases the category is inferred from the name when "/" is used. |
| _timeInterval_ | Number | No | The time interval, in ms, for which this plug will be executed. If not provided it won't be executed (this includes cron) unless a chSubscribe is provided. |
| _waitForFinish_ | Boolean | No | Determines if the next execution of a plug should wait for the end of the previous thus effectively not permitting concurrent execution (defaults to true) |
| _onlyOnEvent_ | Boolean | No | For input plugs determines if the value should always be changed on execution (onlyOnEvent = false) or if it should only be changed if the value itself it's different from the previous execution (onlyOnEvent = true). This can be useful to have less attribute values changes on outputs. |
| _cron_ | String | No | Restricts when a plug execution should occur given a cron like expression (supporting minutes (5 entries) and seconds (6 entries). This should be used together with timeInterval. For example: timeInterval = 30000 and cron = "*/5 * * * *" means that every 30 seconds nAttrMon will check if the cron expression */5 is true. If you set timeInterval to 300000 you are restricting the number of times that the cron expression */5 will be true. Please choose the timeInterval and cron wisely understanding that a lower timeInterval increases cpu usage and a higher timeInterval might miss your cron expression. |
| _type_ | String | No | Defines the type of this plug. It can be system, input, output and validation (defaults to system). |
| _chSubscribe_ | String | No | Subscribes the provided channel name so that this plug will only execute upon changes on that channel. Upon execution, on the arguments provided, the arguments ch (channel name), op (channel operation), k (key), v (value) will be provided. |
| _exec_ | String | No | The OpenAF execution code to execute this plug. This should be a function (if in JSON format) or it will be wrapped on a function (if in YAML/JSON format) with the arguments scope and args (for validations warns is also provided). | 
| _execArgs_ | Map | No | A custom arguments map to be passed to the execution. Usually used with execFrom when the execution is not included on the plug. |
| _execFrom_ | String | No | Name of nAttrMon object to be used for execution. Do control the necessary arguments with execArgs | 

Check out some examples of use in the [YAML examples](/YAML-examples) page.