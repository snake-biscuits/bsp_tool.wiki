```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'base', 'gitGraph': {'mainBranchName': 'IdTech'}} }%%
gitGraph
  commit id: "Quake"
  commit id: "Quake II"
  branch Hexen2
  checkout Hexen2
    commit id: "Hexen 2"
  checkout IdTech
  commit id: "SiN"
  commit id: "Heretic 2"
  branch GoldSrc
  checkout GoldSrc
  commit id: "Half-Life"
  checkout IdTech
  commit id: "Kingpin: Life of Crime"
  branch IdTech3
  commit id: "Quake III Arena"
```