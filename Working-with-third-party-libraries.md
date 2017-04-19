In general, JavaScript libraries cannot be bundled by Closure Compiler. This because they don't follow the constraints listed [here](https://developers.google.com/closure/compiler/docs/api-tutorial3#dangers) to be used with ADVANCED_OPTIMIZATIONS, and Closure Compiler currently allows only a single compilation level for the entire bundle.

In the future, we hope to provide a compatibility guide to indicate which libraries can be safely used with Closure Compiler. In the meantime, this repo contains some examples to illustrate your options.

> TODO(alexeagle): document these examples

# Using non-compatible libraries

We can take the escape route of loading these libraries outside of the Closure Compiled bundle. They can appear as a separate `<script>` tag on the page, or they can be concatenated onto the beginning of the bundle file.

However, Closure Compiler will still rename properties where you use these libraries, unless we take care to tell Closure that the names must be preserved. This is done with externs files. See https://developers.google.com/closure/compiler/docs/api-tutorial3#externs.

To do this, include the externs file in the `closure.conf` flags, and do not include the third-party library. You should be able to load the library separately and code inside your bundle that calls it should still work. Take the usual caution to avoid negative user experience impact of loading too many scripts, or increasing the total download size of the page.

# Using compatible libraries

Some libraries are compatible with Closure Compiler ADVANCED_OPTMIZATIONS and can be included among the sources you pass to the compiler.