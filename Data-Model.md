The data model of Nexus is derived from the one defined by the The International Data Spaces Association (IDSA) in their [Reference Architecture Model](https://www.researchgate.net/profile/Boris-Otto/publication/325176822_IDS_Reference_Architecture_Model_Version_20/links/5afc2e8d458515c00b6f07af/IDS-Reference-Architecture-Model-Version-20.pdf).

**Resource:** The basic element in the data model is a resource. In the context of time-series databases, a resource is equal to a channel or a variable, i.e. it is described by name, unit, group and other metadata.

**Catalog**: Multiple resources can be combined into a catalog. A catalog could be the collection of channels of a measurement system or a combined output of multiple measurement systems (measurement project).

**Representation:** A resource is made up of one or more representations, which is characterized by its datatype. A representation is the raw data itself or some aggregated data. Therefore a representation is also characterized by the sample period and the aggregation method.

**Artifact**: Not yet supported but may be used to provide different versions of representations. This may be useful in combination with filter channels. Once the code has been changed, there should be a new artifact, so everyone can continue to work with the old code version.
