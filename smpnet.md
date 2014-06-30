# Summary
| Component       | Responsible      | Status | Repository |
|:----------------|:-----------------|:----------------:|:---------------------|
| if_bridge       | ozaki-r & ??    | Implementing | [mpsafe-bridge-wm-vioif](http://git.io/kQaRSw) |
| if_vioif        | ozaki-r & ??    | Implementing | [mpsafe-bridge-wm-vioif](http://git.io/kQaRSw) |
| if_wm           | ozaki-r & msaitoh | Being reviewed | [mpsafe-bridge-wm-vioif](http://git.io/kQaRSw) |
| if_vmx          | hikaru  & k-nakahara |                 ||
| ifnet           | ozkai-r & ??    | Being reviewed | [mpsafe-bridge-wm-vioif](http://git.io/kQaRSw) |
| amd64 MD MSI    | k-nakahara & ?? |                 | [k-nakahara-msi-msix-proto](http://git.io/YExFkg) |
| trial MSI API   | k-nakahara & ?? |                 | [k-nakahara-msi-msix-proto](http://git.io/YExFkg) |
| MI MSI API      | dyoung?          | reviewing draft?|                       |                  |
| amd64 MD MSI-X  | k-nakahara & ?? | ongoing         |  [k-nakahara-msi-msix-proto](http://git.io/YExFkg) |
| trial MSI-X API | k-nakahara & ?? | ongoing         |  [k-nakahara-msi-msix-proto](http://git.io/YExFkg) |
| MI MSI-X API    | dyoung?          | reviewing draft?|  [k-nakahara-msi-msix-proto](http://git.io/YExFkg) |
| mii refactor   | msaitoh | |  |
| bpf    | ?? | |  |
| mbuf   | ?? | |  |
| pfil_run_hooks   | ?? | |  |
| ether ioctl   | ?? | |  |
| ether_{input,output}   | ?? | |  |

# Detail
## L2 & NICs
* if_bridge
 * Make bridge_forward softint MPSAFE
* if_vioif
 * Get rid of KERNEL_LOCK of hw intr
* if_wm
 * Get rid of KERNEL_LOCK of hw intr
* if_vmx
 * Get rid of KERNEL_LOCK of hw intr
* ifnet
 * Make if_snd MPSAFE

## MSI and MSI-X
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