## Summary
| Component       | Responsible      | Status | Repository |
|:----------------|:-----------------|:----------------:|:---------------------|
| if_bridge       | ozaki-r & ??    | Implementing | [mpsafe-bridge-wm-vioif](http://git.io/kQaRSw) |
| if_vioif        | ozaki-r & ??    | Implementing | [mpsafe-bridge-wm-vioif](http://git.io/kQaRSw) |
| if_wm           | ozaki-r & msaitoh | Under review | [mpsafe-bridge-wm-vioif](http://git.io/kQaRSw) |
| if_vmx          | hikaru  & k-nakahara |                 ||
| ifq             | ozkai-r & ??    | Under review | [mpsafe-bridge-wm-vioif](http://git.io/kQaRSw) |
| amd64 MD MSI    | k-nakahara & ?? | Implementing | [k-nakahara-msi-msix-proto](http://git.io/YExFkg) |
| trial MSI API   | k-nakahara & ?? | Implementing | [k-nakahara-msi-msix-proto](http://git.io/YExFkg) |
| MI MSI API      | dyoung?          | reviewing draft?|  |
| amd64 MD MSI-X  | k-nakahara & ?? | Implementing |  [k-nakahara-msi-msix-proto](http://git.io/YExFkg) |
| trial MSI-X API | k-nakahara & ?? | Implementing |  [k-nakahara-msi-msix-proto](http://git.io/YExFkg) |
| MI MSI-X API    | dyoung?          | reviewing draft?|  |
| mii refactor   | msaitoh | |  |
| bpf    | ?? | |  |
| mbuf   | ?? | |  |
| pfil_run_hooks   | ?? | |  |
| ether ioctl   | ?? | |  |
| ether_{input,output}   | ?? | |  |
| vlan   | ?? | |  |
| ppp   | ?? | |  |
| pppoe   | ?? | |  |
| opencrypt   | ?? | |  |
| netipsec   | ?? | |  |
| carp(maybe)   | ?? | |  |

## Detail
### L2 and some networking stuff
* if_bridge
 * Use pktqueue
 * Make bridge_forward softint MPSAFE
 * Make STP MPSAFE
* ifnet
 * Make if_snd MPSAFE
* ether_*
* bpf
* mbuf
* pfil_run_hooks
* ether ioctl
* ether_{input,output}
* ppp
* pppoe
* carp(maybe)

### NICs
* if_vioif
 * Get rid of KERNEL_LOCK of hw intr
* if_wm
 * Make tx/rx and hwintr MPSAFE
 * Make callouts MPSAFE
 * Reduce splnet
 * Fine-grain locking
* if_vmx
 * Get rid of KERNEL_LOCK of hw intr
* mii

### MSI and MSI-X
* amd64 MD MSI
 * amd64 MD code to support MSI
* trial MSI API
 * trial MSI API for device drivers (for operation check with if_wm and if_vmx)
* MI MSI API
 * formal MSI API for device drivers
* amd64 MD MSI-X
 * amd64 MD code to support MSI-X
* trial MSI-X API
 * trial MSI-X API for device drivers (for operation check with if_wm and if_vmx)
* MI MSI-X API
 * formal MSI-X API for device drivers

##Not Planned
* L3 and above
  * rmind@ is [working on them](http://www.netbsd.org/~rmind/smpnet/)