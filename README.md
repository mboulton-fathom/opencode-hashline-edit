# opencode hashline edit tool

This is the 'hashline edit' tool extracted from https://github.com/code-yeongyu/oh-my-openagent for standalone use.

## Usage

Read https://opencode.ai/docs/custom-tools/ first.

1. Clone this repo into `~/.config/opencode/tools`
2. Install the `diff` package in `~/.config/opencode` - eg `pnpm i 'diff^8'`
3. Update opencode permissions to use this tool, eg:

    ```json
    "edit": "deny",
    "hashline_edit": {
      "*": "allow",
      "path/to/*sql": "ask"
    }
    ```
4. Create a new `hashline-edit.ts` file to export this tool:

  ```typescript
  import tool from "./omo-hashline-edit/hashline-edit"
  export default tool;
  ```

5. Restart opencode
