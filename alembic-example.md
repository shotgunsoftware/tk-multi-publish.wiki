This example shows you how to configure the Multi Publish app in Maya for the Shot_Step environment so that in addition to the scene file, it will also publish Alembic Cache files any top level groups that contain meshes that are found in the scene.

The following steps detail how to setup the configuration and customize the various hooks used by the app:

* Prerequisites
* Step 1 - Prepare the environment
* Step 2 - Scan the scene
* Step 3 - Define the outputs
* Step 4 - Pre-Publish Validation
* Step 5 - Publish

# Prerequisites

As we're going to be publishing Alembic Cache files from Maya we need to make sure that the AbcExport plug-in is loaded via the plug-in manager.

You will also need a Shot scene with some grouped meshes to be published.

# Step 1 - Prepare the environment

The first thing we need to do is install the tk-multi-publish app for the Shot_Step environment.  See the installation instructions [here] for more information.  As well as adding the app to the environment it will also download it from github and ensure you are running the latest version.

Once installed, open the Shot_Step environment, typically found at `<pipeline_configuration_root>/config/env/Shot_Step.yml` and locate the entry for the tk-multi-publish app under the tk-maya engine that you want to modify, e.g.

```.yml
engines:
  tk-maya:
    apps:
      tk-multi-publish:
        ...
```



Tip: If you want to experiment with a new configuration for an app you can duplicate the entry in the environment and call it something different.  Many apps also support a separate display name to help differentiate them in the Tank Menu.

For this example, we will modify the app name and display name to be `tk-multi-publish-alembic-example` and `Publish Alembic Example` respectively.  The initial configuration should now look like:

```.yml
      tk-multi-publish-alembic-example:
        display_name: Publish Alembic Example
        hook_copy_file: default
        hook_post_publish: default
        hook_primary_pre_publish: default
        hook_primary_publish: default
        hook_scan_scene: default
        hook_secondary_pre_publish: default
        hook_secondary_publish: default
        hook_thumbnail: default
        location: {name: tk-multi-publish, type: app_store, version: v0.2.7}
        primary_description: Publish and version up the current work file
        primary_display_name: Current Work File
        primary_icon: ''
        primary_publish_template: maya_shot_publish
        primary_scene_item_type: work_file
        primary_tank_type: Maya Scene
        secondary_outputs: []
        template_work: maya_shot_work
```

Note: We'll be changing some of these settings but for the full reference take a look at [link].

Save the config and then reload the engines and apps in Maya {see here}.  You'll now have a new entry in the Tank menu:

{image}


# Step 2 - Scan the Scene

The first thing the app does is scan the scene for things to publish.  To do this, the app uses the hook defined by the `hook_scan_scene` setting.  The default implementation just looks for the scene itself.  Using this as a starting point we will extend it to additionally find the referenced assets from the scene.

Instructions on how to work with hooks can be found [here] but to quickly summarize, you need to do the following:

Locate the default implementation - this can be found in `<code_root>/install/apps/app_store/tk-multi-publish/<version>/hooks/scan_scene_tk-maya.py`.
Copy this hook to the hooks directory in your current pipeline configuration, e.g. `<pc_root>/config/hooks`
Rename it to something unique, e.g. `alembic_example_scan_scene.py`
Update the `hook_scan_scene` setting to use this hook: `hook_scan_scene: alembic_example_scan_scene`

The app will now use your version of the scan scene hook so now we are ready to modify it.  Go ahead and open it up.

The default hook is pretty simple:

```
class ScanSceneHook(Hook):
    def execute(self, **kwargs):
        items = []
        
        # get the main scene:
        scene_name = cmds.file(query=True, sn=True)
        if not scene_name:
            raise TankError("Please Save your file before Publishing")
        
        scene_path = os.path.abspath(scene_name)
        name = os.path.basename(scene_path)

        # create the primary item - this will match the primary output 'scene_item_type':            
        items.append({"type": "work_file", "name": name})

        return items
```

