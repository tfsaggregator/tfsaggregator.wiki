
We use [AppVeyor](http://www.appveyor.com/) for Continuous Integration, so the `appveyor.yml` file is our CI build script.

CI Builds for:
 * develop
 * feature/*
do not produce artifacts, i.e. the MSI file.

Builds that actually generate artifacts:
 * master
 * release/*
 * hotfix/*

The `Reference` folder is filled with files from a private source, as the assemblies are not redistributable.
As explained in [Local build](Local-Build) these assemblies are tied to the target TFS version.

The script build **Debug** and **Release** configuration of `TFS-Aggregator-2.sln` and run tests.

If the tests are green, it produces the per-configuration MSIs launching the `build-installer.proj`.

## Downloading an MSI from AppVeyor

Open <https://ci.appveyor.com/project/giuliov/tfsaggregator>, and select the **History** tab.
![AppVeyor History](https://github.com/tfsaggregator/tfsaggregator/wiki/AppVeyor-History.png)

Select a Build
![AppVeyor Build](https://github.com/tfsaggregator/tfsaggregator/wiki/AppVeyor-Build.png)

Select a build Configuration and open the Artifacts tab
![AppVeyor Artifacts](https://github.com/tfsaggregator/tfsaggregator/wiki/AppVeyor-Artifacts.png)

Finally, download the MSI and have fun. 