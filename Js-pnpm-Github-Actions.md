See https://gist.github.com/moander/94dca738d0b5b8acacbf898348f7d98a

### .github/workflows/pnpm-build.yml

```yml
steps:
- uses: actions/checkout@v2

- name: Install pnpm
  run: curl -fsSL https://gist.githubusercontent.com/moander/94dca738d0b5b8acacbf898348f7d98a/raw/e209ffa62697a06a40470aaabd20304eb00753fb/pnpm-install.sh | bash -

- name: Detect .node-version
  run: curl -fsSL https://gist.githubusercontent.com/moander/94dca738d0b5b8acacbf898348f7d98a/raw/e209ffa62697a06a40470aaabd20304eb00753fb/node-version.sh | bash -

- name: Install Node.js ${{ env.NODE_VERSION }}
  run: pnpm -g env use ${{ env.NODE_VERSION }}

- run: pnpm install

- run: pnpm build
```
