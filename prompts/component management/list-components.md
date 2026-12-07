# List Components and List Component Summaries

## Prompt
To find out which components already exist on your SitecoreAI site, use the following prompt:
```
Show what components exist on my website
```

## Output
The assistant first loads the required tool schemas and then fetches the component information:

1. Tools loaded: `sc-developer: list sites`, `sc-developer: list components` and `sc-developer: list component summaries`.
1. Site information: `sc-developer: list sites` retrieves the site details.
1. Component data: `sc-developer: list component summaries` retrieves the components.

The response you get back is a structured summary of your components grouped by category. In my case my site has 18 components.

Here is my example response from Claude Code:
![List Components - Prompt](../../assets/prompts/list-components-prompt.png)
![List Components - Response](../../assets/prompts/list-components-response.png)
