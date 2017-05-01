In addition to the requirements around build the process set up and third-party library use, the aggressive optimizations performed by Closure Compiler require application code to meet various additional requirements. Most generally, with Closure's dialect of JavaScript (and therefore TypeScript), the following are handled differently:

```
someObject.someProperty
```

```
someObject['someProperty']
```

The former case will be subject to aggressive Closure renaming, and the latter will not.

## Example: reactive forms

One example comes into play when using Angular reactive forms. Without Closure, code like this works:

```
  constructor(fb: FormBuilder) {
    this.searchForm = fb.group({
      size: ['large'],
      queryText: ['']
    });
```

When using Closure, those form control keys must be as strings:

```
  constructor(fb: FormBuilder) {
    this.searchForm = fb.group({
      'size': ['large'],
      'queryText': ['']
    });
```


(more explanation and examples coming soon)

