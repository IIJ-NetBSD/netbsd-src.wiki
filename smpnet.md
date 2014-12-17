## Summary
| Component       | Responsible      | Status | Repository |
|:----------------|:-----------------|:----------------:|:---------------------|
| if_wm (simple MPSAFE)  | ozaki-r & msaitoh | Merged | |
| IFQ (mutex)     | ozaki-r | Merged | |
| if_bridge       | ozaki-r | Merged | |
| if_vioif        | ozaki-r | Merged | |
| if_wm (fine-grain lock) | ozaki-r | Merged | |
| if.c (ifnet_list) | ozaki-r | Implementing | [psz-ifnet](http://git.io/grvvnQ) |
| psz bridge | ozaki-r | Under review | [psz-bridge](http://git.io/nE6bTw) |
| softint intr (vioif) | ozaki-r | Under review | [softint-intr](http://git.io/dfzdQQ) |
| ifnet (if_addrlist) | ozaki-r | Pending | [ifnet-mutex](http://git.io/5u96CQ) |
| bpf             | ozaki-r | Pending | [mpsafe-bpf](http://git.io/GfGtkA) |
| if_vmx (multi queue) | hikaru  & k-nakahara | Implementing | [k-nakahara-msi-msix-proto2-test-vmx] (http://git.io/m_jfmw) |
| x86 MD MSI    | k-nakahara | Implementing | [k-nakahara-msi-msix-proto](http://git.io/YExFkg) |
| trial MSI API   | k-nakahara | Implementing | [k-nakahara-msi-msix-proto](http://git.io/YExFkg) |
| MI MSI API      | dyoung?          | reviewing draft?|  |
| x86 MD MSI-X  | k-nakahara | Implementing |  [k-nakahara-msi-msix-proto](http://git.io/YExFkg) |
| trial MSI-X API | k-nakahara | Implementing |  [k-nakahara-msi-msix-proto](http://git.io/YExFkg) |
| MI MSI-X API    | dyoung?          | reviewing draft?|  |
| IRQ affinity    | k-nakahara          | Implementing | [k-nakahara-work/irq-affinity](http://git.io/FqCLuA) |
| if_wm (multi queue) | masanobu |   | |
| mii refactor   | msaitoh | |  |
| mbuf   | | |  |
| pfil_run_hooks   | | |  |
| ether ioctl   | | |  |
| ether_{input,output}   | | |  |
| vlan   | | |  |
| ppp   | | |  |
| pppoe   | | |  |
| opencrypt   | | |  |
| netipsec   | | |  |
| carp(maybe)   | | |  |

## Detail
### L2 and some networking stuff
* if_bridge
 * Use pktqueue
 * Make bridge_forward softint MPSAFE
 * Make STP MPSAFE
* ifnet
 * Make if_snd MPSAFE
 * Protect ifnet_list and other global variables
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
* x86 MD MSI
 * x86 (amd64 and i386) MD code to support MSI
* trial MSI API
 * trial MSI API for device drivers (for operation check with if_wm and if_vmx)
* MI MSI API
 * formal MSI API for device drivers
* x86 MD MSI-X
 * x86 (amd64 and i386) MD code to support MSI-X
* trial MSI-X API
 * trial MSI-X API for device drivers (for operation check with if_wm and if_vmx)
* MI MSI-X API
 * formal MSI-X API for device drivers

##Not Planned
* L3 and above
  * rmind@ is [working on them](http://www.netbsd.org/~rmind/smpnet/)