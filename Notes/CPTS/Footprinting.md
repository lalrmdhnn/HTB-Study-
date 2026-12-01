| **`No.`** | **`Principle`**                                                        |
| --------- | ---------------------------------------------------------------------- |
| 1.        | There is more than meets the eye. Consider all points of view.         |
| 2.        | Distinguish between what we see and what we do not see.                |
| 3.        | There are always ways to gain more information. Understand the target. |

|`Infrastructure-based enumeration`|`Host-based enumeration`|`OS-based enumeration`|
|---|---|---|

|**Layer**|**Description**|**Information Categories**|
|---|---|---|
|`1. Internet Presence`|Identification of internet presence and externally accessible infrastructure.|Domains, Subdomains, vHosts, ASN, Netblocks, IP Addresses, Cloud Instances, Security Measures|
|`2. Gateway`|Identify the possible security measures to protect the company's external and internal infrastructure.|Firewalls, DMZ, IPS/IDS, EDR, Proxies, NAC, Network Segmentation, VPN, Cloudflare|
|`3. Accessible Services`|Identify accessible interfaces and services that are hosted externally or internally.|Service Type, Functionality, Configuration, Port, Version, Interface|
|`4. Processes`|Identify the internal processes, sources, and destinations associated with the services.|PID, Processed Data, Tasks, Source, Destination|
|`5. Privileges`|Identification of the internal permissions and privileges to the accessible services.|Groups, Users, Permissions, Restrictions, Environment|
|`6. OS Setup`|Identification of the internal components and systems setup.|OS Type, Patch Level, Network config, OS Environment, Configuration files, sensitive private files|

Important note: The human aspect and the information that can be obtained by employees using OSINT have been removed from the "Internet Presence" layer for simplicity.

**Command breakdown:**

| Command         | Purpose                         |
| --------------- | ------------------------------- |
| `curl -s`       | Fetch data silently             |
| `jq .`          | Format JSON                     |
| `grep name`     | Find name-related fields        |
| `cut -d":" -f2` | Extract text after `:`          |
| `grep -v "CN="` | Exclude lines containing CN=    |
| `cut -d'"' -f2` | Extract text inside quotes      |
| `awk`           | Process newline-separated names |
| `sort -u`       | Sort and remove duplicates      |
## **3. Identify Company-Hosted Servers**

After collecting subdomains, resolve them into IP addresses.

```
for i in $(cat subdomainlist); do host $i | grep "has address" | grep inlanefreight.com | cut -d" " -f1,4; done
```

## 4. Shodan 

### **Save IP addresses**

```
for i in $(cat subdomainlist); do host $i | grep "has address" | grep inlanefreight.com | cut -d" " -f4 >> ip-addresses.txt; done
```

## **5. DNS Records**

Use `dig` to retrieve DNS information:

```
dig any inlanefreight.com
```