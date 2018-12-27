If you see:

```bash
$ npm install
npm WARN my-repo@1.0.0 No description
npm WARN my-repo@1.0.0 No license field.

added 173 packages from 120 contributors, updated 4 packages and audited 583 packages in 12.293s
found 17 vulnerabilities (16 moderate, 1 high)
  run `npm audit fix` to fix them, or `npm audit` for details
```

Follow these steps to fix:

- Run `npm update`
- Run `npm audit fix --force`
- Run `npm audit` to make sure you’re up-to-date
- Run `npm outdated` to see what needs updating
- If packages are old, use `npm i <package-name>@latest`