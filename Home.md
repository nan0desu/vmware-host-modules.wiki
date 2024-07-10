Hi. This is fork of @mkubecek vmware-host-modules, created with the goal of running a related product under modern kernels. Unfortunately, the vendor never developed module code in the spirit of FOSS (otherwise its modules would have already been in the mainline). I hardly have much time for support, and supporting proprietary software doesn't seem very interesting to me. I recommend taking a look at modern open source solutions such as libvirt, qemu and crossvm. But, anyway, patches, PRs and links to kernel doc are welcome. :)


Getting sources(6.9.7+ kernels):
```sh
git clone -b tmp/workstation-17.5.2-k6.9-sharishth https://github.com/nan0desu/vmware-host-modules.git 
cd vmware-host-modules
```

Getting sources(6.9.1 and around):
```sh
git clone -b tmp/workstation-17.5.2-k6.9.1 https://github.com/nan0desu/vmware-host-modules.git 
cd vmware-host-modules
```

Compiling in the old-fashioned way:
```sh
make
sudo make install
```

Providing tarballs to vmware's tool:
```sh
make tarballs && sudo cp -v vmmon.tar vmnet.tar /usr/lib/vmware/modules/source/ && sudo vmware-modconfig --console --install-all
```

Adding to DKMS(don't forget to checkout suitable branch for your kernel):
```sh 
git rev-list master..dkms | git cherry-pick --no-commit --stdin
sudo dkms add .
```
