## :flags: Trouble shooting for Gltich

### /tmp/.__glitch__start.sh: line 1: null: command not found

- [ ] Ensure you have `npm start` command in package.json

    If you do not have the command, You will get the following error `/tmp/.__glitch__start.sh: line 1: null: command not found` on console of Glitch. See: [Node: command not found](https://support.glitch.com/t/github-imports-silently-fail-when-not-logged-in/1013)

### Console node version appears to be different from the project  

- [ ] Ensure you specify the engines key in package.json
- [ ] Ensure you set supported format
    Glitch supports only following format below:

    - `{ "node": "6.9.5" }`
    - `{ "node": "6.x" }`
  
    [Console node version appears to be different from the project](https://support.glitch.com/t/console-node-version-appears-to-be-different-from-the-project/1966), [Can I change the version of Node.js my project uses?](https://glitch.com/faq)