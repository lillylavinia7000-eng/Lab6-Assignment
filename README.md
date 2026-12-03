Overview:
- Design, deploy, and verify Hub-and-Spoke WireGuard VPN using ContainerLab.
- Configure a single WireGuard interface on the central hub with multiple peers and esbalish tunnels from both remote Spokes (Branch East and Branch West).

Topology:
- HQ
- Branch East
- Branch West
- Tunnels
- Public WAN

Deploy: 
- Open code via VS Code (Or ContainerLab, though VS Code is usually preferred)
  - For VS Code, right click on the file in the running labs section and under "Undeployed Local Labs", right click on the lab6, then click "Apply Topology". It should run in a few minutes
- For ContainerLab, make sure you are in the Network-Design directory, then use "sudo containerlab deploy -t lab.clab.yml". It will start the topology. To destroy it, use "sudo containerlab destroy -t lab.clab.yml". It will destroy the instance.
