Automation isn't conceptually complicated.  The basic tasks that need to be accomplished are to:

1. Collects the necessary facts about a device.
2. Render a configuration based on those facts.
3. Deploy the device configuration.

The first stage of fact collection connects to NetBox, and then processes and presents the information based on the Python libraries under the `Netbox` directory.  You can access this stage by running:

```deploy --configsource --switch=<switch>```

The second stage uses the Jinja2 templates under the `templates` directory to render a device configuration.  You can access this stage by running: 

```deploy --configdump --switch=<switch>```

The third stage has two operational modes, one that shows the configuration differences and one that applies the new configuration.  To just display any configuration differences, run:

```deploy --switch=<switch>```

and if you wish to apply the changes, add the commit option:

```deploy --switch=<switch> --commit```
