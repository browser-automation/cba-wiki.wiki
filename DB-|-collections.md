[Groups, containing project](https://chrome-automation.com/project) which contain [actions](https://chrome-automation.com/actions-grid).

| name       | type/value  | Description                |
|------------|-------------|----------------------------|
| `expanded` | *boolean*   | expands/collapse group.    |
| `id`       | *string*    | Unique Identifier.         |
| `subItems` | *array*     | [Sub projects](#subitems). |
| `text`     | *string*    | Name of the group.         |
| `type`     | `group`     | Group item indication.     |

### subItems

Projects containing actions.

| name      | type/value | Description                     |
|-----------|------------|---------------------------------|
| `actions` | *array*    | [Injectable actions](#actions). |
| `id`      | *string*   | Unique Identifier.              |
| `text`    | *string*   | Name of the project.            |
| `type`    | `project`  | Project item indication.        |

#### actions

Injectable actions as seen in [Actions table](https://chrome-automation.com/actions-grid). Learn more about [Various actions](https://chrome-automation.com/actions)

| name    | type/value | Description                    |
|---------|------------|--------------------------------|
| `id`    | *string*   | Unique Identifier.             |
| `texts` | *object*   | [action instructions](#texts). |

##### texts

Instructions for injectable action.
| name    | type/value | Description                                                              |
|---------|------------|--------------------------------------------------------------------------|
| `data`  | *string*   | Query, code or redirection link.                                         |
| `type`  | *string*   | One of [injectable action types](https://chrome-automation.com/actions). |
| `value` | *string*   | New input value, timer amount.                                           |