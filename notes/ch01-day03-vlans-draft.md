# Ch 1 · Day 3 (pp 8-13): VLANs, access and trunk ports — rough draft

_Streamed 2026-10-14. First draft, my own words; questions still to answer and refine._

- What is VLAN?
A virtual local area network is a single area/broadcast domain that only carries traffic for local devices. The diameter of single area can differ how we set the boundaries. An enterpise can call their single site's network a local area network or one specific broadcast domain i.e. VLAN a local area network 1 and other vlan local area network 2.

The VLAN is used to virtually divide a single area into two or more networks. The concenpt of VLAN is to divide the network into different segment.

- Why we need VLAN?
Many reason, common cases are security: seperating traffic from one VLAN to another

- 802.1Q Standard?
    - TPID?
    - PCP
    - DEI?
    - VLAN ID?
- VLAN Range
    - VLAN 0
    - VLAN 1
    - Which VLANs are inlcuded in normal range?
    - What are reserved VLANs?
    - Which VLANs are included in extended VLAN?
- What are three sections of "show vlan" command?
- VLAN keywords?
    - brief?
    - summary?
    - id?
    - name?
- What is a Access Port?
- What is a Trunk Port?
- What is a Native VLAN?
- What is traffic engineering, explain how can we restrict traffic for certain VLANs crossing from one switch to another?
