<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&color=0:F59E0B,100:0F1B3D&height=230&section=header&text=BGP%20Multihoming%20%26%20Path%20Control&fontSize=44&fontColor=ffffff&desc=eBGP%20%7C%20Local-Preference%20%7C%20AS-Path%20Prepend%20%7C%20Route-Leak%20Protection%20%7C%20MD5&descSize=18&descAlignY=65)

![Cisco CML](https://img.shields.io/badge/Cisco%20CML-DevNet%20Sandbox-049FD9?style=for-the-badge&logo=cisco&logoColor=white)
![IOSv](https://img.shields.io/badge/Routers-4%20x%20IOSv-1B2A5C?style=for-the-badge&logo=cisco&logoColor=white)
![BGP](https://img.shields.io/badge/BGP-eBGP%20only-F59E0B?style=for-the-badge)
![AS](https://img.shields.io/badge/AS-100%20%7C%20200%20%7C%20300%20%7C%20400-2E7D32?style=for-the-badge)
![Policy](https://img.shields.io/badge/Policy-Local--Pref%20%2B%20Prepend-6A1B9A?style=for-the-badge)
![Security](https://img.shields.io/badge/Security-Prefix--list%20%2B%20MD5-C62828?style=for-the-badge)
![Evidence](https://img.shields.io/badge/Evidence-Before%20%2F%20After%20%2B%20Logs-F57C00?style=for-the-badge)

**A small company with two Internet providers, built from nothing and proven with tests.**
Every phase has a before test, an after test and, where the router writes one, a log line.

</div>

---

## 01 · 🧭 Network design
![NETWORK DESIGN](https://img.shields.io/badge/NETWORK_DESIGN-F59E0B?style=for-the-badge)

A small company (ENT) buys Internet from two providers (ISP-A and ISP-B). Both providers connect to the rest of the Internet (INTERNET). Each company has one router and one AS number, so every session in the lab is **eBGP**. There is no OSPF and no iBGP.

The lab answers four questions:

1. How do routers of different companies share routes?
2. How does ENT choose which provider carries its traffic **out**, and which one carries the traffic **back in**?
3. What happens when a link fails?
4. How does ENT make sure it never becomes a road between the two providers (a **route leak**)?

```
                         ISP-A (AS 200)
                    Gi0/0             Gi0/1
                 10.0.12.2           10.0.24.1
                    /                     \
              10.0.12.0/30            10.0.24.0/30
                  /                         \
              10.0.12.1                  10.0.24.2
              Gi0/0                         Gi0/0
 ENT (AS 100)                                      INTERNET (AS 400)
 198.51.100.0/24                                   203.0.113.0/24
              Gi0/1                         Gi0/1
              10.0.13.1                  10.0.34.2
                  \                         /
              10.0.13.0/30            10.0.34.0/30
                    \                     /
                 10.0.13.2           10.0.34.1
                    Gi0/0             Gi0/1
                         ISP-B (AS 300)
```

| Router | AS | Role | Loopback0 (router ID) | Own network |
|---|---|---|---|---|
| ENT | 100 | The enterprise (customer) | 10.255.0.1/32 | 198.51.100.0/24 (Loopback100) |
| ISP-A | 200 | Provider A | 10.255.0.2/32 | none |
| ISP-B | 300 | Provider B | 10.255.0.3/32 | none |
| INTERNET | 400 | Stands for the rest of the Internet | 10.255.0.4/32 | 203.0.113.0/24 (Loopback100) |

| Link | One end | Other end | Subnet |
|---|---|---|---|
| 1 | ENT Gi0/0 `10.0.12.1` | ISP-A Gi0/0 `10.0.12.2` | 10.0.12.0/30 |
| 2 | ENT Gi0/1 `10.0.13.1` | ISP-B Gi0/0 `10.0.13.2` | 10.0.13.0/30 |
| 3 | ISP-A Gi0/1 `10.0.24.1` | INTERNET Gi0/0 `10.0.24.2` | 10.0.24.0/30 |
| 4 | ISP-B Gi0/1 `10.0.34.1` | INTERNET Gi0/1 `10.0.34.2` | 10.0.34.0/30 |

Rule to remember: the two digits in the subnet are the two router numbers (ENT is 1, ISP-A is 2, ISP-B is 3, INTERNET is 4), and the lower-numbered router gets `.1`.

The test networks are documentation ranges: ENT owns `198.51.100.0/24` and INTERNET owns `203.0.113.0/24`. Every end-to-end test runs from `198.51.100.1` to `203.0.113.1`, or the other way round.

<p align="center">
<img src="images/01-topology.png" width="900"><br>
<em>Figure 01 - Topology in CML: ENT on the left, ISP-A on top, ISP-B at the bottom and INTERNET on the right. Each cable shows its two interface names and its /30 subnet.</em>
</p>

---

## 02 · 🔌 Underlay
![UNDERLAY](https://img.shields.io/badge/UNDERLAY-0A66C2?style=for-the-badge)

BGP does not find its neighbours by itself. Each router must be told the neighbour's address, so the first job is to prove that every cable and address works before any BGP is typed.

Before the configuration, every interface on a new IOSv router was `unassigned` and `administratively down`. The configuration then gave each router its hostname, its link addresses, `Loopback0` and, on ENT and INTERNET, `Loopback100`. This is the ENT part:

```
hostname ENT
no ip domain-lookup
interface GigabitEthernet0/0
 description To ISP-A
 ip address 10.0.12.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/1
 description To ISP-B
 ip address 10.0.13.1 255.255.255.252
 no shutdown
interface Loopback0
 ip address 10.255.0.1 255.255.255.255
interface Loopback100
 ip address 198.51.100.1 255.255.255.0
```

<p align="center">
<img src="images/02-underlay-interfaces-and-ping.png" width="900"><br>
<em>Figure 02 - ENT: all four interfaces are up and up, and both neighbours answer a ping (80 percent, 4 of 5: the first packet is lost while the router learns the neighbour's MAC address, which is normal). The other three routers were pinged from both sides of each link in the same way.</em>
</p>

---

## 03 · 🤝 eBGP basics
![EBGP BASICS](https://img.shields.io/badge/EBGP_BASICS-2E7D32?style=for-the-badge)

Each cable gets one BGP session. Each router names its **neighbour's** address and the neighbour's AS. Sessions use the link addresses, not the loopbacks, because both routers sit on the same cable. ENT and INTERNET also announce the network they own.

```
router bgp 100
 bgp router-id 10.255.0.1
 neighbor 10.0.12.2 remote-as 200
 neighbor 10.0.13.2 remote-as 300
 network 198.51.100.0 mask 255.255.255.0
```

A session is only useful when the last column of `show ip bgp summary` (`State/PfxRcd`) is a **number**. A word such as `Idle` or `Active` means the session is not up.

<p align="center">
<img src="images/03-ebgp-sessions-internet.png" width="900"><br>
<em>Figure 03 - INTERNET: both neighbours (10.0.24.1 in AS 200 and 10.0.34.1 in AS 300) show 1 prefix received, and the ping from 203.0.113.1 to 198.51.100.1 gets 5 of 5.</em>
</p>

<p align="center">
<img src="images/04-ebgp-end-to-end-ping.png" width="900"><br>
<em>Figure 04 - ENT: its own 198.51.100.0 shows next hop 0.0.0.0 and weight 32768, and 203.0.113.0 is learned from both providers. The ping from 198.51.100.1 to 203.0.113.1 gets 5 of 5. The blank Network column on the last line means "same network as the line above".</em>
</p>

### Reading the BGP table

| Mark or column | Meaning |
|---|---|
| `*` | The path is valid |
| `>` | The best path, the one the router uses |
| `i` at the end | Origin IGP: the route was announced with a `network` line |
| Next Hop | The neighbour address the router sends traffic to |
| Metric | A hint from the neighbour, 0 in this lab |
| LocPrf | Local preference. Empty means the default, 100 |
| Weight | Only inside this router: 32768 = created here, 0 = learned from a neighbour |
| Path | The AS numbers the route crossed, nearest first |

When two paths look equal, BGP walks down this list and stops at the first difference:

| Step | BGP prefers | Used in this lab |
|---|---|---|
| 1 | Highest weight | not used |
| 2 | Highest local preference | Section 04 |
| 3 | Route created on this router | not used |
| 4 | Shortest AS path | Section 05 |
| 5 | Lowest origin code | not used |
| 6 | Lowest MED | not used |
| 7 | eBGP over iBGP | not used |
| 8 | Lowest IGP cost to the next hop | not used |
| 9 | Oldest eBGP path | Figures 05 and 06 |
| 10 | Lowest router ID | not needed |
| 11 | Lowest neighbour address | not needed |

<p align="center">
<img src="images/05-bgp-table-two-paths-and-traceroute.png" width="900"><br>
<em>Figure 05 - ENT with no policy yet: two paths to 203.0.113.0/24, <code>300 400</code> from 10.0.13.2 (ISP-B) and <code>200 400</code> from 10.0.12.2 (ISP-A), both with local preference 100. The ISP-A path is marked best and the traceroute goes 10.0.12.2, then 10.0.24.2.</em>
</p>

With nothing configured, ISP-A wins by timing and not by a decision. Section 04 shows this.

---

## 04 · 🚦 Outbound path control
![OUTBOUND](https://img.shields.io/badge/OUTBOUND_PATH_CONTROL-F57C00?style=for-the-badge)

**Local preference** is a number a BGP router puts on each route it learns. The highest number wins, and it is checked before the AS path length. It works like priority in HSRP or VRRP, and it also starts at 100. It stays inside the company (AS 100), so it controls only the traffic that **leaves** ENT.

The lab shows the problem first. The ENT to ISP-A cable was shut and opened again, which made the ISP-A path the newest one. ISP-B then became best, because BGP prefers the oldest path when everything above it is equal. The router IDs did not change in that test, so the age is what decided.

<p align="center">
<img src="images/06-oldest-path-wins-before.png" width="900"><br>
<em>Figure 06 - Before the policy: the ISP-A session has been up 18 seconds and the ISP-B session 5 hours 39 minutes. The ISP-B path (<code>300 400</code>) is best, and both paths still show local preference 100.</em>
</p>

The fix is a route-map on ENT that gives everything learned from ISP-A local preference 200:

```
route-map PREFER-ISP-A permit 10
 set local-preference 200
router bgp 100
 neighbor 10.0.12.2 route-map PREFER-ISP-A in
```

`in` means "apply it to routes received from this neighbour". `clear ip bgp 10.0.12.2 soft in` applied it without dropping the session.

<p align="center">
<img src="images/07-local-pref-200-best-path.png" width="900"><br>
<em>Figure 07 - After the policy: the ISP-A path (<code>200 400</code>) shows LocPrf 200 and the best mark, and the traceroute goes through 10.0.12.2 (ISP-A) to 10.0.24.2.</em>
</p>

Then the ENT to ISP-A cable was shut to test a failure:

<p align="center">
<img src="images/08-failover-to-isp-b.png" width="900"><br>
<em>Figure 08 - Link failure: only one path to 203.0.113.0 is left, <code>300 400</code> through 10.0.13.2 (ISP-B), and the traceroute now goes 10.0.13.2, then 10.0.34.2. The traffic moved to ISP-B by itself.</em>
</p>

When the cable came back, ISP-A was again the newest path, which is the same timing that made ISP-B win in Figure 06:

<p align="center">
<img src="images/09-failback-keeps-isp-a.png" width="900"><br>
<em>Figure 09 - After the cable came back: the log shows the ISP-A session reset once (Connection Collision Resolution) and come up again. The ISP-A path (local preference 200) is best again, and the ISP-B path (local preference 100) is second. A decision now wins, not timing.</em>
</p>

| Test | Result | Figure |
|---|---|---|
| Best path before the policy | ISP-B, only because it is older | 06 |
| Best path after the policy | ISP-A, local preference 200 | 07 |
| ENT to ISP-A link shut | Traffic goes through ISP-B | 08 |
| Link restored | ISP-A is best again | 09 |

---

## 05 · 📥 Inbound path control
![INBOUND](https://img.shields.io/badge/INBOUND_PATH_CONTROL-6A1B9A?style=for-the-badge)

ENT cannot tell INTERNET what to do. All it can change is **what it says** about its network. INTERNET prefers the **shorter** AS path, so ENT adds its own AS number extra times in front of the path it sends to ISP-B. This is called **prepending**. The ISP-B path then looks longer, and INTERNET sends the traffic back through ISP-A.

Before the change, the traffic was uneven: ENT sent it out through ISP-A, but the replies came back through ISP-B.

<p align="center">
<img src="images/10-inbound-before-prepend.png" width="900"><br>
<em>Figure 10 - INTERNET before the change: two equal-length paths to 198.51.100.0/24 (<code>200 100</code> and <code>300 100</code>). The ISP-B path is best, and the traceroute from 203.0.113.1 goes 10.0.34.1 (ISP-B), then 10.0.13.1.</em>
</p>

```
route-map PREPEND-TO-ISP-B permit 10
 set as-path prepend 100 100
router bgp 100
 neighbor 10.0.13.2 route-map PREPEND-TO-ISP-B out
```

`out` means "apply it to routes sent to this neighbour". `clear ip bgp 10.0.13.2 soft out` sent the routes again.

<p align="center">
<img src="images/11-inbound-after-prepend.png" width="900"><br>
<em>Figure 11 - INTERNET after the change: the ISP-B path now reads <code>300 100 100 100</code>, the ISP-A path (<code>200 100</code>) is best, and the traceroute goes 10.0.24.1 (ISP-A), then 10.0.12.1.</em>
</p>

Prepending makes a path less attractive. It does not remove it, so the ISP-B path stays in the table as a backup.

---

## 06 · 🛡️ Route-leak protection
![ROUTE LEAK](https://img.shields.io/badge/ROUTE_LEAK_PROTECTION-C62828?style=for-the-badge)

A **route leak** happens when a customer passes routes learned from one provider on to another provider. The second provider then sees the customer as a road to the first one, and traffic that belongs on the big providers' links starts to flow through the small company. A customer must announce **only its own networks**.

BGP does not know this rule. By default a router sends its best routes to every neighbour, so ENT was also sending INTERNET's network (203.0.113.0/24) to ISP-B.

**Before.** To make the leak matter, the ISP-B to INTERNET link was shut, so ISP-B lost its own way to INTERNET's network:

<p align="center">
<img src="images/12-route-leak-before.png" width="900"><br>
<em>Figure 12 - ISP-B before the fix: the session to INTERNET (10.0.34.2) is Idle, and ENT (10.0.13.1) sent 2 prefixes. ISP-B now has 203.0.113.0 through ENT with the path <code>100 100 100 200 400</code>. That is the route leak.</em>
</p>

The path shows `100 100 100` because the prepend from Section 05 applies to **every** route ENT sends to ISP-B, including the leaked one. The same route was also in ISP-B's routing table (`show ip route 203.0.113.0`, 5 AS hops), and `show ip bgp neighbors 10.0.13.2 advertised-routes` on ENT listed two networks. These two checks were made in the console and are not shown as figures.

**The fix.** An outbound prefix-list on ENT, for both providers. A prefix-list ends with a hidden `deny`, so every network that is not on the list is blocked:

```
ip prefix-list ONLY-OWN-NETWORK seq 5 permit 198.51.100.0/24
router bgp 100
 neighbor 10.0.12.2 prefix-list ONLY-OWN-NETWORK out
 neighbor 10.0.13.2 prefix-list ONLY-OWN-NETWORK out
```

The prefix-list and the Section 05 route-map work together on the ISP-B neighbour: the list filters, and the route-map still prepends the one network that is allowed through. `clear ip bgp * soft out` sent the routes again to all neighbours.

<p align="center">
<img src="images/13-route-leak-blocked.png" width="900"><br>
<em>Figure 13 - ISP-B after the fix, with the INTERNET link still shut: only 198.51.100.0 is left (path <code>100 100 100</code>), and <code>show ip route 203.0.113.0</code> says "Network not in table". The leak is gone.</em>
</p>

When the ISP-B to INTERNET link was brought back, ISP-B learned 203.0.113.0 again from INTERNET (path `400`), and ENT's session showed 1 prefix instead of 2. The filter stopped the leak and did not stop ISP-B's normal path. This was checked in the console and is not shown as a figure.

---

## 07 · 🔐 Session security
![SESSION SECURITY](https://img.shields.io/badge/SESSION_SECURITY-00838F?style=for-the-badge)

A BGP session is a normal TCP connection on port 179. An **MD5 password** makes each router sign every packet of the session with a shared secret. The password itself is never sent. If the signature does not match, the packet is thrown away, so a session cannot stay up between routers that do not share the same password. MD5 proves who sent a packet. It does not hide the content.

```
router bgp 100
 neighbor 10.0.12.2 password <password>
```

Each router names its **neighbour's** address, and both ends need exactly the same word. The lab passwords were simple and for the lab only. They are removed from the files in `configs/`.

**Wrong password on purpose.** A different password was typed on the two ends of the ENT to ISP-A session, and the session was restarted with `clear ip bgp 10.0.12.2`:

<p align="center">
<img src="images/14-md5-wrong-password.png" width="900"><br>
<em>Figure 14 - ENT after the restart: <code>%TCP-6-BADAUTH: Invalid MD5 digest</code> from 10.0.12.2 to 10.0.12.1 port 179 is logged four times, and the session to 10.0.12.2 is Idle with 0 messages. The session to ISP-B (10.0.13.2) is untouched and still shows 1 prefix.</em>
</p>

A password typed on a session that is already running does nothing until the session is restarted (see Section 09). After the correct password was set on all four sessions, ENT and INTERNET were restarted with `clear ip bgp *`, and the final check was made:

<p align="center">
<img src="images/15-final-health-ent.png" width="900"><br>
<em>Figure 15 - ENT, final check: both sessions up with 1 prefix, the ping from 198.51.100.1 to 203.0.113.1 gets 5 of 5, and the traceroute goes 10.0.12.2 (ISP-A), then 10.0.24.2.</em>
</p>

<p align="center">
<img src="images/16-final-health-internet.png" width="900"><br>
<em>Figure 16 - INTERNET, final check: both sessions up with 1 prefix, the ping from 203.0.113.1 to 198.51.100.1 gets 5 of 5, and the traceroute comes back through 10.0.24.1 (ISP-A), then 10.0.12.1.</em>
</p>

<p align="center">
<img src="images/17-final-health-isp-b.png" width="900"><br>
<em>Figure 17 - ISP-B, final check: ENT sent 1 prefix, INTERNET sent 2, and ISP-B has only one path to 203.0.113.0 (<code>400</code> through 10.0.34.2). The leak protection still works with the passwords on.</em>
</p>

### Final test matrix

| Test | Router | Result | Figure |
|---|---|---|---|
| ENT to ISP-A session | ENT | Established, 1 prefix | 15 |
| ENT to ISP-B session | ENT | Established, 1 prefix | 15 |
| ISP-A to INTERNET session | INTERNET | Established, 1 prefix | 16 |
| ISP-B to INTERNET session | INTERNET | Established, 1 prefix | 16 |
| 198.51.100.1 to 203.0.113.1 | ENT | 5 of 5, out through ISP-A | 15 |
| 203.0.113.1 to 198.51.100.1 | INTERNET | 5 of 5, back through ISP-A | 16 |
| 203.0.113.0 seen by ISP-B | ISP-B | One path only, through INTERNET | 17 |
| Wrong MD5 password | ENT | Session Idle, BADAUTH logged | 14 |

---

## 08 · ⚠️ Lab limits
![LAB LIMITS](https://img.shields.io/badge/LAB_LIMITS-F9A825?style=for-the-badge&labelColor=F9A825)

This lab is small on purpose. These are the limits, and what was and was not proven.

| Area | Limit | What was done |
|---|---|---|
| AS numbers | 100, 200, 300 and 400 are easy numbers for readability. Real networks use private AS numbers (64512 to 65534) or documentation AS numbers. | Used only to make `remote-as 200` easy to read |
| Topology | One router per company, eBGP only, no IGP, no iBGP, and no real Internet | Enough to show path control and the route leak |
| Best-path reason | The router does not print why a path won. "Oldest path" is concluded from the before and after result (Figures 05, 06, 07 and 09), because the router IDs did not change. | Stated as a conclusion, not as router output |
| Inbound failover | The ISP-B path stays in INTERNET's table after the prepend (Figure 11), but a failure on the ISP-A side was **not** tested | Not claimed |
| Route leak | Tested towards ISP-B only. The ISP-A side was not tested. Only ENT's own filter was tested. Real providers also filter their customers' routes on their side. | Not claimed |
| Ping through ENT | No ping or traceroute from ISP-B through ENT was made, because the link addresses (10.0.x.x) are not announced in BGP and the replies would not find their way back | Proof is in the BGP and routing tables |
| MD5 | Only the ENT to ISP-A session was shown failing with a wrong password (Figure 14). The other three were only shown coming up with matching passwords after a restart (Figures 15 and 16). MD5 is an old method (TCP-AO is stronger), it does not hide the content, and the password is stored as plain text in the running config. | Lab-only passwords, removed from `configs/` |
| Prepend scope | The prepend route-map applies to every route ENT sends to ISP-B, which is why the leaked route showed `100 100 100 200 400` (Figure 12) | The prefix-list in Section 06 limits what is sent |
| Timing | Convergence times were not measured | Not claimed |
| Sandbox | The lab ran in a time-limited Cisco DevNet sandbox that is wiped at the end of the reservation. This repo is the record. | Configs and screenshots kept here |
| Log times | Router log times are two hours behind the laptop clock in the screenshots | Read log times as router time |

---

## 09 · 🛠️ Troubleshooting matrix
![TROUBLESHOOTING](https://img.shields.io/badge/TROUBLESHOOTING-AD1457?style=for-the-badge)

| Symptom | Cause | Fix or check |
|---|---|---|
| `% BGP not active` and the ping fails | BGP is not configured yet. This is the expected before test. | Configure `router bgp`, then test again |
| Sessions are up, but INTERNET receives 0 prefixes, ENT's own network is missing from its BGP table and the ping gets 0 percent | `Loopback100` on ENT had mask `255.255.255.255`, so the /24 was not in the routing table. The `network` line only announces an exact match. | `show ip route 198.51.100.0` showed a `/32`. Set `255.255.255.0` on the loopback (Figures 18 and 19) |
| A `*>` line has no network in front of it | BGP prints the network once. A blank column means the same network as the line above. | Read the line above |
| First ping shows 80 percent | The first packet is lost while the router learns the neighbour's MAC address | Ping again |
| ISP-B is best after the cable was shut and opened | With equal local preference and AS path, BGP prefers the oldest path | Set local preference (Section 04) |
| Session is `Idle` after a link was shut | Expected: BGP drops the session when the link goes down | Restore the link and wait about a minute |
| Log shows `Connection Collision Resolution` when a cable comes back | Both routers tried to open the session at the same time and one attempt was closed | The session came up again on its own. Check with `show ip bgp summary` (Figure 09) |
| Leaked path reads `100 100 100 200 400` | The prepend route-map applies to every route sent to ISP-B | Filter with a prefix-list (Section 06) |
| A different password is typed on each end, but the session stays up | A password is only checked when a new TCP session opens | Restart the session with `clear ip bgp <neighbour>` (Figure 20) |
| `%TCP-6-BADAUTH: Invalid MD5 digest` and the session is `Idle` | The passwords differ, or one end has none | Type the same word on both ends and restart the session (Figure 14) |

<p align="center">
<img src="images/18-loopback-mask-symptom.png" width="900"><br>
<em>Figure 18 - Symptom: ENT's BGP table holds only 203.0.113.0, its own 198.51.100.0 is missing, and the ping from 198.51.100.1 gets 0 percent (0 of 5).</em>
</p>

<p align="center">
<img src="images/19-loopback-mask-cause.png" width="900"><br>
<em>Figure 19 - Cause: <code>show ip route 198.51.100.0</code> shows <code>198.51.100.0/32</code> on Loopback100, and the routes advertised to ISP-A hold only 203.0.113.0.</em>
</p>

<p align="center">
<img src="images/20-md5-needs-session-restart.png" width="900"><br>
<em>Figure 20 - A different password was typed on ENT, and the session to 10.0.12.2 is still up after 5 hours 33 minutes: a password only counts on a new session.</em>
</p>

---

## 10 · 📁 Config files
![CONFIGS](https://img.shields.io/badge/CONFIG_FILES-455A64?style=for-the-badge)

```
.
├── README.md
├── configs/
│   ├── ENT.cfg
│   ├── ISP-A.cfg
│   ├── ISP-B.cfg
│   └── INTERNET.cfg
└── images/
    ├── 01-topology.png                           ├── 11-inbound-after-prepend.png
    ├── 02-underlay-interfaces-and-ping.png       ├── 12-route-leak-before.png
    ├── 03-ebgp-sessions-internet.png             ├── 13-route-leak-blocked.png
    ├── 04-ebgp-end-to-end-ping.png               ├── 14-md5-wrong-password.png
    ├── 05-bgp-table-two-paths-and-traceroute.png ├── 15-final-health-ent.png
    ├── 06-oldest-path-wins-before.png            ├── 16-final-health-internet.png
    ├── 07-local-pref-200-best-path.png           ├── 17-final-health-isp-b.png
    ├── 08-failover-to-isp-b.png                  ├── 18-loopback-mask-symptom.png
    ├── 09-failback-keeps-isp-a.png               ├── 19-loopback-mask-cause.png
    ├── 10-inbound-before-prepend.png             └── 20-md5-needs-session-restart.png
```

Each `.cfg` file holds the parts of the running config that this lab built: the hostname, the interfaces, the BGP block and, on ENT, the prefix-list and the two route-maps. The factory lines of the IOSv image are not included. The MD5 password lines are comments (`! neighbor ... password <REMOVED>`), and all files were searched for the lab passwords before publishing.

---

## 11 · 🧪 Re-run the tests
![RE-RUN](https://img.shields.io/badge/RE_RUN_THE_TESTS-3949AB?style=for-the-badge)

Each block says which router to use.

**ENT.** Sessions, paths and the end-to-end test:

```
show ip bgp summary
show ip bgp
show ip bgp 203.0.113.0
ping 203.0.113.1 source loopback100
traceroute 203.0.113.1 source loopback100
```

**ENT.** Link failure test. Wait 10 seconds after the shutdown, then restore the link and wait about a minute:

```
configure terminal
interface GigabitEthernet0/0
 shutdown
end
show ip bgp
traceroute 203.0.113.1 source loopback100
configure terminal
interface GigabitEthernet0/0
 no shutdown
end
```

**INTERNET.** Inbound path:

```
show ip bgp 198.51.100.0
traceroute 198.51.100.1 source loopback100
```

**ISP-B.** Route-leak test. Shut the link to INTERNET, look, then restore it:

```
configure terminal
interface GigabitEthernet0/1
 shutdown
end
show ip bgp
show ip route 203.0.113.0
configure terminal
interface GigabitEthernet0/1
 no shutdown
end
```

**ENT.** What ENT announces to each provider (only `198.51.100.0` should be listed):

```
show ip bgp neighbors 10.0.12.2 advertised-routes
show ip bgp neighbors 10.0.13.2 advertised-routes
```

**ENT.** MD5 test. Use a different word than ISP-A has, restart the session, and look for `Idle` and the `BADAUTH` log:

```
configure terminal
router bgp 100
 neighbor 10.0.12.2 password <a different word>
end
clear ip bgp 10.0.12.2
show ip bgp summary
```

Then type the correct word again and restart the session.

---

## 12 · 🎓 Skills shown
![SKILLS](https://img.shields.io/badge/SKILLS_SHOWN-00695C?style=for-the-badge)

| Skill | Where it shows |
|---|---|
| Addressing a multi-router design with a clear rule | Sections 01 and 02 |
| Configuring and checking eBGP sessions | Section 03 |
| Reading a BGP table and the best-path order | Section 03 |
| Outbound path control with local preference, and failover | Section 04 |
| Inbound path control with AS-path prepend | Section 05 |
| Preventing a route leak with an outbound prefix-list | Section 06 |
| MD5 session authentication and reading its log | Section 07 |
| Proving a result with a before test, an after test and a log | Figures 06 to 14 |
| Saying honestly what was not proven | Section 08 |
| Troubleshooting from symptoms | Section 09 |

---

<div align="center">

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:0F1B3D,100:F59E0B&height=140&section=footer&text=Built%20and%20tested%20by%20Mlungisi&fontSize=24&fontColor=ffffff&fontAlignY=65)

</div>
