# Background

To not only provide a streaming API for the data but also a possibility to store the data into files with a certain scientific format for further processing, Nexus provides an extensibility mechanism similar to the one for [[data sources|Data Source]]. For each export request, a `DataWriterController` is instantiated which wraps an instance of the `IDataWriter`.

# IDataWriter

The interface is defined as follows:

```cs
/* called right after instantiation to provide the target URL, parameters and a logger instance */
Task SetContextAsync(...);

/* called whenever the wrapping DataSourceController decides to create a new file */
Task OpenAsync(...)

/* called whenever a data portion should be written to the file */
Task WriteAsync(...)

/* called when all data have been written into the file */
Task CloseAsync(...)

```
