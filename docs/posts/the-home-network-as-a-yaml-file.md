---
date: 2026-11-12
categories:
  - Homelab
share: assets/social/the-home-network-as-a-yaml-file.png
description: "I have replaced the router and the core switch at home. All of the network is now set up from one YAML file with an Ansible playbook."
image: assets/thumbs/the-home-network-as-a-yaml-file.jpg
---

# The home network as a YAML file

I have replaced the router and the core switch at home. All of the network is now set up from one YAML file with an Ansible playbook.

<!-- more -->

Before this I had a consumer mesh router that did everything, and a switch that could only be configured from a web page. It worked, but over the years I had clicked on a lot of things in there, and I didn't know which of them were important.

I had already put the setup of the home server in a repository, so I can rebuild it from nothing. I wanted the same for the network.

The new router and core switch are both from MikroTik. The file has the devices with their fixed leases and names, and the rules. Then the playbook sends it to both boxes over their API.

```bash
ansible-playbook network.yml --check --diff     # dry run
ansible-playbook network.yml --diff
```

<svg viewBox="0 0 680 190" role="img" aria-label="The ISP box connects to the router. The router feeds the cameras over PoE and the core switch. The core switch connects the home server at 10 gigabit and the Wi-Fi access point." style="width:100%;max-width:680px;height:auto;font-family:inherit">
<g fill="none" stroke="currentColor" stroke-opacity="0.5">
<rect x="0" y="70" width="110" height="44" rx="5"/>
<rect x="390" y="12" width="140" height="44" rx="5"/>
<rect x="390" y="134" width="140" height="44" rx="5"/>
<rect x="560" y="70" width="120" height="44" rx="5"/>
<line x1="110" y1="92" x2="170" y2="92"/><line x1="290" y1="92" x2="390" y2="92"/>
<line x1="460" y1="70" x2="460" y2="56"/><line x1="460" y1="114" x2="460" y2="134"/>
<line x1="230" y1="114" x2="230" y2="156"/>
</g>
<rect x="170" y="70" width="120" height="44" rx="5" fill="#4f8cff" fill-opacity="0.25" stroke="#4f8cff"/>
<rect x="390" y="70" width="140" height="44" rx="5" fill="#4f8cff" fill-opacity="0.25" stroke="#4f8cff"/>
<line x1="530" y1="92" x2="560" y2="92" stroke="currentColor" stroke-opacity="0.5"/>
<g font-size="13" fill="currentColor" text-anchor="middle">
<text x="55" y="97">ISP box</text><text x="230" y="97">Router</text><text x="460" y="97">Core switch</text>
<text x="460" y="39">Home server, 10G</text><text x="460" y="161">Wi-Fi access point</text><text x="620" y="97">The rest</text>
<text x="230" y="174">Cameras, PoE</text>
</g>
<text x="340" y="84" font-size="11" text-anchor="middle" fill="currentColor" opacity="0.6">trunk</text>
</svg>

*The two blue boxes are set up from the file.*

## Changing the router

I was a bit nervous about this part, since you lose the connection if you make a mistake on the router you are connected through.

So I first ran the new router in a staging mode next to the old one, on its factory network. Then I could connect a laptop to it, and check that it gave out addresses, answered DNS and had internet access. The house was still using the old router. To switch over I changed one variable from `staging` to `final`, ran the playbook and moved some cables. I had planned for 15 to 30 minutes without internet.

It went well. The only problem was that the game server didn't answer from inside the house afterwards.

If you are going to do the same, I have two tips. If you keep the old router as an access point, give it a fixed address, so it can't take the address of the new one. You should also have a way to get in if the config is wrong. Both boxes still answer on their factory address if I connect a cable, and I will keep it like that until I am sure.

## Is it over-engineering?

It probably is for a network with one router, and I would have said so if someone showed me this at work. You don't need a dry run to add a DHCP lease.

But now I can see the whole network in one file, and what was changed and when. Earlier I had to remember it.
