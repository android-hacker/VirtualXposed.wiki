VirtualXposed support Google Service by [microG](https://github.com/microg), you can run apps which needs Google service in it now.(such as YouTube).

You can install/remove Google service by VirtualXposed itself, in Settings -> Advance Settings -> Install/Remove Google service.If it fails, then you can install/remove it manually, here are the steps:

## install gms core

Go to microG's [download site](https://microg.org/download.html), download **the latest** `Services Core` and add it to VirtualXposed.

Attention: please download **the latest version**, the stable version may not work.

## install gsf

Go to microG's [download site](https://microg.org/download.html), download `Services Framework Proxy` and add it to VirtualXposed.

## install fake store

Go to microG's [download site](https://microg.org/download.html), download `Store (FakeStore release)` and add it to VirtualXposed.

## install FakeGApps2

Go to FakeGApps2's [release page](https://github.com/thermatk/FakeGApps/releases), download the latest FakeGApps and add it to VirtualXposed.

FakeGApps is a Xposed module, you can alse download it from Xposed Installer's download repo in VirtualXposed.

## enable FakeGApps in Xposed

FakeGApps is a Xposed module, you must enable it in Xposed Installer's module fragment.

That's all, enjoy it :)