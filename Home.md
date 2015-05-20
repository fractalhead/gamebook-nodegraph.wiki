# gamebook-nodegraph wiki

## Use
Duplicate the example.monkey project and change the LinkNode calls that define the book's structure.

## API

`LinkNodes(fromPage, toPage{, otherPages}{, pageType})`

**fromPage** - _Int_ - Primary page/node  
**toPage** - _Int_ - The page/node the primary page/node goes to. Options used for color coding: -1 = good ending, -2 = blah ending  
**otherPages** - _Int_ - Optional other pages/nodes (can have up to 6 total pages)  
**pageType** - _String_ - Current options: "c" = node has combat, "?" = node uses an item to go somewhere unknown  

## Behavior

Bad endings should be ignored. By default, if a node has no nodes it continues to, it's considered a bad ending (death) and is colored red.