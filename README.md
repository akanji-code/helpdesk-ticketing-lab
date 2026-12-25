# Help Desk Ticketing Lab – Service Desk Simulation

I built a working IT help desk on my own PC: an osTicket server on Ubuntu Linux, connected to my Active Directory domain. Then I worked real support tickets through it from start to finish, with SLAs, escalation between support tiers, approvals and audit notes.

This builds on my [Active Directory Home Lab](https://github.com/akanji-code/active-directory-home-lab). The joiner and leaver tickets are automated with PowerShell in my [PowerShell AD User Automation](https://github.com/akanji-code/powershell-ad-user-automation) lab.

## Lab setup

| Machine | OS | Role |
| --- | --- | --- |
| DC01 | Windows Server | Domain controller, DNS, file server (`lab.local`), 192.168.1.100 |
| HELPDESK01 | Ubuntu Server 24.04 | osTicket 1.18 on Apache, PHP 8.3 and MariaDB, static IP 192.168.1.99 |
| PC01 | Windows 11 | Domain-joined client used by the "staff" who raise tickets |

- **Hypervisor:** VirtualBox, with all three VMs on a bridged network.
- **Staff sign-in:** staff sign in to the ticket portal with their `lab.local` AD accounts through the osTicket LDAP plugin, using a dedicated service account (`svc-osticket`).

## How the help desk is set up

- **Departments:**
  - IT Support (Tier 1)
  - IT Infrastructure (Tier 2)
  - Security
- **Agents:**
  - Boluwatife Akanji (Tier 1, me)
  - Hannah Smith (Tier 2)
- **SLA plans:** P1 Critical 4h, P2 High 8h, P3 Normal 24h and P4 Low 72h, counted in business hours.
- **Help topics:** each topic routes a ticket to the right department and priority automatically.
- **Canned responses:** standard replies for common requests, such as password resets.
- **Custom form:** a "Starter or Leaver" form, so HR gives all the details up front.
- **Custom status:** "On Hold - Awaiting Approval", used for requests that need a manager's sign-off.

![SLA plans](screenshots/05-sla-plans.png)

![Departments](screenshots/06-departments.png)

![Agents](screenshots/07-agents.png)

![Help topics](screenshots/08-help-topics.png)

![Canned responses](screenshots/09-canned-responses.png)

![Help topics staff choose from in the portal](screenshots/44-portal-help-topics.png)

![Agent dashboard with ticket activity and statistics](screenshots/45-agent-dashboard.png)

## Build issues I fixed

Setting up the server went wrong a few times. Working out why was some of the most useful practice in the lab.

### Build issue 1 – Server had no network after setting a static IP
- **Issue:** `netplan apply` failed with "Invalid YAML: did not find expected '-' indicator".
- **Cause:** I had two mistakes in the netplan file. The indentation under `routes` was wrong, and I had typed the address as `192.168.99/24` instead of `192.168.1.99/24`.
- **Action:** Fixed the indentation and the address, then ran `sudo netplan apply` and checked it with `ip a`.
- **What I learned:** YAML depends on exact spacing, so the error message's line and column numbers point straight to the problem.

![Netplan YAML error](screenshots/01-netplan-yaml-error.png)

### Build issue 2 – HTTP 500 when installing osTicket
- **Issue:** The osTicket installer crashed with an HTTP 500 error.
- **Investigation:** `sudo tail /var/log/apache2/error.log` showed "Unknown database 'osticket'". I had created the database as `ostikcet`.
- **Action:** Dropped the misspelt database, created `osticket`, and granted the osticket user rights on it again.
- **Result:** The installer completed.
- **What I learned:** When a web app shows a blank 500 error, the web server's error log usually says exactly what went wrong.

![HTTP 500 during install](screenshots/02-installer-http-500.png)

![Apache error log showing the cause](screenshots/03-apache-error-log.png)

![Installer finished](screenshots/04-installer-success.png)

### Build issue 3 – AD sign-in through LDAP failed
- **Issue 1: "Invalid credentials"**
  - `ldapwhoami` returned error `52e`.
  - The service account had "User must change password at next logon" ticked, so it could not bind.
  - I cleared the tick and set the password again.
- **Issue 2: "Strong(er) authentication required"**
  - DC01 requires LDAP signing, and a plain LDAP bind is not signed.
  - For the lab, I set the domain controller's LDAP signing policy to None.
  - In production, the right fix is LDAPS (LDAP over TLS on port 636) with a certificate, not turning signing off.
- **Issue 3: a user still saw "Access denied"**
  - The user was signing in on the staff page (`/scp`) instead of the user portal.
  - `ldapwhoami` also showed a wrong password (`52e`).
  - I reset the password and pointed the user to the right page.
- **Also:**
  - There is no mail server in the lab, so I confirmed new portal accounts by hand.
  - I changed the help desk time zone from the default (Asia/Shanghai) to Europe/Dublin, so SLA times would be correct.

![LDAP invalid credentials](screenshots/10-ldap-invalid-credentials.png)

![ldapwhoami error 52e](screenshots/11-ldapwhoami-52e.png)

![Failed agent logins in the system log](screenshots/12-failed-agent-logins.png)

![Stronger authentication required](screenshots/13-ldap-signing-required.png)

![AD user registering on the portal](screenshots/14-ad-user-registration.png)

![AD user signed in to the portal](screenshots/15-ad-user-signed-in.png)

## Tickets resolved

Users raised every ticket from PC01 through the portal. I worked each one as the agent.

### Ticket 1 – "I forgot my password" (#286173)
- **Issue:** Onuchi Kalu could not log in. The help topic set the ticket to P2 High automatically.
- **Action:**
  1. Verified the user's identity over the phone.
  2. Reset the password in ADUC with "User must change password at next logon" ticked.
  3. Replied with the password reset canned response.
  4. Logged an internal note of what I did.
- **Result:** Resolved 3 minutes after it was raised.
- **What I learned:** Always verify identity before a reset. Never put a password in a ticket.

![Ticket 1 password reset](screenshots/16-ticket1-password-reset.png)

### Ticket 2 – "New Staff in Sales" (#914660)
- **Issue:** HR (Sherry Jimoh) used the Starter or Leaver form to request setup for David Smith, starting in Sales on 21/12/2026 with Sean Kelly as manager and needing a laptop.
- **Action:**
  1. Claimed the ticket and set its due date before the start date.
  2. Split the work into three tasks:
     - create David's AD account;
     - give him access to the S: drive;
     - prepare equipment, handed to Tier 2.
  3. Hannah Smith (Tier 2) closed the equipment task.
- **Result:** I replied to HR that the account was ready for Monday and that the temporary password would be given to his manager in person. The ticket was resolved.
- **What I learned:** Tasks let one request be shared across teams without losing track of any part of it.

![Starter form and tasks](screenshots/17-ticket2-new-starter-form-and-tasks.png)

![Ticket 2 resolved](screenshots/18-ticket2-resolved.png)

### Ticket 3 – "My S: drive is missing"
- **Issue:** David's S: drive was not mapped after he logged in.
- **Investigation:**
  - In GPMC, the "Map S Drive - Sales" GPO link was disabled (Link Enabled: No).
  - `net use` on PC01 showed `Disconnected S: \\DC01\Sales`. The drive letter stayed after the link was disabled because Group Policy drive maps remember earlier settings.
- **Action:** Enabled the GPO link, ran `gpupdate /force`, then checked `gpresult /r`.
- **Result:** `gpresult /r` listed "Map S Drive - Sales" as applied, and the drive worked.
- **What I learned:** `gpresult /r` is the quickest way to see which policies actually reached a user.

![GPO link disabled](screenshots/19-ticket3-gpo-link-disabled.png)

![net use showing the disconnected drive](screenshots/20-ticket3-net-use-disconnected.png)

![GPO link enabled](screenshots/21-ticket3-gpo-link-enabled.png)

![gpresult after the fix](screenshots/22-ticket3-gpresult-after-fix.png)

### Ticket 4 – "My PC is really slow"
- **Issue:** Niamh Walsh reported that PC01 was slow.
- **Investigation:**
  - Task Manager showed memory at 83% (3.3 of 4 GB). Microsoft Edge alone was running 33 processes and using about 445 MB.
  - Teams was already disabled at startup.
  - The PC had last booted about 13 hours earlier, so uptime was not the cause.
  - The C: drive had 35 GB free, so disk space was not the cause either.
- **Action:** Closed the unused browser tabs and processes, and explained to the user how to keep their tab count down.
- **Result:** Memory use dropped to 68% (2.7 GB), with Edge down to 11 processes and about 139 MB.
- **What I learned:** Check the common causes one by one and rule each out with evidence, instead of guessing.

![Memory use before](screenshots/24-ticket4-memory-before.png)

![Processes before](screenshots/23-ticket4-processes-before.png)

![Startup apps](screenshots/25-ticket4-startup-apps.png)

![Last boot time](screenshots/26-ticket4-boot-time.png)

![Free disk space](screenshots/27-ticket4-disk-space.png)

![Memory use after](screenshots/28-ticket4-memory-after.png)

### Ticket 5 – "Can I get 7-Zip installed?" (#845444)
- **Issue:** David Smith asked for software to be installed. Standard users cannot install software, and new software needs a manager's approval.
- **Action:**
  1. Set the ticket to "On Hold - Awaiting Approval".
  2. Added his manager, Sean Kelly, to the ticket. Sean replied "approved", and I noted the approval.
  3. Downloaded 7-Zip from the official site, 7-zip.org.
  4. Installed it on PC01, entering admin credentials at the UAC prompt. The user never got admin rights.
- **Result:** 7-Zip opened on the user's PC, and the ticket was resolved with a note of the version and source.
- **What I learned:** Keep a record of who approved a change. Use least privilege: install for the user, rather than giving them admin rights.

![On hold awaiting approval](screenshots/29-ticket5-on-hold.png)

![Approval and install notes](screenshots/30-ticket5-approval-and-install.png)

![UAC prompt for admin credentials](screenshots/31-ticket5-uac-admin-prompt.png)

![7-Zip installed](screenshots/32-ticket5-7zip-installed.png)

### Ticket 6 – "Weird email asking me to log in" (#223131)
- **Issue:** Sherry Jimoh reported a suspicious email asking her to sign in.
- **Triage:**
  1. First I asked whether she had clicked the link or entered her password. She had not.
  2. I logged the suspicious features of the email in an internal note.
  3. I replied with safe advice: don't click, don't reply, and don't forward it to colleagues.
- **Action:** Transferred the ticket from Tier 1 to the Security department, with a handover note. Then I recorded the indicators of compromise (IOCs): sender, URL, and the actions taken.
- **Result:** Resolved by Security. No credentials were exposed.
- **What I learned:** For phishing, the first question is always "did you click or enter anything?". The answer decides how urgent the ticket is.

![Phishing report](screenshots/33-ticket6-phishing-report.png)

![Triage and internal note](screenshots/34-ticket6-triage.png)

![Transferred to Security with IOCs](screenshots/35-ticket6-transfer-to-security.png)

### Ticket 7 – "Sales lead needs to read HR policies" (#354523)
- **Issue:** The Sales team lead (Onuchi Kalu) needed to read the HR Policies folder but got "Access denied". The rest of the HR share had to stay private.
- **Triage (Tier 1):** The HR folder holds confidential data, so the change needs the data owner's (HR manager's) approval and belongs with Tier 2. I logged an internal note, told the user what would happen next, and transferred the ticket to IT Infrastructure (Tier 2).
- **Approval (Tier 2):** Hannah Smith added Sherry Jimoh (HR) to the ticket to approve the access.
- **Action:**
  1. Created a group, `HR-Policies-Read`, and added the user to it.
  2. Gave the group read-only NTFS permissions on `C:\Shares\HR\Policies`.
  3. Checked Effective Access. Access was still blocked, and the "Access limited by" column said **Share**.
  4. Gave the group Read on the share as well. Effective Access then showed read-only access, while every write permission stayed blocked.
  5. Testing showed the user could now open all of `\\DC01\HR`, not just Policies, because of an inherited `Users` permission. I disabled inheritance on the HR folder and removed `Users`.
