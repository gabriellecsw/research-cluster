# eduVPN

!!! overview "On this Page"
    - When to use eduVPN
    - How to activate eduVPN
    - Troubleshooting
 
## When to use eduVPN
 
When you are **not** connected to the university network (for example, working from home), activate eduVPN and log in with your university credentials. You need it before you can reach the cluster login node.
 
When you **are** connected to the university network (campus wired or Wi-Fi), turn eduVPN **off**.
 
## How to activate eduVPN
 
### 1. Install eduVPN
 
Follow the steps on the [eduVPN installation page](https://www.eduvpn.org/client-apps/) to install the client for your operating system.
 
### 2. Sign in with your university credentials
 
1. Open the eduVPN client and select the university as your institution.
2. Sign in with your university username and password (and complete multi-factor authentication if prompted).
3. Click **Connect**. The client should show that you are connected.
 
!!! note 
    eduVPN needs to be renewed every **7 days**. If you can no longer reach the cluster after a week, reconnect and sign in again.
 
## Next steps
 
Once eduVPN is connected, see [Access Overview](access_overview.md) for how to log in to Aoraki.
 
## Troubleshooting
 
| Problem | What to try |
|---|---|
| `Connection timed out` or `Could not resolve hostname` | Check eduVPN is connected (off-campus), or turned off (on campus). |
| Worked last week, fails now | The 7-day eduVPN session has expired. Disconnect, reconnect and sign in again. |
| Login works for eduVPN but SSH is refused | Confirm your cluster account is active and the username is correct. |
| Connected to eduVPN while on campus and things are slow or blocked | Turn eduVPN off. |