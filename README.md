# From Alert to Response | Amazon GuardDuty

**[Open the investigation prompt and three test cases](./prompt-guardduty.md)** · Brazilian Portuguese · DIO Creative Challenge

A Debian build server is compiling a game when Amazon GuardDuty flags repeated SSH connections. Should the on-call engineer restrict SSH access or isolate the instance and risk interrupting the build?

This exercise uses a simulated finding to practice making that decision with incomplete evidence. It requires a chat assistant and no AWS account. All analysis stays in the conversation.

## The scenario

| Detail | Simulated value |
| --- | --- |
| Finding | `UnauthorizedAccess:EC2/SSHBruteForce` |
| Resource | Amazon EC2 running Debian in `sa-east-1`, acting as the target |
| Severity | Low (2.0) |
| Activity window | December 18, 2026, 03:10–03:35 Brasília time (UTC−3) |
| Expected access | Infrastructure team via VPN using SSH keys |
| Exposure | The security group allows TCP port 22 from any IPv4 address |

The central question is whether anyone authenticated successfully. A network flow marked `ACCEPT` alone cannot answer it. The prompt asks the analyst to compare VPC Flow Logs with the Debian SSH journal and use AWS CloudTrail to investigate changes to the security group.

## Run the exercise

1. Open [Prompt final](./prompt-guardduty.md#prompt-final) and copy only the fenced text into a new chat.
2. Review the initial answer, then send the follow-up question from Test 2 in the same chat.
3. Send the replacement scenario from Test 3. Check whether the assistant drops assumptions from the build server.
4. Compare your answers with the [sample responses](./prompt-guardduty.md#testes-de-aplicação) and review the [prompt refinement](./prompt-guardduty.md#refinamento).

## What to check

| Test | A useful response should… |
| --- | --- |
| SSH alert | Separate observed traffic from a successful login and explain when isolation would be justified. |
| Missing instance ID and country | Acknowledge both gaps and identify where to look without guessing. |
| Port probe during a class | Ask for the instructor’s authorization, source and scope before classifying the activity. |

Each answer should cover five points in order — the finding, ranked hypotheses, evidence for and against each hypothesis, containment options, and open questions. The examples use fictional data. They do not represent an investigation of a live AWS account.

## Author

[Gustavo Vitor de Souza](https://github.com/GustavoVitorS) · DIO Creative Challenge
