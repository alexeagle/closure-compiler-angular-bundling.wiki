In addition to the requirements around build the process set up and third-party library use, the aggressive optimizations performed by Closure Compiler require application code to meet various additional requirements. Most generally, with Closure's dialect of JavaScript (and therefore TypeScript), the following are handled differently:

```
someObject.someProperty
```

```
someObject['someProperty']
```

The former case will be subject to aggressive Closure renaming, and the latter will not.

(more explanation coming soon)

