The data model of Nexus is derived from the one defined by the The International Data Spaces Association (IDSA) in their [Reference Architecture Model](https://www.researchgate.net/profile/Boris-Otto/publication/325176822_IDS_Reference_Architecture_Model_Version_20/links/5afc2e8d458515c00b6f07af/IDS-Reference-Architecture-Model-Version-20.pdf).

Hierarchy: [ResourceCatalog **1..n** Resource **1..n** Representation **1..n** Artifact]

`ResourceCatalog`: Multiple resources can be combined into a resource catalog. In the context of time-series databases, a resource catalog can be seen as the collection of channels of a measurement system or a combined output of multiple measurement systems (measurement project).

`Resource:` The basic element in the data model is a resource. A channel or a variable of a measurement system can be represented as a resource. Thus it is described by name, unit, group and other metadata.

`Representation:` A resource is made up of one or more representations, which is characterized by its datatype. A representation is the raw data itself or some aggregated data. Therefore a representation is also characterized by the sample period and the aggregation method.

`Artifact`: Not yet supported but may be used to provide different versions of representations. This may be useful in combination with filter channels. Once the code has been changed, there should be a new artifact, so everyone can continue to work with the old code version.

Whenever Nexus works with these elements, i.e. to read data, it combines an instance of each type described above and then calls it `CatalogItem`. So currently a `CatalogItem` is a tuple of a single `catalog`, `resource` and `representation` instance. The identifiers of each element can be combined into a path. This path is called `ResourcePath` and is of type `string`.

# Detailed Design

## General

- All catalogs from the data sources will eventually be merged into a single list of catalogs. In this process, the elements are cloned to avoid changing original items or array of items.

- The `ResourceCatalog` and the `Resource` records own a property called `Metadata` which is a dictionary of key-value pairs. The values may be nested by storing a colon-limited list of path segments. Consider the following `json` string:

```json
{
    "Type": "Falcon 9",
    "RelevantCoordinates": [
        {
            "Longitude": "28.4858401",
            "Latitude": "-80.5424245"
        },
        {
            "Longitude": "28.4716636",
            "Latitude": "-80.5377597"
        }
    ]
}
```

To represent this metadata structure, you would do the following for the `ResourceCatalog` or `Resource`, respectively:

```cs
catalog.Metadata["Type"] = "Falcon 9";
catalog.Metadata["RelevantCoordinates:0:Longitude"] = "28.4858401";
catalog.Metadata["RelevantCoordinates:0:Latitude"] = "-80.5424245";
catalog.Metadata["RelevantCoordinates:1:Longitude"] = "28.4716636";
catalog.Metadata["RelevantCoordinates:1:Latitude"] = "-80.5377597";
```

_This convention is borrowed from [IConfiguration](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/?view=aspnetcore-5.0&tabs=linux#hierarchical-configuration-data-1) to represent hierarchical metadata._

- All elements of the data model are of type `record` to make use of the implicit `GetHashCode` and `Equals` implementations and to make them immutable using the `init` keyword. Additionally, the `with` keyword is useful for making copies (otherwise a simple struct would be sufficient, too). This could be changed to `struct record` in future, once this type is available. The benefits would be much faster [array allocation speed](https://stackoverflow.com/a/29669763) and reduced garbage collection pressure.

## `ResourceCatalog`

- A `ResourceCatalog` consists of an `Id`, which is essentially the hierarchical path to the catalog (example: `/path/to/catalog`). Catalogs from different data sources with same identifier will be merged. If a single data source provides two or more catalogs with the same identifier, an error will be raised.

Allowed characters in a resource catalog `Id`: All bytes except NUL ('\0'), '/', '.' and '..' (same as Ext 4 https://en.wikipedia.org/wiki/Ext4). An `Id` must be rooted, i.e. start with a '/'.

- A `ResourceCatalog` holds a list of `Resource`.

## `Resource`

- A `Resource` consists of a catalog-unique `Id` which is the name of the resource (example: `Resource_1`). Resources from different data sources with same catalog and resource identifier will be merged. If a single data source provides two or more resources with the same catalog and resource identifier, an error will be raised.

A resource `Id` must be valid variable name, i.e. start with an ASCII upper case or lower case letter and continue with more letters, numbers or underscores. 

- A `Resource` holds a list of `Representation`.

## `Representation`

- A `Resource` consists of a resource-unique `Id` which is the name of the representation (example: `Representation_1`). Representations from different data sources with same catalog, resource and representation identifier will be merged. If a single data source provides two or more resources with the same catalog, resource and representation identifier, an error will be raised.

.... continue here

- Nullable
- Validate e.g. Resource Id and Catalog Id via setters
- Description property

