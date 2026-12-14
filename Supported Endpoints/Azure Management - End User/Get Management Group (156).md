# Get Management Group
|  |  |
| ----- | ----- |
| **OID** | 156 |
| **Name** | OAP_SOLV_002_AM_ManagementGroups_getDescendants |
| **Overview** |  |
| **Method** | GET |
| **Path** | `https://managementazure.msapi.tdsynnex.com/providers/Microsoft.Management/managementGroups/{managementGroupId}/descendants` |
| **Doc** | [Management Groups - Get Descendants - REST API (Azure Management Groups) \| Microsoft Learn](https://learn.microsoft.com/en-us/rest/api/managementgroups/management-groups/get-descendants?view=rest-managementgroups-2020-05-01&tabs=HTTP) |
| **Upload Package** |  |
| **Supported** | Not supported for resellers and end users. TD SYNNEX's foreign principal does not have access to management groups. |
| **Notes** | The foreign principal used by TD SYNNEX does not have access to management groups in the end user tenants. This endpoint will not work. |
