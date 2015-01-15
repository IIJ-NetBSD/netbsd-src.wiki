## Summary
| Component       | Responsible      | Status | Repository |
|:----------------|:-----------------|:----------------:|:---------------------|
| if_wm (simple MPSAFE)  | ozaki-r & msaitoh | Merged | |
| IFQ (mutex)     | ozaki-r | Merged | |
| if_bridge       | ozaki-r | Merged | |
| if_vioif        | ozaki-r | Merged | |
| if_wm (fine-grain lock) | ozaki-r | Merged | |
| psz bridge | ozaki-r | Merged | |
| softint intr (vioif) | ozaki-r | Merged | |
| if.c (ifnet_list) | ozaki-r | Implementing | [psz-ifnet](http://git.io/grvvnQ) |
| ifnet (if_addrlist) | ozaki-r | Pending | [ifnet-mutex](http://git.io/5u96CQ) |
| ifnet (Tx multi queue interface) | knakahara | Implementing | [k-nakahara-msi-msix-proto2-test-wm](http://git.io/MxFDzw) |
| bpf             | ozaki-r | Pending | [mpsafe-bpf](http://git.io/GfGtkA) |
| if_vmx (Tx multi queue) | hikaru & knakahara | Pending | [k-nakahara-msi-msix-proto2-test-vmx] (http://git.io/m_jfmw) |
| if_vmx (Rx multi queue) | hikaru | Implemented | [k-nakahara-msi-msix-proto2-test-vmx] (http://git.io/m_jfmw) |
| x86 MD MSI    | knakahara | Implementing | [k-nakahara-msi-msix-proto2](http://git.io/ns-uMA) |
| trial MSI API   | knakahara | Implementing | [k-nakahara-msi-msix-proto2](http://git.io/ns-uMA) |
| MI MSI API      | dyoung?          | reviewing draft?|  |
| x86 MD MSI-X  | knakahara | Implementing |  [k-nakahara-msi-msix-proto2](http://git.io/ns-uMA) |
| trial MSI-X API | knakahara | Implementing |  [k-nakahara-msi-msix-proto2](http://git.io/ns-uMA) |
| MI MSI-X API    | dyoung?          | reviewing draft?|  |
| IRQ affinity    | knakahara          | Implemented | [rfc/irq-affinity3](http://git.io/a-8Maw) |
| if_wm (Tx multi queue) | msaitoh & knakahara | Implemented | [k-nakahara-msi-msix-proto2-test-wm](http://git.io/MxFDzw) |
| if_wm (Rx multi queue) | msaitoh & knakahara | Implemented | [k-nakahara-msi-msix-proto2-test-wm](http://git.io/MxFDzw) |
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
 * Use pserialize
* ifnet
 * Make if_snd MPSAFE using pserialize
 * Protect ifnet_list and other global variables
 * Tx multi queue interface for device drivers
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
 * softint-based interrupt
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

##Future work
* L3 and above
  * rmind@ is [working on them](http://www.netbsd.org/~rmind/smpnet/)