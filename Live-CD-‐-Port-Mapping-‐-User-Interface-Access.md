The Web user interface (Web UI) is available on port `13000` for the Live CD.

This typically means accessing the Web UI in your Web browser at http://localhost:13000 or `http://ipaddress_of_my_vm:13000`.

### Port Mapping Instructions

Depending on your virtualization solution network settings (NAT, Bridge networking, etc.), you may need to map or forward port `13000` to your local machine.
- [Instructions for QEMU or KVM](https://stackoverflow.com/questions/67518330/how-can-we-forward-a-port-to-qemu-which-has-a-server-on-the-port-already-running)
- [Instructions for Virtualbox](https://www.howtogeek.com/122641/how-to-forward-ports-to-a-virtual-machine-and-use-it-as-a-server/)
- [Instructions for VmWare](https://communities.vmware.com/t5/VMware-Workstation-Pro/Port-forwarding-from-host-to-guest/td-p/910197)
- [Instructions for Hyper-V](https://superuser.com/questions/1445288/port-forwarding-with-hyper-v-virtual-machine-on-windows-10)
- [Instructions for  Parallels](https://kb.parallels.com/en/124718) 

The configuration should be fairly similar for [other virtualization software options](https://en.wikipedia.org/wiki/Comparison_of_platform_virtualization_software) not listed above.

### Web UI Screenshot

If all goes well, you should see the Web UI at http://localhost:13000 or `http://ipaddress_of_my_vm:13000`.

In the screenshot below, the Web UI is accessed from a `Mac OS` host and the Live CD is running inside `QEMU`.

![entrusted_web_ui](https://github.com/rimerosolutions/entrusted/assets/5206067/82532fbe-9c76-461e-9498-b611fd2756aa)




