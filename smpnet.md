# L2 and NICs
## Summary
| Component       | Responsible      | Design status   | Implementation status | Reveiw status    |
|:----------------|:-----------------|:----------------|:---------------------:|:-----------------|
| if_bridge       | ozaki-r & ???    | ongoing         | ongoing               |                  |
| if_vioif        | ozaki-r & ???    | ongoing         | ongoing               |                  |
| if_wm           | ozaki-r & msaitoh | ongoing         | ongoing               |                  |
| if_vmx          | hikaru  & k-nakahara |                 |                       |                  |
| ifnet           | ozkai-r & ???    | ongoing         | ongoing               |                  |

## Detail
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

# MSI and MSI-X
## Summary
| Component       | Responsible      | Design status   | Implementation status | Reveiw status    |
|:----------------|:-----------------|:----------------|:---------------------:|:-----------------|
| amd64 MD MSI    | k-nakahara & ??? | ongoing         | ongoing               |                  |
| trial MSI API   | k-nakahara & ??? | ongoing         | ongoing               |                  |
| MI MSI API      | dyoung?          | reviewing draft?| -                     | -                |
| amd64 MD MSI-X  | k-nakahara & ??? | ongoing         | ongoing               |                  |
| trial MSI-X API | k-nakahara & ??? | ongoing         | ongoing               |                  |
| MI MSI-X API    | dyoung?          | reviewing draft?| -                     | -                |

## Detail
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