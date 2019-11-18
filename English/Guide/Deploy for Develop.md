`Lyoko` is an cross-platform private blog system. You can develop `Lyoko` on any platforms after proper installation and configuration.

It is best to develop `Lyoko` with IDEs on Windows Platform. The following context is based on Windows Platform. For other platforms, this context could also give some guidances.

# Step 1. Set up Develop Environment

Please manually download and install following runtimes, IDEs and browser properly.

> It is best to reboot your computer after installation to continue next steps.

## Runtimes or SDKs

- [.NET Core 3.0 SDK or later](https://dotnet.microsoft.com/download)
- [Node.js 13.1.0 or later](https://nodejs.org/en/)
- [Yarn 1.19.1 or later](https://yarnpkg.com/en/docs/install)

## IDE

- [Visual Studio 2019 or later](https://visualstudio.microsoft.com/downloads/)
    - ASP.NET and Web development
    - .NET Core Cross-Platform Development
- [Webstorm 2019.2.4 or later](https://www.jetbrains.com/webstorm/)

## Browser

- [Chrome Version 78 or later](https://www.google.com/chrome/)
- [Firefox Developer Edition Version 71 or later](https://www.mozilla.org/en-US/firefox/developer/)

## Optional

After `Node.js` and `Yarn` installation, you could change their registry to solve slow and unstable connection for `npm` or `yarn`. 

> It's no need to reboot.

``` bash
npm config set registry https://registry.npm.taobao.org --global
```
or (Recommand)
``` bash
yarn config set registry https://registry.npm.taobao.org --global
```

# Step 2. Set up third party requirement


