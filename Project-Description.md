
## WORKFLOW

### Accounts
- Create the Main organization (Superusers should be linked to this organization). This is the organization offering services
- Create Superuser
- Superusers creates new organizations via API/ Admins Site
- Admins for new client organizations have API access and are created by superuser as staff, with read-only permissions
- Organization users can create new users in their organizations only

### Services
 - Main Organization creates services it's offering.
 - These services should have pricing details such as cost/user etc
 - Child organization admins can request service quotas and control what users in their organization can access what services
##