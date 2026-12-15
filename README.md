# Active Directory Security Monitoring Lab
Windows Active Directory security monitoring lab focused on account activity, group membership changes, and Windows Security event analysis.

## Objective

This project demonstrates the deployment and monitoring of a Windows Active Directory environment. The lab was designed to simulate common security-relevant Active Directory activities and investigate corresponding Windows Security Events from a SOC analyst perspective.

## Environment

### Infrastructure

| System | Role |
|----------|----------|
| Windows Server 2022 | Domain Controller |
| Active Directory Domain Services | Identity Management |
| DNS Server | Name Resolution |
| Splunk Enterprise | Log Collection & Analysis |
| Sysmon | Endpoint Telemetry |

### Domain

corp.local

## Skills Demonstrated

- Active Directory Administration
- Security Monitoring
- Log Analysis
- Incident Investigation
- Detection Engineering
- Windows Event Analysis
- MITRE ATT&CK Mapping
- SOC Operations

## Security Events and Detection Coverage

| Event ID | Description |
|----------|-------------|
| 4720 | User Account Created |
| 4724 | Password Reset Attempt |
| 4726 | User Account Deleted |
| 4728 | Member Added to Security-Enabled Global Group |
| 4732 | Security-Enabled Local Group Addition (proposed detection coverage) |

## Detection Examples

The SPL queries are detection examples. The screenshot evidence demonstrates Windows Security Log and PowerShell investigations.

### User Creation Detection

```spl
EventCode=4720
```
### Screenshot

### Event ID 4720 - User Creation

![Event ID 4720](screenshots/eventid_4720_user_created.png)


## Password Reset Investigation

### Objective

Investigate Active Directory password reset activity using Windows Security Event ID 4724.

### Action Performed

The password for a domain user account was reset through Active Directory Users and Computers.

### Evidence

| Field | Value |
|---------|---------|
| Event ID | 4724 |
| Description | An attempt was made to reset an account's password |
| Source | Windows Security Log |

### Screenshot

 Event ID 4724 - Password Reset

![Event ID 4724](screenshots/eventid_4724_password_reset.png)

### MITRE ATT&CK

**T1098 - Account Manipulation**

### Detection Logic

```spl
EventCode=4724
```

### Findings

A password reset operation generated Event ID 4724 in the Windows Security Log. Password resets should be reviewed to ensure they were authorized and performed by approved administrators.

### Recommendation

Monitor password reset activity and investigate unexpected administrative account actions.


## User Deletion Investigation

### Objective

Investigate Active Directory account deletion activity using Windows Security Event ID 4726.

### Action Performed

A test user account was deleted from the Active Directory environment.

### Evidence

| Field | Value |
|---------|---------|
| Event ID | 4726 |
| Description | A user account was deleted |
| Source | Windows Security Log |

### Screenshot

#### Event ID 4726 - User Deletion

![Event ID 4726](screenshots/eventid_4726_user_deleted.png)

### MITRE ATT&CK

**T1531 - Account Access Removal (potential malicious use case)**

### Detection Logic

```spl
EventCode=4726
```

### Findings

A user account deletion event was successfully recorded within the Windows Security Log. Identifying the responsible account requires reviewing the full event details.

### Recommendation

Monitor account deletion activity and verify all deletions are approved and documented.


## Privileged Group Membership Investigation

### Objective

Investigate global security group membership additions using Event ID 4728, with proposed detection coverage for Event ID 4732.

### Action Performed

A test user account was added to an Active Directory security group.

### Active Directory Configuration

The following screenshot shows the Active Directory environment containing the user account and security group.

![Active Directory Users and Groups](screenshots/ad_users_and_groups.png)

### Evidence

| Field | Value |
|---------|---------|
| Event ID | 4728 |
| Description | A member was added to a security-enabled global group |
| Source | Windows Security Log |

### Screenshot

#### Event ID 4728 - Group Membership Change

![Event ID 4728](screenshots/eventid_4728_group_membership.png)

### Security Relevance

Unauthorized additions to privileged groups may indicate privilege escalation or persistence mechanisms used by threat actors.

### MITRE ATT&CK

**T1098 - Account Manipulation**

### Detection Logic

```spl
EventCode=4728 OR EventCode=4732
```

### Findings

A global security group membership addition was successfully identified within the Windows Security Log. The event recorded the addition of a user account to a security-enabled group.

### Recommendation

Monitor privileged group membership changes and verify that all modifications are authorized and documented. Investigate unexpected additions to administrative or privileged groups immediately.


## Conclusion

This project demonstrated the deployment and administration of an Active Directory environment using Windows Server 2022. Multiple security-relevant account management activities were performed and investigated through Windows Security Logs.

Activities investigated included:

- User Account Creation (Event ID 4720)
- Password Reset Activity (Event ID 4724)
- User Account Deletion (Event ID 4726)
- Global Security Group Membership Addition (Event ID 4728)

The project provided hands-on experience with Active Directory administration, Windows Security Event analysis, PowerShell log investigation, and MITRE ATT&CK mapping from a SOC analyst perspective.

## Skills Demonstrated

- Active Directory Administration
- Windows Server 2022
- User and Group Management
- Windows Event Logging
- Security Monitoring
- Event Investigation
- PowerShell
- Detection Engineering
- MITRE ATT&CK Mapping
- Security Documentation
