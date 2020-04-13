## Management Note
### How to migrate
- Copy `cbuilds/msvc/vsAAAA` to `/builds/msvc/vsBBBB`.
  - In `/builds/msvc/vsBBBB`
    - Replace version words in each files. (e.g. `vc141` -> `vc142`, `2017` -> `2019`)
    - Open .sln file by Visual Studio and build all. (Batch Build)
    - Check generated .lib files in `/bin`.
- Copy `/packaging/nuget-vcXXX` to `/packaging/nuget-vcYYY`. (e.g. `141` -> `142`)
  - In `/packaging/nuget-vcYYY`
    - Replace version words in each files. (e.g. `vc141` -> `vc142`, `2017` -> `2019`)
    - Run package.bat
    - Check a generated .nupkg file.
