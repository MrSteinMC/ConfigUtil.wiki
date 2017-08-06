How to use:

Creating:

`Configs config = new Configs(plugin, "custom.yml", true);`

You can use `new Configs(plugin, "justforloading.yml", false);` to only load the YAML

Getting and saving:

    config.get().set("foo", "bar");
    config.save();
    