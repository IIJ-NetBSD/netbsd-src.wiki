# L2 and NICs

| Component  | Responsible  | Status  |Detail |
|:-----------|:-------------|:-------:|:------|
| if_bridge  |ozaki-r & ??? | ongoing | Make bridge_forward softint MPSAFE |
| if_vioif   |ozaki-r & ??? | ongoing | Get rid of KERNEL_LOCK of hw intr  |
| if_wm      |ozaki-r & ??? | ongoing | Get rid of KERNEL_LOCK of hw intr  |
| ifnet      |ozkai-r & ??? | ongoing | Make if_snd MPSAFE |

# MSI and MSI-X
| Component  | Responsible  | Status  |Detail |
|:-----------|:-------------|:-------:|:------|
| amd64 MD MSI |k-nakahara & ??? | ongoing | amd64 MD code to support MSI |
| trial MSI API |k-nakahara & ??? | ongoing | trial MSI API for device drivers (for operation check with if_wm and if_vmx) |
| MI MSI API  |dyoung? | reviewing draft? | formal MSI API for device drivers |
| amd64 MD MSI-X |k-nakahara & ??? | ongoing | amd64 MD code to support MSI-X |
| trial MSI-X API  |k-nakahara & ??? | ongoing | trial MSI-X API for device drivers (for operation check with if_wm and if_vmx) |
| MI MSI-X API  |dyoung? | reviewing draft? | formal MSI-X API for device drivers |