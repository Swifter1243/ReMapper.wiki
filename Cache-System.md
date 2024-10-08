# Explanation

Did you ever notice the `RM_Cache.json` file in your map directory? This file serves to preserve custom data between runs of the script.

It's particularly useful for [Model Scene](#Model-Scene), as it allows you to skip processing the sometimes hefty animations every single run for each model.

# Usage

To use the cache, simply call the `rm.cacheData` function. It has three parameters:
* `name` - This will be the "key" of the data in the JSON file. Just name it something unique.
* `process` - This is the function that will be generating the data we want to store. It must be asynchronous, as we could be using it for grabbing things from disk.
* `hash` - This string should be unique to the data you generated. If the hash in the JSON file doesn't match the hash you pass in the function, `process` will be called to regenerate the data.

```ts
const myValue = 4

rm.cacheData('My Data', generateMyData, `${myValue}`)

async function generateMyData() {
    return myValue
}
```