The hook returns a list of items that it finds from the scene - currently it just finds the scene itself so let's go ahead and extend it so that it also finds all top level groups that contain one or more meshes:

```
class ScanSceneHook(Hook):
    def execute(self, **kwargs):
        items = []
        
        # get the main scene:
        scene_name = cmds.file(query=True, sn=True)
        if not scene_name:
            raise TankError("Please Save your file before Publishing")
        
        scene_path = os.path.abspath(scene_name)
        name = os.path.basename(scene_path)

        # create the primary item - this will match the primary output 'scene_item_type':            
        items.append({"type": "work_file", "name": name})

        # look for root level groups that have meshes as children:
        for grp in cmds.ls(assemblies=True, long=True):
            if cmds.ls(grp, dag=True, type="mesh"):
                # include this group as a 'mesh_group' type
                items.append({"type":"mesh_group", "name":grp})

        return items
```

You'll notice that when it adds an item to the list, it specifies the type: `mesh_group`:

```
items.append({"type":"mesh_group", "name":grp})
```

This type is used by the app to associate outputs with each item which you'll see in a minute - remember this though as it's quite important!

---FOLD---
Click to see the full source for the scan hook
```
import os
import maya.cmds as cmds

import tank
from tank import Hook
from tank import TankError

class ScanSceneHook(Hook):
    """
    Hook to scan scene for items to publish
    """
    
    def execute(self, **kwargs):
        """
        Main hook entry point
        :returns:       A list of any items that were found to be published.  
                        Each item in the list should be a dictionary containing 
                        the following keys:
                        {
                            type:   String
                                    This should match a scene_item_type defined in
                                    one of the outputs in the configuration and is 
                                    used to determine the outputs that should be 
                                    published for the item
                                    
                            name:   String
                                    Name to use for the item in the UI
                            
                            description:    String
                                            Description of the item to use in the UI
                                            
                            selected:       Bool
                                            Initial selected state of item in the UI.  
                                            Items are selected by default.
                                            
                            required:       Bool
                                            Required state of item in the UI.  If True then
                                            item will not be deselectable.  Items are not
                                            required by default.
                                            
                            other_params:   Dictionary
                                            Optional dictionary that will be passed to the
                                            pre-publish and publish hooks
                        }
        """   
                
        items = []
        
        # get the main scene:
        scene_name = cmds.file(query=True, sn=True)
        if not scene_name:
            raise TankError("Please Save your file before Publishing")
        
        scene_path = os.path.abspath(scene_name)
        name = os.path.basename(scene_path)

        # create the primary item - this will match the primary output 'scene_item_type':            
        items.append({"type": "work_file", "name": name})

        # look for root level groups that have meshes as children:
        for grp in cmds.ls(assemblies=True, long=True):
            if cmds.ls(grp, dag=True, type="mesh"):
                # include this group as a 'mesh_group' type
                items.append({"type":"mesh_group", "name":grp})

        return items
```
---FOLD---

Ok, so you've now told the app how to find references from the scene.  The next step is to tell it what outputs are available for these references.

# Step 3 - Define the outputs

The Multi-publish app has two types of output: Primary and Secondary.  Typically the Primary output is used to represent your scene file - there can only be a single `Primary` output.  Any additional things to be published are represented as Secondary outputs and you can define as many of these as you need.

In the main UI, the Primary output is always at the top with all secondary outputs listed on the left.

{screenshot}

For this example, we will be defining a new Alembic Cache secondary output for the referenced models in your scene.  To do this, edit the `secondary_outputs` setting in your `tk-multi-publish-alembic` configuration.

Lets fill in some details and then we'll walk through the important bits:

```.yml
...
secondary_outputs:
- description: 'Publish Alembic Cache data for the model'
   display_group: Caches
   display_name: Alembic Cache
   icon: ''
   name: alembic_cache
   publish_template: maya_shot_mesh_alembic_cache
   required: false
   scene_item_type: mesh_group
   selected: false
   tank_type: 'Alembic Cache'
...
```

