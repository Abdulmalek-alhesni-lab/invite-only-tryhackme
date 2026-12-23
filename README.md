# TryHackMe | Invite Only Challenge

## Date : 07 — FEB — 2026

## Room Description :

You are an SOC analyst on the SOC team at Managed Server Provider TrySecureMe. Today, you are supporting an L3 analyst in investigating flagged IPs, hashes, URLs, or domains as part of IR activities. One of the L1 analysts flagged two suspicious findings early in the morning and escalated them. Your task is to analyse these findings further and distil the information into usable threat intelligence.

Flagged IP: **101[.]99[.]76[.]120**  
Flagged SHA256 hash: **5d0509f68a9b7c415a726be75a078180e3f02e59866f193b0a99eee8e39c874f**

We recently purchased a new threat intelligence search application called TryDetectThis2.0. You can use this application to gather information on the indicators above.

**Tools: TryDetectME 2.0 (ACCESSIBLE ONLY INSIDE LAB)**

## Q1 : What is the name of the file identified with the flagged SHA256 hash?

Lets Using the Sha256 hash to find filename in Threat Intelligence PaltForm

<img width="1100" height="539" alt="image" src="https://github.com/user-attachments/assets/5dc74513-d053-40a1-8370-3790f0a8bcde" />

> *ANS : syshelpers.exe*

## Q2 : What is the file type associated with the flagged SHA256 hash?

The Flagged Sha256 hash value corresponds to a Windows executable (Win32 EXE) file.

<img width="1100" height="373" alt="image" src="https://github.com/user-attachments/assets/f7a863b7-5af2-47ac-a657-42b71565f5fb" />

> *ANS : Win32 EXE*

## Q3: What are the execution parents of the flagged hash? List the names chronologically, using a comma as a separator. Note down the hashes for later use.

Lets Find Execution parents of the flagged Hash using relation tab in Intel

<img width="1100" height="398" alt="image" src="https://github.com/user-attachments/assets/5c789948-b8fe-4b03-a620-14e1354f3b66" />

there are 2 Execution process it show (**&#x20;361GJX7J,installer.exe**)

> *ANS : 361GJX7J,installer.exe*

TAKE HASH NOTE FOR BOTH FILE

> *361GJX7J : 047c5eec0445746862710d20e50a5dd04510b7e625fa5c1f5d48ce078001c0de*
>
> *installer.exe : fa102d4e3cfbe85f5189da70a52c1d266925f3efd122091cdc8fe0fc39033942*

## Q4: What is the name of the file being dropped? Note down the hash value for later use.

By using threat Intel its show one file are dropped after execution of malicious file

<img width="1100" height="440" alt="image" src="https://github.com/user-attachments/assets/d8a7d830-d9d2-4c79-af6e-3fdc32604654" />

> *ANS : AClient.exe*
>
> *NOTE HASH VALUE*  
> *AClient.exe : dd02c105809e4ca41a5489e585ba025eddb89a91703b73a566c9903e6406a08c*

## Q5 : Research the second hash in question 3 and list the four malicious dropped files in the order they appear (from up to down), separated by commas.

We already noted two executions parents file hash (361GJX7J, installer.exe) but questions specifically ask only secound hash value file (installer.exe)

by using this hash analyze corresponding dropped files

<img width="1100" height="448" alt="image" src="https://github.com/user-attachments/assets/5806686a-749c-440b-b59e-79c1b80e06d2" />

there are 20 dropped files but we found 4 files are flagged malicious other files are labeled clean

ANS : searchhost.exe,syshelpers.exe,nat.vbs,runsys.vbs

## Q6: Analyse the files related to the flagged IP. What is the malware family that links these files?

Using Flagged IP : **101[.]99[.]76[.]120 to analyze malware faamily accosiated with it**

but its make little bit headache to find malware family then I search community tab to find any label given by researcher

Finally i found of researcher context mention MALPEDIA : AsyncRAT

<img width="1100" height="305" alt="image" src="https://github.com/user-attachments/assets/62c00859-2611-4505-b6ad-8663d3f81d84" />

So i confrim its AsyncRAT malware family

> *ANS : AsyncRAT*

## Q 7 : What is the title of the original report where these flagged indicators are mentioned? Use Google to find the report.

We don’t blindly trust this context to ensure .I using the context title find original report in google

Title: From Trust to Threat: Hijacked Discord Invites Used for Multi-Stage Malware Delivery

then i got some official page report  
link : [https://research.checkpoint.com/2025/from-trust-to-threat-hijacked-discord-invites-used-for-multi-stage-malware-delivery/](https://research.checkpoint.com/2025/from-trust-to-threat-hijacked-discord-invites-used-for-multi-stage-malware-delivery/)

<img width="1100" height="561" alt="image" src="https://github.com/user-attachments/assets/718d9879-2d56-4a31-a4da-363b1ae9b33f" />

> *ANS : From Trust to Threat: Hijacked Discord Invites Used for Multi-Stage Malware Delivery*

## Q 8 : Which tool did the attackers use to steal cookies from the Google Chrome browser?

Following the report mentioned

- The operation continues to evolve, and threat actors can now bypass Chrome’s App Bound Encryption (ABE) by using adapted tools like ChromeKatz to steal cookies from new Chromium browser versions.

<img width="1100" height="579" alt="image" src="https://github.com/user-attachments/assets/7b1db88a-c239-435a-ab14-56469c5672b0" />

> *ANS: ChromeKatz*

## Q 9 : Which phishing technique did the attackers use? Use the report to answer the question.

Following report mentioned ClickFix phishing technique are used by attackers

<img width="1100" height="589" alt="image" src="https://github.com/user-attachments/assets/c534f375-caf4-4f75-8707-d1ff9af2bec6" />

> *ANS : ClickFix*

## Q 10 : What is the name of the platform that was used to redirect a user to malicious servers?

> *Report mentioned*  
> *From Trusted Links to Malicious Discord Servers*
>
> *Using the method described above, attackers hijack Discord invite links originally shared by legitimate communities. Users following these trusted links, found in social media posts or official community websites, unknowingly end up on malicious servers carefully designed to look authentic.*
>
> *Upon joining, new members typically see that most channels are locked and only one channel, usually named “**verify**”, is accessible. In this channel, a bot named ”**Safeguard”** prompts users to complete a verification step to gain full server access.*

<img width="1100" height="664" alt="image" src="https://github.com/user-attachments/assets/66b0a742-e018-4796-847c-b6b65bfb4c90" />

> *PLATFORM is DISCORD*

Thank you for reading this writeup and I hope you have learned.

Have a nice day!

## Original Source

https://medium.com/@abbasmurshidm/tryhackme-invite-only-challenge-6aa2ce154af4

## Attribution

A huge credit to AbbasMurshid for creating the
original documentation featured in this repository!

I have completed this learning path myself and am
sharing these materials here as evidence of my course
completion and to track my personal learning journey.