- **Result:** The user can open `\\DC01\HR\Policies` and read the files there, but `\\DC01\HR` itself is still denied.
- **What I learned:**
  - When share and NTFS permissions both apply, the stricter one wins.
  - The Effective Access tab shows which of the two is blocking.
  - Always test that the user can't open what they shouldn't, as well as what they should.

![Escalated to Tier 2 with HR added for approval](screenshots/43-ticket7-escalated-to-tier2.png)

![Access denied before](screenshots/36-ticket7-access-denied-before.png)

![Effective access limited by Share](screenshots/37-ticket7-effective-access-limited-by-share.png)

![Effective access read-only after the fix](screenshots/38-ticket7-effective-access-fixed.png)

![Policies folder readable](screenshots/39-ticket7-policies-readable.png)

![HR root still denied](screenshots/40-ticket7-hr-root-denied.png)

### SLA breach test – "Can't print payroll report, needed today" (#658216)
- **Goal:** Show that a missed SLA is caught and flagged.
- **Issue:** I raised the priority to Emergency, but after the deadline the ticket still was not flagged overdue.
- **Cause:** The SLA was counted in business hours. A ticket created at 4:39 PM would not be due until the next working morning.
- **Action:**
  1. Set up a 1-hour test SLA on a 24/7 schedule and applied it to the ticket.
  2. Ran osTicket's scheduled job (cron) by hand: `sudo -u www-data php /var/www/html/osticket/api/cron.php`.
- **Result:** The system flagged the ticket "overdue" at 6:14 PM, and it appeared in the Overdue queue. Every change is recorded in the ticket's audit trail.
- **What I learned:**
  - SLA timers follow the business-hours schedule.
  - osTicket only checks for overdue tickets when its cron job runs.

![Audit trail showing the overdue flag](screenshots/41-sla-breach-audit-trail.png)

![Overdue queue](screenshots/42-sla-breach-overdue-queue.png)

## Skills demonstrated

- **Help desk and process:** ITSM ticket handling, SLAs and priorities, Tier 1 to Tier 2 escalation, approvals and audit notes.
- **Server build:** Linux server administration (Ubuntu, netplan, Apache, MariaDB, PHP) and troubleshooting from log files.
- **Identity and access:** Active Directory and LDAP integration, Group Policy troubleshooting, and NTFS and share permissions with least privilege.
- **Endpoint and security:** endpoint performance troubleshooting and phishing triage.
