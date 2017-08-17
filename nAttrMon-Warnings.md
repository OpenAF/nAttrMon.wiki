# nAttrMon warnings

## Operational tips&tricks

### How to force the cleaning of a warning

If you have the nAttrMon internal warnings channels (nattrmon::warnings) exposed (see nOutput_Channels) with the right permissions you can clean a warning in two ways:

* Clean way through an openaf-console:
````javascript
$ch("warns").createRemote("http://user:password@nattrmon.server:port/chs/warns");
var w = $ch("warns").get({ title: "The attribute I want to remove" });
w.level = "Closed";
$ch("warns").set({ title: w.title }, w);
````

* Dirty way through an openaf-console: 
````javascript
$ch("warns").createRemote("http://user:password@nattrmon.server:port/chs/warns");
$ch("warns").unset({ title: "The attribute I want to remove" });
````