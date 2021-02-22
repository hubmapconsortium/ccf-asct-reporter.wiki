## Dependencies

- node/npm
- angular cli

## For development

```shell
$ git clone https://github.com/hubmapconsortium/ccf-asct-reporter
$ cd ccf-asct-reporter

# Reporter
$ npm install
$ ng serve

# Miner
$ cd data-miner
$ npm install
$ npm start
```

## For production

```shell
$ git clone https://github.com/hubmapconsortium/ccf-asct-reporter
$ cd ccf-asct-reporter

# Miner
$ git subtree push --prefix data-miner miner master
```

**Note:** The Reporter is automatically built using TravisCI for the develop and main branches. 

---

[Back to Home](https://github.com/hubmapconsortium/ccf-asct-reporter/wiki)