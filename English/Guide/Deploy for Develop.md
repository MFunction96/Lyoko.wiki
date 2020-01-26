`Lyoko` is an cross-platform private blog system. You can develop `Lyoko` on any platforms after proper installation and configuration.

It is best to develop `Lyoko` with IDEs on Windows Platform. The following context is based on Windows Platform. For other platforms, this context could also give some guidances.

# Step 1. Set up Develop Environment

Please manually download and install following runtimes, IDEs, browser and third-party components properly.

> Recommend to install **latest stable** version with **default** configuration.

> It is best to reboot your computer after installation to continue next steps.

## Runtimes or SDKs

- [.NET Core 3.1 SDK or later](https://dotnet.microsoft.com/download)
- [Node.js 13.5.0 or later](https://nodejs.org/en/)
- [Yarn 1.21.1 or later](https://yarnpkg.com/en/docs/install)

### Additional Requirements on ARM
- GNU/C++ Toolchains 8.3.0 or later
- Python 2.7 or later

## Browser

- [Chrome Version 78 or later](https://www.google.com/chrome/)

    or

- [Firefox Developer Edition Version 71 or later](https://www.mozilla.org/en-US/firefox/developer/)

## IDEs

- [Visual Studio 2019 or later](https://visualstudio.microsoft.com/downloads/)
    - ASP.NET and Web development
    - .NET Core Cross-Platform Development
- [Webstorm 2019.2.4 or later](https://www.jetbrains.com/webstorm/)

## Third-Party Components

- [MariaDB 10.3 or later](https://downloads.mariadb.org/)
- [Redis 5.0.7 or later](https://redis.io/download)

## Addon (Optional)

- [Resharper 2019.2 or later](https://www.jetbrains.com/resharper/)

## Data Access (Optional)

- [HeidiSQL](https://www.heidisql.com/download.php)

## Terminal (Optional)

- [Powershell Core 6 or later](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell?view=powershell-6)

# Step 2. Configure Environment

The directory which contains `Lyoko.sln` will be marked as `$(SolutionDir)`. For instance, the full path of `Lyoko.sln` is `C:\myrepo\Lyoko\Lyoko.sln` or `~/Lyoko/Lyoko.sln`. The varient `$(SolutionDir)` will be `C:\myrepo\Lyoko\` or `~/Lyoko/`.

`$(SolutionDir)/src` will be marked as `$(DotnetDir)`.

`$(SolutionDir)/src/ClientApp` will be marked as `$(SpaDir)`.

> Please repleace these varients to your actul environment at this step.

## Job 1. Trust SSL Certificate for Development

Please manually install and trust **one of certificates** in `$(DotnetDir)/Certificates` to **`Trusted Root Ceritification Authorities`**.

## Job 2. Restore Nuget Packages

> This job requires stable network.

> If you are using `Visual Studio` for development, you can skip this job because of automatic solution initialization.

Please launch your terminal at `$(SolutionDir)`, recommend using `Powershell Core`.

Or after lauching terminal whereever, change work directory to `$(DotnetDir)` manually with following command.

``` bash
cd $(DotnetDir)
```

Then, copy, paste and run the following command to restore the Nuget Package. 

``` bash
dotnet restore
```

Finally, wait a few seconds until completed.

## Job 3. Restore npm Packages

> This job requires stable network.

> If you are using `WebStorm` for development, you can skip this job because of automatic solution initialization.

> Recommend to use `yarn` instead of `npm`.

Change work directory to `$(SpaDir)` manually with following command.

``` bash
cd ClientApp
```

Then, run following command.

``` bash
yarn install
```

Finally, wait a few seconds until completed.

> **Tips**
>
> You could additionally run following commands to solve slow or unstable connection in using `yarn`. 
>
> ``` bash
> yarn config set registry https://registry.npm.taobao.org --global
> yarn config set sass_binary_site http://npm.taobao.org/mirrors/node-sass --global
> ```

## Job 4.

For simplification in this guidline, 



# Step 3. Build and Launch Lyoko

## Job 1. Launch Front-End Application

Launch `WebStorm` to open `$(SpaDir)`. When complete loading, click debug button at the left of `debug` within `scripts` section in `$(SpaDir)/package.json`. Or manually run following command at `$(SpaDir)`.

``` bash
yarn run debug
```

After a few seconds building, the front-end application will be launch at your browser.

## Job 2. Launch Back-End Application

Launch `Visual Studio` to load `Lyoko.sln`. When complete loading, click debug button.

After a few seconds building, the back-end application will bind with the front-end application and launch at your browser.