Most of these are self explanatory but for full details please see the reference documentation [here].

The settings you need to care about for this example are:

`name: alembic_cache`

The name should be unique across all outputs and can't be `primary` as this is reserved for the primary output.  You'll use this name used later when you are doing the actual publishing...

`scene_item_type: mesh_group`

Remember the type you returned for each item in the scan scene hook back in Step 2?  By setting the `scene_item_type` in the output to the same type we're telling the app that for all items of type `mesh_group` we want to publish an `Alembic Cache` output for it.

Tip: This mechanism allows you to associate multiple different outputs with a single item type so if you want to add another output later, for example OBJ export, you can do this without having to modify the scan hook again.

`publish_template: maya_shot_mesh_alembic_cache`

This setting allows you to specify a template to be used for the published Alembic Cache files.  You'll have access to this when you do the publish.

Take a look at this doc [link] for lots of useful information on how to configure templates.

`tank_type: Alembic Cache`

This is the unique type that will be used when registering your Alembic Cache files in Shotgun.  Again, you'll have access to this when you do the publish.

icon

If you want to be really daring you can specify an icon to use for the output in the UI.  To do this, specify an icon in the icon setting, e.g.:
```
icon: icons/alembic_publish.png
```
The app will look for the icon relative to the configuration directory.  An example icon is included here [LINK].

So lets see what this looks like.  Save the config, reload the app in Maya, open up your test Shot scene and run the `Publish Alembic Example` command from the Tank menu.  If everything has gone to plan, you should see some Secondary Publishes listed in the UI!

{screen shot}

Don't click Publish just yet as we need to add the code that exports the Alembic Cache files and registers them with Shotgun.

# Step 4 - Pre-Publish Validation

Publishing is split into three stages: Pre-Publish, Publish and Post-Publish.  The first of these, Pre-Publish, allows you to do any validation of the items to be published and report any issues back to the user.

As with scanning the scene, Pre-Publish is implemented via a hook which is defined in the app configuration by the `hook_secondary_pre_publish` setting.

Follow the instructions in `Step 2` to copy the default hook `<code_root>/install/apps/app_store/tk-multi-publish/<version>/hooks/secondary_pre_publish_tk-maya.py` to your configuration hooks directory and rename it to `alembic_example_secondary_pre_publish.py`.  Then edit the setting in the configuration to:

```
hook_secondary_pre_publish: alembic_example_secondary_pre_publish
```

The app will now use your version of the Pre-Publish hook so go ahead and open it up.

The hook takes a list of tasks as it's main input:

```
    def execute(self, tasks, work_template, progress_cb, **kwargs):
	...
```

This list is based on the users selection from the UI so it only contains things they have selected to be published:

Each task is a dictionary containing an item and an output.  The item is the one returned from the scan scene hook back in Step 2.  The output contains the name, publish_template and tank_type we configured for the Secondary output in Step 3.

The default implementation for this hook just provides a scaffold to iterate over all the tasks selected by the user and reports an error if it doesn't know how to handle an output.

Because the user might have deleted or modified the group returned by the scan scene hook, we're going to extend this implementation to make sure they haven't and that everything is ready to be published.

To do this, first replace:

```
            # pre-publish item here, e.g.
            #if output["name"] == "foo":
            #    ...
            #else:
            # don't know how to publish this output types!
            errors.append("Don't know how to publish this item!")
```

with

```
            # pre-publish alembic_cache output
            if output["name"] == "alembic_cache":
		errors.extend(self._validate_item_for_alembic_cache_publish(item))
            else:
            	# don't know how to publish this output types!
            	errors.append("Don't know how to publish this item!")
```

Then add a new validation method to the `PrePublishHook` class:

