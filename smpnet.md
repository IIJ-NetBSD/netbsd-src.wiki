## Ongoing and remaining tasks
| Component       | Status | Memo |
|:----------------|:-----------------|:-----------------|
| if_vmx (Tx multi queue) | Pending | [k-nakahara-msi-msix-proto2-test-vmx] (http://git.io/m_jfmw) |
| if_vmx (Rx multi queue) | Implemented | [k-nakahara-msi-msix-proto2-test-vmx] (http://git.io/m_jfmw) |
| ifnet | Ongoing | |
| ifnet (if_addrlist) | Suspended | [ifnet-mutex](http://git.io/5u96CQ) |
| Routing table | Ongoing |  |
| bpf             | Suspended | [mpsafe-bpf](http://git.io/GfGtkA) |
| gif | Ongoing | |
| Multiqueue support for vioif | | |
| if_wm (advanced Tx multi queue) | | |
| Refactoring mii |  |  |
| vlan   | | |
| mbuf   | | |
| pfil_run_hooks   | | |
| ether ioctl   | | |
| ether_{input,output}   | | |
| pppoe   | | |
| opencrypt   | | |
| netipsec   | | |

## Finished tasks
* x86 MD MSI/MSI-X
 * x86 (amd64 and i386) MD code to support MSI/MSI-X
 * Unify establish, disestablish, and release APIs for INTx, MSI, and MSI-X
 * Unify alloc API for INTx, MSI, and MSI-X
* MI MSI/MSI-X API
 * Formal MSI/MSI-X API for device drivers
* Interrupt affinity
  * Support in amd64/i386
* if_bridge
  * MP-safe now
  * Forward frames in parallel by default
* if_wm
  * Use MSI/MSI-X
  * MP-safe now
  * Utilize hardware TX/RX multi-queues
  * Run in parallel between hardware queues if NET_MPSAFE enabled
* Interface (ifnet)
  * MP-safe IFQ (if_snd) by mutex
  * MP-safe ifnet_list by psz and psref
  * TX multi-queue API for device drivers
  * softint-based if_input
    * Any RX processing above if_input run in softint
* if_vioif
  * Use MSI-X
  * MP-safe by mutex
  * Run TX/RX processing in parallel if NET_MPSAFE enabled
* Routing table
  * Separate L2 next-hop caches from the routing table
* Next-hop caches (ARP/NDP)
  * MP-safe cache operation

##See also
* http://www.netbsd.org/~rmind/smpnet/
* http://www.netbsd.org/~matt/smpnet.html
* http://wiki.netbsd.org/projects/project/smp_networking/