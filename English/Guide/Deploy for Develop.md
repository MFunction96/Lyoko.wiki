`Lyoko` is an cross-platform private blog system. You can develop `Lyoko` on any platforms after proper installation and configuration.

It is best to develop `Lyoko` with IDEs on Windows Platform. The following context is based on Windows Platform. For other platforms, this context could also give some guidances.

# Step 1. Set up Develop Environment

Please manually download and install following runtimes, IDEs, browser and third-party components properly.

> Recommend to install **latest stable** version with **default** configuration.

> It is best to reboot your computer after installation to continue next steps.

## Runtimes or SDKs

- [.NET Core 3.1 SDK][.NET Core Link]
- [Node.js 12.18 LTS channel][Node.js Link]

[.NET Core Link]: https://dotnet.microsoft.com/download
[Node.js Link]: https://nodejs.org/en/

### ~~Additional Requirements on ARM~~
- ~~GNU/C++ Toolchains 8.3.0 or later~~
- ~~Python 2.7 or later~~

## Browser

- [Chrome Version 83][Chrome Link] or [Firefox Developer Edition Version 78][Firefox Link]

[Chrome Link]: https://www.google.com/chrome/
[Firefox Link]: https://www.mozilla.org/en-US/firefox/developer/

## IDEs

- [Visual Studio 2019][Viusal Studio Link]
    - ASP.NET and Web development
    - .NET Core Cross-Platform Development
- [Webstorm 2020.1.2][Webstorm Link]

[Viusal Studio Link]: https://visualstudio.microsoft.com/downloads/
[Webstorm Link]: https://www.jetbrains.com/webstorm/

## Database and Cache

- [MariaDB 10.4.13 or later][MariaDB Link]
- [Redis 6.0.5][Redis Link]

[MariaDB Link]: https://downloads.mariadb.org/mariadb/10.4.13/
[Redis Link]: https://redis.io/download

## IDE Addon (Optional)

- [Resharper 2020.1 or later][Resharper Link]

[Resharper Link]: https://www.jetbrains.com/resharper/

## Data Management Tool (Optional)

- [HeidiSQL][HeidiSQL Link]

[HeidiSQL Link]: https://www.heidisql.com/download.php

## Terminal (Optional)

- [Powershell Core 7][Powershell Core Link]

[Powershell Core Link]: https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell

# Step 2. Configure Environment

The path to the directory which contains `Lyoko.sln` will be marked as `${SolutionDir}`. 

> For instance, the full path of `Lyoko.sln` is `C:\myrepo\Lyoko\Lyoko.sln` or `~/Lyoko/Lyoko.sln`. The varient `${SolutionDir}` will be `C:\myrepo\Lyoko\` or `~/Lyoko/`.

`${SolutionDir}/src` will be marked as `${DotnetDir}`.

`${SolutionDir}/src/ClientApp` will be marked as `${SpaDir}`.

> Please repleace these varients to your actul environment at this step.

## Job 1. Trust SSL Certificate for Development

Please manually install and trust **one of certificates** in `${DotnetDir}/Certificates` to **`Trusted Root Ceritification Authorities`**.

## Job 2. Restore Nuget Packages

> This job requires stable network.

> **If you are using `Visual Studio` for development, you can skip this job because of automatic solution initialization.**

Please launch your terminal at `${SolutionDir}`, recommend using `Powershell Core`.

Or after lauching terminal whereever, change work directory to `${DotnetDir}` manually with following command then restore the Nuget Package. 

``` bash
cd ${DotnetDir}
dotnet restore
```

Wait a few seconds until completed.

## Job 3. Install `yarn` via `npm`

> This job requires stable network.

> **If you are using `WebStorm` for development, you can skip this job because of automatic solution initialization.**

We use `yarn` as package manager rather than `npm`. Please install `yarn` globally via npm.

``` bash
npm install --global yarn
```

Wait a few seconds until completed.

> **Tips**
>
> You could additionally run following commands to solve slow or unstable connection in using `yarn`. 
>
> ``` bash
> npm config set registry https://registry.npm.taobao.org --global
> ```

## Job 4. Restore `npm` Packages

> This job requires stable network.

> **If you are using `WebStorm` for development, you can skip this job because of automatic solution initialization.**

Change work directory to `${SpaDir}` manually with following command.

``` bash
cd ${SpaDir}
yarn install
```

Wait a few seconds until completed.

> **Tips**
>
> You could additionally run following commands to solve slow or unstable connection in using `yarn`. 
>
> ``` bash
> yarn config set registry https://registry.npm.taobao.org --global
> yarn config set sass_binary_site http://npm.taobao.org/mirrors/node-sass --global
> ```

## ~~Job 5. Initialize Database and Cache~~

~~This part is still in progress.~~

# Step 3. Build and Launch Lyoko

## Job 1. Launch Front-End Application

Launch `WebStorm` to open `${SpaDir}`. When complete loading, click debug button at the left of `debug` within `scripts` section in `${SpaDir}/package.json`. Or manually run following command at `${SpaDir}`.

``` bash
yarn run debug
```

After a few seconds building, the front-end application will be launch at your browser.

## Job 2. Launch Back-End Application

Launch `Visual Studio` to load `Lyoko.sln`. When complete loading, click debug button.

After a few seconds building, the back-end application will bind with the front-end application and launch at your browser.