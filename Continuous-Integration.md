
We use [AppVeyor](http://www.appveyor.com/) for Continuous Integration, so the `appveyor.yml` file is our CI build script.

No build of feature branches, only **master** and **develop**. 

The `Reference` folder is filled with files from a private source, as the assemblies are not redistributable. As explained in [Local build](Local-Build) these assemblies are tied to the target TFS version.

The script build **Debug** and **Release** configuration of `TFS-Aggregator-2.sln` and run tests.

If the tests are green, it produce the per-configuration MSIs launching the `build-installer.proj`.


## Future enhancements

Using [GitTools](https://github.com/GitTools):
 - [GitReleaseNotes](https://github.com/GitTools/GitReleaseNotes)
 - [GitVersion](https://github.com/GitTools/GitVersion)
 - [GitReleaseManager](https://github.com/GitTools/GitReleaseManager)
 - [GitLink](https://github.com/GitTools/GitLink)
