The Integrations Repo supports integrations and has the ability to talk to multiple APIs.

Today, we support integrations of the following types and abstract over them to provide a common interaction model:

- [Mail](https://github.com/getamna/integrations/wiki/Mail)
- [Tasks](https://github.com/getamna/integrations/wiki/Tasks)
- [Calendar](https://github.com/getamna/integrations/wiki/Calendar)
- [Team](https://github.com/getamna/integrations/wiki/Team)
- Documents
- Search


## Getting Started

List of supported services:
* [Mail](https://github.com/getamna/integrations/blob/ea4c11d70e8e62b3ec08cb06ad81495a7f171c7e/connectors/src/services/mail/supported.ts#L1)
* [Task](https://github.com/getamna/integrations/blob/ea4c11d70e8e62b3ec08cb06ad81495a7f171c7e/connectors/src/services/tasks/supported.ts#L1)
* [Calendar](https://github.com/getamna/integrations/blob/ea4c11d70e8e62b3ec08cb06ad81495a7f171c7e/connectors/src/services/calendar/supported.ts#L1)
* [Team](https://github.com/getamna/integrations/blob/ea4c11d70e8e62b3ec08cb06ad81495a7f171c7e/connectors/src/services/team/supported.ts#L1)

```typescript
import { Integrations, IntegrationOptions } from "@getamna/connectors"

// authorizers are API Tokens for each service. 

let opts: IntegrationOptions = {
  authorizers: {
    Google: { 
      apiToken: "<Token Here>",
    }
}

 const integrations = new Integrations(opts)

```