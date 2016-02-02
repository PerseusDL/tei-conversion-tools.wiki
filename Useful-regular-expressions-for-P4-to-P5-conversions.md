# RevisionDesc

## Change

- Capture : `Revision \d+.\d+  (\d+)[-/](\d+)[-/](\d+) \d+:\d+:\d+  (\w+)\n(.*)\n{0,1}`
- Replacement : `<change who="$4" when="$1-$2-$3">$5</change>`

## Milestone in P to div

### First one to apply
- Capture: `<milestone\s+unit="(\w+)"\s+n="(\w+)"\s*/>`
- Replacement: `</p></div><div type="textpart" subtype="$1" n="$2"><p rend="merged">`

### Second one to apply
- Capture: `<milestone\s+n="(\w+)"\s+unit="(\w+)"\s*/>`
- Replacement: `</p></div><div type="textpart" subtype="$2" n="$1"><p rend="merged">`