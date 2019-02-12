# What could be changed?

### IGetRoslynExportProfileRequest

- `IGetRoslynExportProfileRequest` returns the XML element objects that were deserialized from the actual response. It would be nice if they are different objects to avoid changing the consumers in case the SonarQube-side implementation changes.

- `IGetRoslynExportProfileRequest` is used only in SLVS. Scanner for MSBuild is building the rulesets from the result of the `IGetRulesRequest`. It would be nice to choose the second approach and drop the implementation of the request handler that is inside SonarC#.

### Protobuf wrapper generation

The proto files are compiled with a `Exec` target inside the SonarQube.Client.csproj. The GRPC nuget has special project item that will automatically compile the referenced files.

### Versioning and signing

The SonarQube.Client.dll is not versioned. It would be nice it's version changed automatically with every few commits (add a script for example).

It would be nice to sign the assemblies too, however this would be challenging, considering they are built as a submodule.

### Integration tests

The original idea for this client was to create automated integration tests using the Java ORCHESTRATOR or a new library written in .NET.

All possible scenarios, including error conditions should be tested, so that the result of the SonarQube.Client is trustable.


### Locations of the request implementations

Currently the requests are in folders named `Api/V<version>`. This makes them easy to find if you know the implementation version, but very difficult if you don't. It would probably be better if each request interface and its implementations are placed in a separate folder: `Api/GetIssues/`, `Api/GetLanguages/`, etc.







