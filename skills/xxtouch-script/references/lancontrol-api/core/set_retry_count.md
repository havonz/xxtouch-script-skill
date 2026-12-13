# Configure Request Retries (LCC.set_retry_count)

## Signature
```lua
LCC.set_retry_count(retry_count)
```

## Parameters
- retry_count  
    Integer. When `> 0` it limits the total attempts, including the first; `<= 0` means no attempt count limit for eligible calls.  

## Returns
- none  

## Notes

Eligible calls retry after 1 second on network failure or a 5xx response. The default is 0. Set 1 for one attempt only.

With a compatible controller, queue pushes, pops and moves, dictionary increments, TableDB additions and fetches with updates reuse the original result on retries. Automatic retries of those writes stop after 4 minutes at most. With an older controller they are sent only once.

File appends, line changes, destructive file operations, collection clearing and other writes without replay support may return an uncertain result. Check the affected data before attempting another write. Calling the function again is a new operation.

## Example
```lua
LCC.set_retry_count(5)  -- retry at most 4 additional times
```
