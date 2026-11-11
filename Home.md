The [sonic-mgmt](https://github.com/sonic-net/sonic-mgmt) repository is part of the [SONiC](https://sonicfoundation.dev/) project. This repository primarily supports:
* SONiC testbed deployment
* SONiC feature testing

This wiki is the central hub for documentation, ownership, and collaboration guidelines for sonic-mgmt. It is designed to help contributors, maintainers, and community members navigate the test infrastructure, contribute effectively, and stay aligned on project priorities.

## Code Reviewers

This repo uses a [GitHub Actions workflow](https://github.com/sonic-net/sonic-mgmt/blob/master/.github/workflows/assignReviewers.yaml) to automatically assign reviewers for new pull requests. The workflow identifies the top contributors from git history for files touched by the PR and requests them as reviewers.

**How it works:**

1. A [codeowners-cli tool](https://github.com/sonic-net/sonic-pipelines/tree/main/scripts/code-owners) analyzes git history to identify top contributors per file/folder.
2. The tool output is stored in [.github/.code-reviewers/contributors.yaml](https://github.com/sonic-net/sonic-mgmt/blob/master/.github/.code-reviewers/contributors.yaml) and used to generate a reviewer index.
3. When a PR is opened, the [assignReviewers workflow](https://github.com/sonic-net/sonic-mgmt/blob/master/.github/workflows/assignReviewers.yaml) matches changed files to contributors and assigns reviewers automatically.

**Refreshing the contributors list:**

The contributors list needs to be refreshed periodically by manually running the codeowners-cli tool. See [run.sh](https://github.com/sonic-net/sonic-mgmt/blob/master/.github/.code-reviewers/run.sh) for an example.

**📘 Guidelines**
* [Code owner guidelines](https://github.com/sonic-net/sonic-mgmt/wiki/Code-owner-guidelines)

## SONiC Test Subgroup Meeting

Regular community meetings are held by the SONiC test subgroup to discuss test-related topics.

Meeting links and schedules are available in the [SONiC Community Meeting Calendar](https://github.com/sonic-net/SONiC/wiki/SONiC-Working-Group-Master-List-and-Schedules).

To accommodate global contributors, there are two meeting series:
* **West time zone:** Every 2 weeks on Wednesday, 15:00–16:00 (UTC) - [Link](https://zoom-lfx.platform.linuxfoundation.org/meeting/94737771594?password=c0ff15a1-ec75-4658-bc98-6a194ae1157b)
  * ~~Do not use this: [Link](https://zoom.us/j/92567773874)~~
  * ~~Please do NOT use this obsolete [calendar](https://sonic-net.github.io/SONiC/Calendar.html)~~

* **East time zone:** Every 4 weeks on Wednesday, 07:00–08:00 (UTC) - [Link](https://zoom-lfx.platform.linuxfoundation.org/meeting/95263236607?password=e8bc1feb-5097-4e84-bf2c-b3a5ff9d8ea2)

Meeting frequency may increase based on topics and community needs. Always check the [SONiC Community Meeting Calendar](https://github.com/sonic-net/SONiC/wiki/SONiC-Working-Group-Master-List-and-Schedules) for the latest schedule.

Typical meeting topics include:
* Test plan reviews
* Issue triage
* PR reviews
* Community collaboration process improvements

**How to book a topic:** To reserve time for a topic like test plan review or specific discussion, please email the meeting hosts in advance. Reserved topics are discussed first; remaining time can be used for issue triage or PR reviews.

Current meeting hosts: 
* Ying Xie yinxi@microsoft.com
* Storm Liang stormliang@microsoft.com
* Jianquan Ye jianquanye@microsoft.com

The community is considering adding more meeting hosts in the future.

If a topic is reserved, hosts will update the table below with the scheduled topic.

West timezone rotation order:
* Arista
* Cisco
* Microsoft
* Nexthop

Date | Zone | Host | Topic
-|-|-|-
2026-11-25 15:00–16:00 (UTC) | West | Ying Xie | 1. HLD review https://github.com/sonic-net/sonic-mgmt/pull/29138 by Devesh, Nexthop <p> 2. Issue triage |
2026-11-11 15:00–16:00 (UTC) | West | Bing / Aaron | 1. Test plan review https://github.com/sonic-net/SONiC/pull/2619 by Ariz Zubair, Microsoft <p> 2. Issue triage |
2026-10-28 15:00–16:00 (UTC) | West | Bhavani Parise <bhavani@cisco.com> | Issue triage |
2026-10-28 07:00-08:00 (UTC) | East |  |
2026-10-14 15:00–16:00 (UTC) | West | Cancelled due to OCP |
2026-09-30 15:00–16:00 (UTC) | West | Bhavani Parise <bhavani@cisco.com> | <p>[HPE, Manoj Reddy] [Breakout test plan](https://github.com/sonic-net/sonic-mgmt/pull/26875) </p>
2026-09-30 07:00-08:00 (UTC) | East |  |
2026-09-16 15:00–16:00 (UTC) | West |  |
2026-09-02 07:00-08:00 (UTC) | East |  Jianquan Ye | <p>1. Migration from common to common2 (Sai Kiran) <br>2. Failure-Validated xfail   -- AI powered accurate xfail on test cases based on known issues (Cong Hou) ~ 30 mins . |
2026-08-19 15:00–16:00 (UTC) | West | Ying Xie | Issue triage |
2026-08-05 07:00-08:00 (UTC) | East |  |
2026-08-05 15:00–16:00 (UTC) | West | Ying Xie | Issue triage |
2026-07-22 15:00–16:00 (UTC) | West |  |
2026-07-08 07:00-08:00 (UTC) | East | Jianquan Ye <jianquanye@microsoft.com> | <p>1. How to avoid duplicate work for the community issue? <br>2.	How could we get the PRs been merged faster? <br>3.	Should the bug always closed with the relevant fix?  We see the bug was closed, but seems no PR mentioned for the fix  </p>
2026-06-24 15:00–16:00 (UTC) | West | Bhavani Parise <bhavani@cisco.com> | <p>[Marvel, Madhukiran A S] [PBRS test plan](https://github.com/sonic-net/sonic-mgmt/pull/25213 ) <br> [Marvel, Adarsh Patil] [OSPF test plan](https://github.com/sonic-net/sonic-mgmt/pull/25093) <br> [Marvel, Bhavana Chovva] [Storm-control test plan](https://github.com/sonic-net/sonic-mgmt/pull/25260) </p>
2026-06-10 15:00–16:00 (UTC) | West | Bhavani Parise <bhavani@cisco.com> | Issue triage
2026-06-10 07:00-08:00 (UTC) | East |  | [Alibaba, Yubin Li] [Tier 1 Ranking Test HLD](https://github.com/sonic-net/SONiC/pull/2351)
2026-05-27 15:00–16:00 (UTC) | West |  | Make suggestions to TSC to add more companies to the auto reviewer list.
2026-05-13 07:00-08:00 (UTC) | East |  | Cancelled
2026-04-29 15:00–16:00 (UTC) | West |  |
2026-04-15 07:00-08:00 (UTC) | East |  | Issue triage
2026-04-01 15:00–16:00 (UTC) | West |  |
2026-03-18 16:00–17:00 (UTC) | West | Bhavani Parise <bhavani@cisco.com> | <p>[Microsoft, Jing Kan] [BMC High Level test plan](https://github.com/sonic-net/sonic-mgmt/pull/22688) </p>
2026-03-18 07:00-08:00 (UTC) | East |  | 
2026-03-04 16:00–17:00 (UTC) | West | Bhavani Parise <bhavani@cisco.com> | Issue triage
2026-02-18 07:00-08:00 (UTC) | East | Roy Sror (roysr@nvidia.com)  | <p>[Marvell, Ashok Kumar P (apannerselva@marvell.com)] [ARS test plan](https://github.com/sonic-net/sonic-mgmt/pull/21237) </p>
2026-02-04 16:00–17:00 (UTC) | West | Max Xiao <mxiao@arista.com> | Issue triage
2026-01-21 07:00–08:00 (UTC) | East | Xin Wang <xiwang5@microsoft.com> | <p>Review and demo of a mechanism to set expiry dates for skipped tests in sonic-mgmt. [Microsoft, Sai Kiran Gummaraj, 45 minutes]</p> 
2026-01-07 16:00–17:00 (UTC) | West | Ying Xie (yinxi@microsoft.com) | Issue triage  
2025-12-24 07:00–08:00 (UTC) | East |  | <p>[Marvell] MC-LAG PTF - Discussion on bring up of MCLAG PTF, 20 min</p>
2025-12-10 16:00–17:00 (UTC) | West |  | 
2025-11-26 07:00–08:00 (UTC) | East | Roy Sror (roysr@nvidia.com) | <p>[Marvell] MC-LAG PTF - Discussion on bring up of MCLAG PTF, 20 min<br>[Alibaba, Yubin Lee] - The widespread application of vSONiC in Alibaba's development/testing scenarios, 40 min</p>
2025-11-12 16:00–17:00 (UTC) | West | Ying Xie (yinxi@microsoft.com) | Issue triage 
2025-10-29 07:00–08:00 (UTC) | East | Xin Wang (xiwang5@microsoft.com) | 
2025-10-15 15:00–16:00 (UTC) | West |  | Cancel - many community members are at OCP.
2025-10-01 07:00–08:00 (UTC) | East | Roy Sror (roysr@nvidia.com) | Cancelled due to public holiday.
2025-09-17 15:00–16:00 (UTC) | West |  |
2025-09-03 07:00–08:00 (UTC) | East | Xin Wang (xiwang5@microsoft.com) | https://github.com/sonic-net/sonic-pipelines/pull/102 by Nvidia
2025-08-20 15:00–16:00 (UTC) | West |  |
2025-08-06 07:00–08:00 (UTC) | East | Roy Sror (roysr@nvidia.com) | 
2025-07-23 15:00–16:00 (UTC) | West |  | Cancelled
2025-07-09 07:00–08:00 (UTC) | East | Xin Wang (xiwang5@microsoft.com) | Issue triage and PR review

Meeting minutes will be sent to the mailing list sonic-test@lists.sonicfoundation.dev
Please refer to [SONiC Test Subgroup Mailing List](https://lists.sonicfoundation.dev/g/sonic-test) for how to subscribe.

## Github ID - Email

Sometimes, discussions in Issues or Pull Request comments are not sufficient, and it becomes necessary to contact community members by email for further conversation. However, finding a community member's email address can be challenging. To make this easier, the table below tracks additional information about community members, such as GitHub ID, name, email address, company, and more. Sharing information beyond your GitHub ID is completely voluntary—please feel free to update the table if you are willing to share these details with the community.

Github ID |  Name | Email | Company | Extra
-|-|-|-|-
|  |  | |
