# Terms & Definitions
|Term   |Definition|
|--:	|---	|
|asset   	|   	|
|resource   	|See definition for asset   	|
|manifest   	|A JSON file which defines a set of resources and optionally other manifests.   	|
|   	|   	|
|   	|   	|
|   	|   	|
|   	|   	|


# Introduction
This document is a WIP draft on the design of KEngine's asset pipeline. This includes the following:
* Meta data to inform KEngine about assets and resources.
* Packaging of resource files.
* Management and lifecycles of resources in KEngine during runtime.


# Use Cases


# Manifest

A manifest is a JSON file consumed by KEngine's asset manager that declares a set of resources and their paths relative to the manifest.  
A manifest can also declare other search paths for other manifests. This facility enables modability where additional assets can be declared to either override or mix into current assets.

The JSON content of a manifest is formatted as followed:
```
{
   "type" : "manifest",
   "additional_manifest_paths" :
   [
      "relative/path/to/another/directory/which/contains/a/manifest"
   ],
   "resources" :
   [
      {
         "type" : "resource",
         "resource_type" : "packed|level|map|texture|audio",
         "alias" : "some_alias_name",
         "relative_path" : "path/to/resource/file/relative/to/manifest"
      },
      {
         "type" : "resource",
         "resource_type" : "mp3|png|jpeg",
         "relative_path" : "path/to/resource/file/relative/to/manifest"
      }
   ]
}
```


# Packed Assets
Packed assets are KEngine resource files that contain a manifest and a set of resources packed together into a single file.  
By default, KEngine will look for packed assets in a specific set of paths relative to the application's executable.


# KEngine Asset Utility
GUI tool for managing and generating manifests and asset files.


# User Stories