```
    def _validate_item_for_alembic_cache_publish(self, item):
        """
        Validate that the item is valid to be exported 
        to an alembic cache
        """
        errors = []
        if not cmds.objExists(item["name"]):
            errors.append("This group couldn't be found in the scene!")
        elif not cmds.ls(item["name"], dag=True, type="mesh"):
            errors.append("This group doesn't appear to contain any meshes!")
        return errors
```

Any problems it finds are returned so that the user is given an opportunity to fix them before publishing.

# Step 5 - Publish

The Publish stage is where we're going to export the Alembic Cache file to the publish path and then register it with Shotgun.  For this example this is also the final thing we need to do.

Publishing is also implemented via a hook which is defined in the app configuration by the `hook_secondary_publish` setting.

Again, follow the previous instructions to copy the default hook `<code_root>/install/apps/app_store/tk-multi-publish/<version>/hooks/secondary_publish_tk-maya.py` to your configuration hooks directory and rename it to `alembic_example_secondary_publish.py`.  Then edit the setting in the configuration to:

```
hook_secondary_publish: alembic_example_secondary_publish
```

The app will now use your version of the Publish hook so go ahead and open it up.

This hook is also given the list of tasks as well as a few few more inputs:

```
    def execute(self, tasks, work_template, comment, thumbnail_path, sg_task, primary_publish_path, progress_cb, **kwargs):
	...
```

The comment, thumbnail_path and sg_task represent the information provided by the user through the UI.  The primary_publish_path is the path of the primary publish, in this case the scene file itself.

As with the Pre-Publish hook, the default implementation is just a scaffold for iterating over the tasks so the first thing to do is replace:

so the first thing to do is insert some code to handle the new `alembic_cache` output:

```
	...
            # publish alembic_cache output
            if output["name"] == "alembic_cache":
		try:
			self._publish_alembic_cache_for_item(item, output, primary_publish_path, sg_task, comment, progress_cb)
		except Exception, e:
			errors.append("Publish failed - %s" % e)
            else:
            	# don't know how to publish this output types!
            	errors.append("Don't know how to publish this item!")
	...
```

Next, add a new publish method to the `PublishHook` class:

```
def _publish_alembic_cache_for_item(self, item, output, primary_publish_path, sg_task, comment, progress_cb)
	...
```

First, this method uses the work_template to extract a dictionary of fields from the current scene path:

```
        scene_path = os.path.abspath(cmds.file(query=True, sn=True))
        fields = work_template.get_fields(scene_path)
        publish_version = fields["version"]
```        

Next, it adds in some additional fields and then builds the publish path to use for the Alembic Cache file:

```
        fields["TankType"] = tank_type
        fields["grp_name"] = group_name

        publish_path = publish_template.apply_fields(fields)
```

Using this path, it then uses the Alembic Cache export command `AbcExport` to export the group to the publish path:

```        
        frame_start = int(cmds.playbackOptions(q=True, min=True))
        frame_end = int(cmds.playbackOptions(q=True, max=True))
        abc_export_cmd = "AbcExport -j \"-fr %d %d -root %s -file %s\"" % (frame_start, frame_end, item["name"], publish_path)
        try:
            self.parent.debug("Executing command: %s" % abc_export_cmd)
            mel.eval(abc_export_cmd)
        except Exception, e:
            raise TankError("Failed to export Alembic Cache: %s" % e)
```

Finally, it registers the published Alembic Cache file with Shotgun:

```
        self._register_publish(publish_path, ...
```

You are now ready to publish Alembic Caches for referenced Assets in a Shot scene!

Save the config, reload the app in Maya, open up your test Shot scene and run the `Publish Alembic Example` command from the Tank menu.

Make sure the Alembic Cache items found by your custom scan hook are selected in the UI, add a comment and hit `Publish`.  The app will first validate that the references are valid using your new pre publish hook.  If everything is ok it will then export Alembic Caches and register them as Shotgun published files using your new publish hook!