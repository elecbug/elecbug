# Curriculum Vitae

I have been conducting research in the [Computer Network Laboratory](https://comnet.kmu.ac.kr) at [Keimyung University](https://www.kmu.ac.kr) since Apr. 2023.

<div style="display: flex; gap: 8px;">
<a href="https://github.com/elecbug" style="background-color: #F0F0F0; color: #000000; border-radius: 4px; padding: 2px 4px; text-decoration: none; align-items: center; display: inline-flex;">
  <img src="https://cdn.simpleicons.org/github/181717/000000" height="15" alt="GitHub"> &nbsp;GitHub
</a>
<a href="https://scholar.google.com/citations?user=8WGxFisAAAAJ" style="background-color: #94b4e9; color: #000000; border-radius: 4px; padding: 2px 4px; text-decoration: none; align-items: center; display: inline-flex;">
  <img src="https://cdn.simpleicons.org/googlescholar/4285F4" height="15" alt="Google Scholar">
  &nbsp;Google Scholar
</a>
<a href="https://orcid.org/0009-0002-5796-6474" style="background-color: #e0f1af; color: #000000; border-radius: 4px; padding: 2px 4px; text-decoration: none; align-items: center; display: inline-flex;">
  <img src="https://cdn.simpleicons.org/orcid/A6CE39" height="15" alt="ORCID">
  &nbsp;ORCID
</a>
<a href="https://github.com/k-p2p-lab" style="background-color: #94d5f1; color: #000000; border-radius: 4px; padding: 2px 4px; text-decoration: none; align-items: center; display: inline-flex;">
  <img src="https://github.com/k-p2p-lab/kpl-v3/wiki/images/logo-transparent.png" height="15"alt="K-P2PLab">
  &nbsp;K-P2PLab
</a>
</div>

> ## Biography
>
> Sungwook Lee received the B.S. degree in computer engineering from Keimyung University, Daegu, Republic of Korea, in 2025, where he is currently pursuing the M.S. degree in computer engineering.
> His research focuses on peer-to-peer overlay networks, blockchain systems, and distributed network architectures. His current research interests include broadcast and gossip mechanisms, topology-aware analysis, and the experimental evaluation of large-scale peer-to-peer networks.

## Research Interests

My research focuses on understanding, modeling, and improving the structural and dynamic properties of peer-to-peer (P2P) networks, with particular emphasis on blockchain communication networks.

- **P2P Network Topology.** Graph-theoretic analysis, topology formation, degree distribution, and structural modeling.
- **Network Dynamics.** Peer churn, overlay maintenance, and temporal evolution of network structures.
- **Broadcast Protocols.** Gossip-based dissemination, redundant message reduction, propagation latency, and reachability.
- **Experimental Distributed Systems.** Large-scale testbed design, reproducible experimentation, and empirical performance evaluation.

## Education

Dept. of Computer Engineering, [Keimyung University](https://www.kmu.ac.kr), Daegu, Republic of Korea

- **M.S.**, Mar. 2025 - Present · *Expected graduation* in Feb. 2027.
- **B.S.**, Mar. 2021 - Feb. 2025.

## K-P2PLab Project [(Source)](https://github.com/k-p2p-lab/kpl-v3)

**An Elastic, Centrally Orchestrated Multi-Host P2P Testbed with Per-Peer Container Isolation**

I developed K-P2PLab to study how changes in network topology affect broadcast performance. The testbed runs each libp2p peer in a separate container across a cluster of Linux hosts. A central controller coordinates experiments through agents on the hosts.

- **Experiment design.** Automated peer arrivals and departures to reproduce churn across repeated trials.
- **Protocol evaluation.** Varied GossipSub mesh parameters and message sizes to compare delivery latency, reachability, and duplicate traffic.
- **Topology analysis.** Collected overlay snapshots and message traces to compare graph distances with the paths messages took to reach peers.

**Technologies.** Go, libp2p, Kademlia, GossipSub, Docker Swarm, Python, NetworkX

## Selected Publications

1. **S. Lee**, M. Essaid and H. Ju, "Broadcast Mechanisms in Peer-to-Peer Overlay Networks: A Survey and Taxonomy," in *IEEE Access*, vol. 14, pp. 135286-135316, Sep. 2026, [doi: 10.1109/access.2026.3729237](https://doi.org/10.1109/access.2026.3729237).
2. **S. Lee** and H. Ju, "Predicting GossipSub Overlay Topology from Degree-Control Parameters," in *Applied Sciences*, vol. 16, no. 23, Art. no. 11886, Nov. 2026, [doi: 10.3390/app162311886](https://doi.org/10.3390/app162311886).
3. **S. Lee**, J. Lee, S. Kim, H. Kim and H. Ju, "A Node Triple-Based Structural Analysis of Duplicate Message Reception in P2P Broadcast Networks," *2026 IEEE International Conference on Blockchain and Cryptocurrency (ICBC)*, Brisbane, Australia, Jun. 2026, [doi: 10.1109/icbc67748.2026.11575499](https://doi.org/10.1109/icbc67748.2026.11575499).

*More of my work can be found on my [Google Scholar](https://scholar.google.com/citations?user=8WGxFisAAAAJ) and [ORCID](https://orcid.org/0009-0002-5796-6474) profiles.*

## Software Copyright Registrations

- 2025-12-23, 이성욱, 주홍택. 피투피 네트워크 지표 분석용 시뮬레이션 도구. *한국저작권위원회*, C-2025-060274.

## Honors, Awards & Scholarships

- 2026-05-08, **KNOM Conference 2026(우수논문상 - 최우수상)**, *한국통신학회(KICS)*
- 2024-12-06, **창립 125주년 기념 대학생 에세이 대회(자연공학분야 - 우수상)**, *계명대학교(KMU)*
- 2024-09-09, **인공지능 소프트웨어 경진대회(AI 프로그램 - 대상)**, *계명대학교(KMU)*
- 2023-10-31, **국가우수장학금(이공계, 2년)**, *과학기술정보통신부(MSIT)*
- 2022-10-22, **창의 IT 경진대회(프로그램 해커톤 - 우수상)**, *계명대학교(KMU)*

## Certifications

- 2025-09-12, **정보처리기사**, *한국산업인력공단(HRDK)*
- 2025-02-18, **중등학교정교사(정보·컴퓨터, 2급)**, *교육부(MOE)*
- 2019-06-21, **승강기기능사**, *한국산업인력공단(HRDK)*
- 2018-12-12, **전기기능사**, *한국산업인력공단(HRDK)*
