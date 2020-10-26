# nOutput HTTP JSON <a href="/"><img align="right" src="images/logo.png"></a>
This output exposes a simple json object attributes, warnings, history (if available) and internal stats.

| execArgs | Type | Mandatory | Description | 
| -------- | ---- | --------- |:----------- |
| port | Number | No | Forces the HTTP expose port. If omitted defaults to the current httpd object (e.g. usually port 8090). |
| host | String | No | If *port* was used you can also specify the host network address to bind the network listener to. |
| keyStore | String | No | Path to the secure key file to use for https. | 
| keyPassword | String | No | Password for the secure key file (https) in encrypted or unencrypted format. |
| audit | Boolean | No | Enables the auditing of all requests to the log file (default: true). |
| auditTemplate | String | No | Enables the customization of the audit logging (_tbc: available variables_) |

Note: nOutput_HTTP shares the same execArgs and the settings that will be valid will be those of the first one to load, on the outputs. 

Example of use of the execArgs:

```yaml
output:
   name         : Output JSON
   description  : >
     Outputs attributes, warnings, current and previous values in a JSON representation through HTTP.
   execFrom     : nOutput_HTTP_JSON
   execArgs     :
      port       : 12345
      keyStore   : /the/path/to/a/keystore/file
      keyPassword: F22FDBAFCB04324C0948B645F34931B9AA7FA246C0901403305DBCE220BAB5D7
``` 