The Team API supports the following Services and normalizes your interactions.

- Github
- Asana
- Jira
- ADO

### Setup
```
const teamService = Integrations.getTeamService("Github") // "Github"|"Asana"|"Jira"|"ADO"
```

## Objects
* [`TeamIssue`](https://github.com/getamna/integrations/blob/ea4c11d70e8e62b3ec08cb06ad81495a7f171c7e/connectors/src/services/team/index.ts#L5)
* `CreateIssue` - same as TeamIssue without Id
* [`Assignee`](https://github.com/getamna/integrations/blob/ea4c11d70e8e62b3ec08cb06ad81495a7f171c7e/connectors/src/services/team/index.ts#L18)

## Notes
This part of the library is still in-progress. Feel free to try it out.


**Github**
- Github has only been tested with personal access tokens.
- Owner Domain and repository name required for all methods


**Asana**
- For CreateIssue, pass ID of workplaceID for organization, no repoName needed

**Jira**
- Jira has only been tested with personal access tokens.
- name of organization is required for all methods
- testing on createIssue needed
- searchAllIssue is not yet completed

**ADO**
- Azure DevOps has only been tested with personal access tokens.
- Pass name of the project as repoName
- owner domain and project name required for all methods
- getIssueByID may not function properly


## Methods
* `TeamService.createIssue(issue: CreateIssue, organization: string, reposName: string): string`

Used to create a Task
| Parameter  | Description |
| ---------- | ----------- |
| issue     | Issue object to create   |
| organization | Name of the organization/ owner domain  |
| reposName | Name of repository or project  |

* `TeamService.getWorkById(id: string, organization: string, reposName: string): boolean`

Used to get a specific Issue
| Parameter  | Description |
| ---------- | ----------- |
| id       | id of the issue  |
| organization | Name of the organization/ owner domain  |
| reposName | Name of repository or project  |

* `TeamService.searchAllIssue(id: string, organization: string, reposName: string): TeamIssue[]`

Used to search all issue in the project / repository
| Parameter  | Description |
| ---------- | ----------- |
| id       | id of the issue  |
| organization | Name of the organization/ owner domain  |
| reposName | Name/ ID of repository or project  |

* `TeamService.deleteIssue(id:string, organization: string, reposName: string): boolean`

Used to delete a specific Issue
| Parameter  | Description |
| ---------- | ----------- |
| id       | id of the issue  |
| organization | Name of the organization/ owner domain  |
| reposName | Name/ ID of repository or project  |


