The Task API supports the following Services and normalizes your interactions.

- Microsoft Todo
- Todoist

### Setup
```
const taskService = integrations.getTaskService("Microsoft") // "Google" or "Todoist"
```

## Objects
* [`Task`](https://github.com/getamna/integrations/blob/ea4c11d70e8e62b3ec08cb06ad81495a7f171c7e/connectors/src/services/tasks/index.ts#L5)
* `CreateTask` - same as Task, without ID, status, description, and createDate
* [`TaskGroup`](https://github.com/getamna/integrations/blob/ea4c11d70e8e62b3ec08cb06ad81495a7f171c7e/connectors/src/services/tasks/index.ts#L24)
* `TaskGroupUpdate` - same as TaskGroup but description and dueDate added


## Notes

**Microsoft Todos**
- Microsoft does not support `getAllTasks` function. It requires a Task Group ID to be specified.

**Todoist Notes**
- No Task Group/Project required


## Methods

`createTask(task: Task, taskListId?: string, dueDate?: Date):string`
  
Used to create a Task
| Parameter  | Description |
| ---------- | ----------- |
| task       | Task object to create    |
| taskListId | Required by Microsoft Todo   |
| dueDate  | Date this task is due on  |

`taskService.createTaskGroup(name: string)`

Used to create a Task Group or Project in Todoist.
| Parameter  | Description |
| ----------- | ----------- |
| name   | name of the project or task group   |


`taskService.getTask(id:string, taskListId?: string): Task`

Used to get specific Task
| Parameter  | Description |
| ----------- | ----------- |
| id  | id of the task   |
| taskListId | Reqiured by Microsoft |


`taskService.getAllTask()": Task[]`
Used to get all Task present

`taskService.getTaskGroup() : TaskGroup`
Used to get Task Group or Project present

`taskService.getAllTaskGroup(taskListId: string): TaskGroup[]`

Used to get all Task Group or Project present
| Parameter  | Description |
| ----------- | ----------- |
| taskListId | Reqiured by Microsoft |

`taskService.updateTask(id: string, taskDetails: Partial<TaskUpdate>, taskListId?: string): boolean`

Used to update specific Task
| Parameter  | Description |
| ----------- | ----------- |
| id  | id of the task   |
| taskDetails | Partial of TaskUpdate to update necessary fields|
| taskListId | Reqiured by Microsoft |

`taskService.updateTaskGroup(id: string, name: string): boolean`

Used to update specific Task Group or Project
| Parameter  | Description |
| ----------- | ----------- |
| id  | id of the task group or project  |
| name | name of project or task group |

`taskService.deleteTask(id: string, taskListId?: string): boolean`

Used to delete specific Task
| Parameter  | Description |
| ----------- | ----------- |
| id  | id of the task   |
| taskListId | Reqiured by Microsoft |

`taskService.deleteTaskGroup(id: string): boolean`

Used to delete specific Task Group or Project
| Parameter  | Description |
| ----------- | ----------- |
| id  | id of the task group   |



