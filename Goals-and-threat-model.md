# 1. Overview

Tahrir will be released in several stages, each with successively more ambitious goals, and a more elaborate threat model.

## 2. Stage 1

### 2.1 Goals

* Provide a censorship and disruption-resistent microblogging platform as an alternative to centralized services like Twitter.com and Facebook.com
* Make it difficult to determine the real identities of publishers
* Make it difficult to determine which users are reading which microblogs
* Scale up to thousands of published messages per day
* Limit bandwidth usage to less than 100 bytes per second (250 megabytes per month)

### 2.2 Threat Model

The adversary is assumed to be a government with control over some or all of the network infrastructure, which wishes to prevent people from sharing particular views and opinions.  They are assumed to be primarily focussed on censorship of unencrypted HTTP traffic, which they do through content analysis